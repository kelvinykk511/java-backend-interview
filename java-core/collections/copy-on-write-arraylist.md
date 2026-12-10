# CopyOnWriteArrayList

## 面試題
讀多寫少嘅 list 點揀？CopyOnWriteArrayList 原理同陷阱？

## 答案要點
- **寫**：加鎖（JDK8 `ReentrantLock`，JDK9+ `synchronized(lock)`）→ `Arrays.copyOf` 複製新數組 → 喺新數組改 → `setArray` 換掉 **volatile** 引用。
- **讀**：完全唔加鎖，直接讀 volatile 數組 → 讀極快。
- **迭代器係快照**：唔會 CME（對比 ArrayList fail-fast），但睇唔到迭代開始後嘅修改；`iterator.remove()` 拋 `UnsupportedOperationException`。
- **代價**：每次寫 O(n) 複製 + 短時間兩份內存 → 大 list 頻繁寫 = 大量垃圾、Young GC 頻繁；只係**弱一致**，唔適合要即時強一致嘅場景。
- **適合**：監聽器/觀察者列表、白名單、路由表、配置快照（極少寫、大量讀/遍歷）。
- **替代**：`Collections.synchronizedList`（寫便宜但遍歷要手動 `synchronized`）；隊列用 `ConcurrentLinkedQueue`；批量更新可以用「不可變 List + volatile/AtomicReference 整體換引用」。

## 追問 / 陷阱
- 循環 `add` 一萬次 → 每次都複製，O(n²)；應該一次 `addAll`。
- 「`if (!list.contains(x)) list.add(x)`」唔係原子 → 用 `addIfAbsent`。
- 先 `size()` 再 `get(size-1)`：中間被刪會 `IndexOutOfBoundsException`；複合操作要自己加鎖或者先拎快照。


---

## 深入（2026-12-10）：快照迭代器弱一致、寫放大、COW vs 不可變快照

### 面試問題

風控規則放喺 `CopyOnWriteArrayList<Rule>`，後台改規則就更新呢個 list。下單線程用 `for (Rule r : rules)` 逐條檢查。運維喺後台刪咗一條「禁止某幣種」規則，但有啲喺刪除前已經開始檢查規則嘅訂單，之後仍然俾嗰條規則攔截。另外後台每日全量同步會循環 `add` 5000 條規則，期間 Young GC 明顯變密。有人話「COW 線程安全，所以規則一定即時生效」，又有人建議改用 `Collections.synchronizedList`。點解刪咗仲攔截？全量同步點解 GC 密？你會點改？

### 答法

- **迭代器係建立嗰刻嘅快照**：`iterator()` 攞住當時嘅數組引用。一個請求如果喺規則被刪**之前**開始遍歷，成個遍歷都用舊數組 → 已刪規則仍會執行。呢個係**弱一致**：單次讀一定見到某個完整版本，但唔保證見到最新寫入。
- **「線程安全」≠「即時生效」**：COW 保證唔會 CME、唔會讀到壞掉嘅結構；但讀者同寫者之間冇「寫完即刻所有讀者見到」嘅業務保證（雖然數組引用係 volatile，**新**攞嘅迭代器會見到新數組；已經開始嘅迭代器唔會換）。
- **規則唔應該喺長流程中途先攞**：如果一個訂單流程分幾步、中間先建立迭代器，可以用「請求開始時攞一次快照」統一，令同一訂單用同一版本規則，行為可預期。
- **循環 `add` 寫放大**：每次 `add` 都 `Arrays.copyOf` 成個數組 → n 次 add 係 O(n²) 複製，短時間兩份數組 → 大量垃圾 → Young GC 密。
  - 改：一次 `addAll`；或者更好：**建立一個新嘅不可變 List，再用 `volatile` / `AtomicReference` 整體換引用**：
    ```java
    private volatile List<Rule> rules = List.of();
    void reload(List<Rule> fresh) { rules = List.copyOf(fresh); } // 一次換，讀者攞 volatile 引用
    ```
  - 全量同步場景，整體換引用比 COW 逐條 add 平好多，而且語意清楚：規則集係一個版本。
- **`Collections.synchronizedList` 唔係自動解決**：讀寫都要搶同一把鎖；遍歷時仍要手動 `synchronized (list) { ... }`，否則照樣 CME。讀多寫少可以用，但高並發讀會有鎖競爭。

### 常見追問／陷阱

- 「COW 迭代器可以 `remove()`？」→ 唔得，拋 `UnsupportedOperationException`。要刪就直接 `list.remove(x)`（會複製新數組），但當前迭代器仍係舊快照。
- 「`if (!rules.contains(r)) rules.add(r);` 原子？」→ 唔原子，要用 `addIfAbsent`。
- 「COW 適合邊啲？」→ 極少寫、大量讀／遍歷：監聽器列表、白名單、路由表。寫頻繁或者 list 大 → 寫放大同 GC 代價高。
- 「版本號有用？」→ 規則集帶版本號，日誌記低每張訂單用咗邊個版本，方便查「刪咗點解仲攔截」。
