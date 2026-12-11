# ForkJoinPool 工作竊取 + parallelStream 陷阱

## 面試題
`parallelStream()` 底層係乜？點解生產環境好多人禁用佢？

## 答案要點
- **底層**：`ForkJoinPool.commonPool()`，全 JVM 共用；預設並行度 = `CPU 核數 - 1`（調用線程自己都會幫手做）。
- **工作竊取（work stealing）**：每個 worker 有自己嘅**雙端隊列**；自己由頭（LIFO）攞任務，做完就去**偷**其他 worker 隊尾（FIFO）嘅任務 → 減少競爭、大任務拆細後負載自動平衡。
- **適合**：CPU 密集、可以遞歸拆分（`RecursiveTask` / `RecursiveAction`，fork 一半、自己 compute 另一半、再 join）、數據量大、數據源易拆（`ArrayList`、數組；`LinkedList`、`Stream.iterate` 拆得差）。
- **禁用原因**：
  1. **共用池**：一個請求入面 `parallelStream` 做 I/O（查 DB / 調 HTTP），阻塞咗 commonPool 幾條線程 → 全 JVM 所有 `parallelStream`、預設 `CompletableFuture.supplyAsync` 一齊慢。
  2. 線程數細（核數 - 1），I/O 任務根本唔夠用。
  3. **線程安全**：喺 `forEach` 入面 `list.add` 到 `ArrayList` → 丟數據 / 越界；要用 `collect`。
  4. **ThreadLocal / MDC / 事務 / 安全上下文**唔會傳到 worker 線程（traceId 斷、`@Transactional` 唔生效）。
  5. 數據少時拆分 + 合併開銷大過收益，反而慢。
- **做法**：I/O 用自己嘅業務線程池 + `CompletableFuture`（或虛擬線程）；真係要 CPU 並行就自建 `new ForkJoinPool(n)` 隔離，唔好搶 commonPool。

## 常見追問 / 陷阱
- **「`pool.submit(() -> list.parallelStream()...)` 就會用自定義池？」**：實際上會（任務喺該 FJP 入面 fork），但呢個係實現細節唔係規範保證，好多人當 trick 用；更穩陣係唔用 parallelStream 做 I/O。
- **`join()` 喺 FJP 入面阻塞**：FJP 會用 compensation 補線程或者幫手執行其他任務；但如果你喺 worker 入面阻塞喺**外部** I/O，佢唔知 → 冇補償，池就餓死。需要可以用 `ManagedBlocker`。
- `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N` 可以改 commonPool 大小，但係全局影響，治標唔治本。
- 虛擬線程嘅預設調度器都係一個（獨立嘅）ForkJoinPool，FIFO 模式。


---

## 深入（2026-12-11）：補償線程、外部阻塞、ManagedBlocker、自建池

### 面試問題

日終結算用自建 `ForkJoinPool(8)`，`RecursiveTask` 拆 5 萬個帳戶，每個葉子任務查一次 MySQL（約 20ms）再 `join()`。高峰時 8 個 worker 全部停喺 JDBC，隊列仍有任務，線程數一直係 8。有人建議 parallelism 加到 64，有人改成 `pool.submit(() -> accounts.parallelStream()...)`。點解線程唔自動增加？點改？

### 答法

- **補償嘅範圍**：worker 等**同一個池**嘅 `ForkJoinTask`（`join()`／`get()`）時，FJP 知道佢喺等，可以用補償線程或幫手做其他任務，避免池餓死。
- **外部阻塞冇補償**：JDBC、HTTP、`BlockingQueue.take()`、等鎖、等**另一個**池完成嘅 future，FJP 唔知道係阻塞 → worker 數量唔會增加 → 全部卡住後，隊列任務冇人做。
- **加大 parallelism**：多啲線程一齊等 DB，瓶頸轉去連接池，可能拖慢共用 DB 嘅其他服務。
- **`submit` 入面用 `parallelStream`**：喺該 FJP worker 內執行時通常喺嗰個池 fork，但屬實現細節，唔係規範保證；有 I/O 仍然會阻塞。
- **改法**：
  - 查庫改批量 `IN`，內存計算。
  - I/O 用有界業務線程池 + `CompletableFuture` 或虛擬線程，並限制同時打 DB 嘅並發。
  - 必須喺 FJP 內等外部阻塞時，用 `ForkJoinPool.managedBlock(ManagedBlocker)`：`isReleasable()` 先檢查條件是否已滿足，`block()` 先真正阻塞，池先有機會補償。
  - 自建池用完 `shutdown()`。

### 常見追問／陷阱

- `common.parallelism` 係全局設定，影響 commonPool 上所有 `parallelStream` 同冇指定 executor 嘅 `supplyAsync`。
- 虛擬線程調度器係另一個 FJP（FIFO），阻塞 I/O 時虛擬線程會 unmount，唔會佔住 carrier；但 JDK 21 喺 `synchronized` 入面阻塞 I/O 會 pinning。
- `poll(timeout)` 有超時都仍然係外部阻塞；超時只限制最長等多耐，期間 worker 照樣唔做其他任務。

