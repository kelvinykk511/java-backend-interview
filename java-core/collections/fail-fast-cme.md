# 集合 fail-fast 與 ConcurrentModificationException

## 面試問題

`for (String s : list) { if (...) list.remove(s); }` 為什麼會拋 `ConcurrentModificationException`（CME）？單線程也會嗎？正確寫法有哪些？

## 答法

**機制一句話**：`ArrayList`/`HashMap` 有個 `modCount`（結構修改次數）。迭代器建立時記下 `expectedModCount`，每次 `next()` 都對比；你繞過迭代器直接 `list.remove()`，`modCount` 變了 → 下一次 `next()` 發現對不上 → 拋 CME。

- **單線程也會**：CME 跟「並發」無關，只看「迭代期間有沒有繞過迭代器做結構修改」。
- **fail-fast 是盡力而為**：只是檢測 bug 的保險，**不是線程安全保證**；多線程下可能不拋、直接讀到髒數據。
- **怪現象**：刪「倒數第二個」元素時，`hasNext()` 剛好判斷 `cursor == size` 返回 false，循環直接結束，**不拋異常但漏掉最後一個**——面試官喜歡考。

**正確寫法**

1. `Iterator.remove()`：會同步 `expectedModCount`。
2. `list.removeIf(x -> ...)`（Java 8+，首選，內部批量處理，ArrayList 下是 O(n)）。
3. 倒序下標 `for (int i = size-1; i >= 0; i--) list.remove(i)`。
4. 收集後統一刪 / 用 Stream filter 生成新集合。

**fail-safe（快照/弱一致）對比**

- `CopyOnWriteArrayList`：迭代的是**快照**，不拋 CME，但寫時複製整個數組 → 讀多寫極少才用（例如監聽器列表、配置）。
- `ConcurrentHashMap`：迭代器**弱一致**，不拋 CME，可能看到也可能看不到迭代期間的修改。

## 常見追問 / 陷阱

「把 `ArrayList` 換成 `Collections.synchronizedList` 就不會 CME 了嗎？」→ **不會**。它只鎖單個方法，迭代過程不是原子的，仍要手動 `synchronized (list) { for ... }`。陷阱二：在 `HashMap` 的 `forEach`/`entrySet` 迭代裡 `put` 新 key 一樣會 CME；改值（`entry.setValue`）不算結構修改，不會。

## 小練習

訂單撮合後要從 `List<Order>` 裡移除已成交訂單，同事用增強 for + `remove`，測試數據剛好只刪倒數第二個所以沒報錯，上線後偶爾 CME。解釋為什麼測試沒發現，並給出兩種改法。


---

## 深入（2026-12-11）：HashMap 結構修改、subList 視圖、弱一致

### 面試問題

單線程對帳用 `for (entry : balances.entrySet())`，遇到某幣種就 `balances.put(key + ":fee", fee)`，偶爾拋 CME。`trades.subList(0, 100)` 之後 `trades.remove(0)`，再遍歷 subList 亦拋 CME。同事話單線程唔會 CME，建議換 `ConcurrentHashMap`。點解？

### 答法

- **CME 同並發無關**：迭代器記 `expectedModCount`，`next()` 對比 `modCount`；迭代期間繞過迭代器做結構修改就拋。
- **HashMap**：`put` **新 key**、`remove` 係結構修改；`put` **已存在** key 只改值，唔改 `modCount`。所以有時拋、有時唔拋。
- **subList 係視圖**：原 List 結構修改後，subList 嘅迭代器都會見到 modCount 唔一致。
- **改法**：循環中先收集要新增／刪除嘅項，循環後再 `putAll`／`removeAll`；刪除用 `Iterator.remove()` 或 `removeIf`；只改值用 `entry.setValue`。
- **ConcurrentHashMap**：迭代器弱一致，唔拋 CME，但可能見或唔見迭代期間嘅修改；唔會令「邊迭代邊合併」嘅邏輯變正確。
- **synchronizedMap**：只鎖單個方法，迭代唔係原子，仍要手動 `synchronized (map) { ... }` 包住成個迭代。

### 常見追問／陷阱

- fail-fast 盡力而為，多線程下可能唔拋而讀到錯數據。
- `computeIfAbsent` 內再修改同一個 HashMap，JDK 9+ 拋 `IllegalStateException`。
- `map.values()`、`keySet()` 迭代期間 `remove(key)` 一樣係結構修改。

