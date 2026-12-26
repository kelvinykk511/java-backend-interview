# ConcurrentHashMap put 流程（JDK8+）

## 面試問題

`ConcurrentHashMap.put` 一個 key，內部大致經過咩步驟？點樣做到唔鎖全表都線程安全？

## 答法

1. **key/value 唔可以係 null**（直接 NPE）。原因：併發下 `get` 返回 null 分唔清「冇呢個 key」定「value 係 null」。
2. **算 hash**：`spread(h) = (h ^ (h >>> 16)) & HASH_BITS`，高位混入低位，最高位清 0（負 hash 留俾特殊節點用）。
3. **table 未初始化** → `initTable()`，用 CAS 改 `sizeCtl = -1` 搶初始化權，搶唔到就 `Thread.yield()` 等。
4. **桶係空** → 直接 **CAS** 放新節點，**唔加鎖**。CAS 失敗就重新循環。
5. **桶頭 hash == MOVED (-1)**（ForwardingNode）→ 表正擴容緊，`helpTransfer` 幫手搬，搬完再插去新表。
6. **桶有節點** → `synchronized(桶頭節點)`，只鎖呢一個桶：
   - 鏈表：行到尾，相同 key 就覆蓋，冇就尾插；順手數 `binCount`。
   - 紅黑樹（`TreeBin`）：走樹插入。
7. **鏈長 ≥ 8** → `treeifyBin`；但 **table < 64 時優先擴容**，唔樹化。
8. **`addCount`**：計數用 `baseCount` + `CounterCell[]`（類似 LongAdder，分散熱點），再檢查要唔要擴容。

一句總結：**空桶 CAS、有節點鎖桶頭、撞到擴容就幫手搬、計數分段累加**。

## 常見追問／陷阱

- 「JDK7 點做？」Segment 分段鎖（繼承 ReentrantLock），併發度固定 = segment 數；JDK8 改為桶級鎖 + CAS，粒度更細。JDK8 構造參數 `concurrencyLevel` 只係容量提示，唔再係分段數。
- 「`size()` 準唔準？」係**估算**：併發寫緊時只係某一刻的近似值。要準確計數就自己維護。
- 「`get` 要唔要鎖？」唔使。`Node.val`、`next` 係 `volatile`，table 讀用 `Unsafe.getObjectVolatile`。
- 陷阱：`if (!map.containsKey(k)) map.put(k, v)` 唔係原子操作，要用 `putIfAbsent` / `computeIfAbsent`。
- 陷阱：`computeIfAbsent` 入面再改同一個 map（尤其同一個桶）可能死循環/拋 `IllegalStateException`（JDK8 有 bug，JDK9 改為報錯）。
- 陷阱：用無界 CHM 做本地緩存／去重表，key 唔淘汰就會一直脹堆。進程內 map 亦**唔係**跨實例冪等；下單去重要落 DB 唯一鍵。

## 深入：sizeCtl、協助擴容、compute 陷阱（2026-11-22 refresh）

**面試可以再問**：多線程同時 put 觸發擴容時點協作？點解 `containsKey` + `put` 會重複下單？

- **`sizeCtl`**：`0` 未初始化；`-1` 有人正在 `initTable`；負值且絕對值 >1 時表示正在 transfer（入面編碼咗 stamp 同參與搬遷嘅 worker 數）；正值係下次擴容閾值（大約容量 × 0.75）。
- **協助搬遷**：某個寫線程建 2 倍新表之後，其他寫入撞到 ForwardingNode 或發現正在 resize，會按 `transferIndex` 分段（stride）搬桶。已搬嘅桶掛 ForwardingNode，讀寫都去新表。唔係單一線程搬整張表。
- **`containsKey` 再 `put`**：兩條線程可以同時見到「冇呢個 key」，然後各自 `put`——後 put 覆蓋先 put，但兩邊都以為自己係第一次，業務就跑咗兩次。要用 `putIfAbsent`／`computeIfAbsent` 一次過，而且只係**單進程**互斥。
- **`computeIfAbsent`**：mapping function 應係純計算；入面再 `put` 同一個 map，JDK 8 可能喺同一桶上重入 `synchronized` 或形成環，JDK 9+ 較多直接丟 `IllegalStateException`。相關 key 嘅寫要放喺 function 外面，或合併成一次 `compute`。
- CHM 適合進程內高併發字典，唔適合當分佈式鎖或跨實例去重。

## 相關

- [ConcurrentHashMap 容量與擴容](concurrenthashmap-sizing.md)
- [HashMap 擴容/樹化](../java-core/hashmap-resize-treeify.md)


---

## 進階（2026-12-26）：`computeIfAbsent` 鎖競爭、弱一致性迭代與 `mappingCount()`

### 面試問題

`ConcurrentHashMap` 讀不需要加鎖，為什麼高併發下用 `computeIfAbsent` 做本地快取（例如交易對費率表）仍可能出現大量線程 `BLOCKED` 或跨 key 連坐卡頓？另外，遍歷它會拋 `ConcurrentModificationException` 嗎？

### 答法

1. **JDK 8 `computeIfAbsent` 的鎖競爭 Bug（JDK-8161372）**：
   - 在 **JDK 8**，即使 key **已經存在**，`computeIfAbsent` 仍會先對桶頭節點加 `synchronized(f)`，進鎖後才發現已存在並返回 → 熱點 key 的「純讀」退化成串行搶鎖，線程大量 `BLOCKED`。
   - **JDK 9+** 才在進入同步塊前補上無鎖 fast-path 檢查。若仍在 JDK 8，熱點路徑務必先 `V v = map.get(k); if (v != null) return v;` 再進 `computeIfAbsent`。
2. **別在 `computeIfAbsent` 的 lambda 裡做慢 I/O（查 DB / RPC）**：
   - lambda 整個執行期間都拿著**該桶頭的 `synchronized` 鎖**（且為空桶時會先放一個 `ReservationNode` 佔位鎖住整個桶）。
   - 若冷門 key 的 RPC 卡了 2 秒，**落在同一個 hash 桶的所有其他 key** 的寫入／`computeIfAbsent`（JDK 8 下甚至包含已命中 key 的 `computeIfAbsent`）會全部被阻塞「連坐」。
   - 解法：慢載入改用 **Caffeine**（或 `ConcurrentHashMap<K, CompletableFuture<V>>` 先放 future 佔位，把 I/O 移出桶鎖）。
3. **弱一致性迭代（Weakly Consistent），不拋 CME**：
   - `ConcurrentHashMap` 迭代器**不會**拋 `ConcurrentModificationException`。
   - 它反映的是建立迭代器時或之後的某個狀態：遍歷期間其他線程新增／刪除的元素可能看得到也可能看不到；遇到擴容中的 `ForwardingNode` 會自動切到新表繼續掃。需要強一致快照不能靠 CHM 迭代。
4. **`size()` vs `mappingCount()`**：
   - 兩者底層都是加總 `baseCount + CounterCell[]`（都是併發下的估算值），但 `size()` 回傳 `int`，超過 `Integer.MAX_VALUE` 會截斷；官方建議大表一律用回傳 `long` 的 `mappingCount()`。

### 常見追問／陷阱

- 「那改用 `HashMap + ReentrantReadWriteLock` 讀取不就不互鎖了？」→ 讀寫鎖在寫多或寫鎖等待時會讓讀線程排隊（甚至寫飢餓），且任何寫都會鎖整張表；高併發點查仍是 CHM（配合 JDK 17/21 或先 `get` fast-path）表現更好，`ReadWriteLock` 只適合「極少寫、但必須強一致快照遍歷」的場景。
- 若在 `computeIfAbsent` 的 lambda 內再寫同一個 map（尤其同桶），JDK 8 可能死循環／卡死，JDK 9+ 會直接丟 `IllegalStateException: Recursive update`。
