# CAS、ABA 與 LongAdder

## 面試問題

講清楚 CAS 點運作、ABA 幾時危險、LongAdder 同 `AtomicLong` 點揀？

## 答法

**CAS（Compare-And-Swap）**

- CPU 指令級「期望值一致先更新」，失敗就**自旋重試**。
- 高競爭時：CPU 燒、**cache line 喺核之間來回跳**（false sharing 會雪上加霜）。
- `AtomicLong` = **單一熱點變數**，所有線程打同一個字。

**LongAdder**

- 結構：`base` + `Cell[]`；無競爭只寫 `base`，有競爭按線程 hash 落不同 `Cell`。
- `sum()` = `base` + 所有 `Cell`；`Cell` 用 `@Contended` 減 false sharing。
- **代價**：`sum()` **唔係**原子快照（讀取過程中可能仲有寫入）；記憶體多過一個 `AtomicLong`。
- **適用**：QPS、成交筆數等**近似統計**；**唔適用**：訂單號、庫存扣減等要**精確、可重複讀同一數值**嘅場景 → 繼續用 `AtomicLong` 或鎖。

**ABA**

- 值 A → B → A，CAS 只比「當前值係咪 A」，**睇唔到中間改過**。
- 純數字加減多數無害；**指針 / 鏈表**（例如 lock-free stack pop）會用返已釋放節點 → 嚴重 bug。
- 解法：`AtomicStampedReference`（值 + 版本戳）；DB 用 **version 欄** 做樂觀鎖。

**CAS 局限（追問用）**

- ABA（結構性數據）
- 自旋成本（高競爭）
- **單變數**原子；多欄位一致要 `AtomicReference` 裝快照、或直接用鎖

## 常見追問 / 陷阱

「LongAdder 可以完全取代 AtomicLong？」

→ **唔可以**。要全局一致讀數、CAS 迴圈做業務判斷（例如 `compareAndSet` 限庫存）必須用 `AtomicLong` / `AtomicInteger`；LongAdder 只適合「只加、偶爾讀近似總和」嘅 metrics。

## 小練習

Prometheus 每秒 export 一次「全站成交筆數」，同時另一條線程用 CAS 派全局遞增訂單號。兩個計數器你會點揀？理由係咩？

## 深入：ABA 喺賬本／限額點失守；LongAdder 唔能做扣減（2026-11-29 warm-up）

**面試題**：CAS 同 ABA 點解有時「值冇變」都會寫錯？高併發計數點解有人改用 LongAdder？LongAdder 可唔可以取代 `AtomicLong` 去做庫存、日限額或可用餘額？

### CAS 同熱點

- CAS：CPU 原子指令，期望值一致先換成新值，失敗就自旋重試。
- `AtomicLong` 所有線程打**同一個字**；高競爭時 cache line 喺核之間跳，CPU 高、吞吐跌。無界自旋仲可能令尾延遲好差。
- 單變數原子 ≠ 多欄位一致（例如餘額 + 狀態）。兩個欄位要一齊變，要用不可變快照（`AtomicReference` 換整個物件）或鎖。

### LongAdder 適合統計，唔適合扣減

- 結構：`base` + `Cell[]`。冇競爭只寫 `base`，有競爭按線程 hash 分散到不同 `Cell`（`@Contended` 減 false sharing）。
- `sum()` = `base` + 各 `Cell`，**唔係原子快照**——讀緊嘅時候可能仲有人寫。
- **冇** `compareAndSet`，做唔到「見到 10 就換成 9」嘅條件更新。
- 適合：QPS、成交筆數等**只加、偶爾讀近似值**嘅 metrics。
- **唔適合**：庫存、出金日限額、可用餘額、單號。「`sum() < n` 再 `increment`」係 check-then-act，併發下會超賣，而且 `sum()` 本身已唔精確。

### ABA：值返咗 A，含義可能已變

- CAS 只問「而家係咪期望值」，中間 A→B→A 睇唔到。
- 純單調計數多數無害；危險喺**值相同但世界已變**：
  - 無鎖棧／物件池：節點被釋放再放返同一個地址，CAS 成功但串住已回收嘅結構。
  - 限額／餘額：讀到 100 準備扣 30；中間另一筆扣咗再退款，餘額又係 100，但日限次數、風控標記或業務版本已變。只 `compareAndSet(100, 70)` 會當成功，錯過中間態。
- 解法：`AtomicStampedReference`（值 + 版本戳）；DB 用 `version` 樂觀鎖（`UPDATE ... SET bal=bal-?, version=version+1 WHERE id=? AND version=?`）；Redis 用 Lua／`INCRBY` 原子扣，條件更新要帶版本。
- 多實例進程內 `AtomicLong` 救唔到——CEX 限額／庫存要落到 Redis 或 DB。

### 追問／陷阱

- 「LongAdder 可以完全取代 AtomicLong」→ 要精確讀、要 CAS 條件更新就唔得。
- 用 `sum()` 判斷再加，當咗原子扣庫存。
- 以為 CAS 成功就等於中間冇人改過（ABA）。
- 幾個 `AtomicLong` 排喺同一個物件，false sharing 一樣會打滿 CPU。
