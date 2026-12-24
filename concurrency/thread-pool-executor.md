# ThreadPoolExecutor 核心參數

## 面試問題

講一下 `ThreadPoolExecutor` 的核心參數，任務進來後執行順序是什麼？

## 答法

常用構造參數：

| 參數 | 意思 |
|------|------|
| `corePoolSize` | 常駐核心執行緒數 |
| `maximumPoolSize` | 允許的最大執行緒數 |
| `keepAliveTime` | 非核心執行緒空閒多久回收 |
| `workQueue` | 任務排隊佇列 |
| `threadFactory` | 怎麼建執行緒（好用：統一命名） |
| `handler` | 佇列滿且執行緒到頂時的拒絕策略 |

**執行順序（常考）**

1. 執行緒數 < core → 直接開新執行緒跑
2. 已達 core → 任務進佇列
3. 佇列滿 → 再開執行緒，直到 max
4. 還進不來 → 走拒絕策略（Abort / CallerRuns / Discard / DiscardOldest）

實務：IO 密集可多一點執行緒；CPU 密集約 `CPU 核數 ± 1`。佇列別無限大，否則永遠開不到 max，也容易 OOM。

## 常見追問 / 陷阱

「佇列用 `LinkedBlockingQueue` 不設容量會怎樣？」

→ 幾乎永遠在步驟 2，max 形同虛設；負載高時堆積、延遲暴漲。生產環境要有界佇列 + 明確拒絕/降級。

---

## 深入（2026-12-24）：拒絕策略陷阱、`execute` vs `submit` 吞異常、父子任務死鎖與線上治理

### 面試問題

生產環境自建 `ThreadPoolExecutor` 已經設了有界佇列，為什麼還會出現「請求假死（卡死不返回）」、「異常靜默消失」或者「反而把上游 Tomcat／MQ 拖掛」？線上該怎麼監控與安全關閉？

### 答法

1. **拒絕策略（`RejectedExecutionHandler`）實戰陷阱**
   - **`CallerRunsPolicy` 反壓拖死上游**：佇列滿時由**調用者線程**直接跑任務。若調用者是 Tomcat HTTP worker、Netty EventLoop 或 Kafka Consumer 線程，慢任務會卡死 IO／心跳線程，引發 **K8s 探針超時** 或 **Kafka Rebalance 雪崩**。只適合可接受自然背壓的獨立批處理線程，**別盲目用在請求入口**。
   - **`DiscardPolicy` / `DiscardOldestPolicy` + `Future.get()` 假死**：任務被靜默丟棄，`FutureTask` 永遠不會完成；調用方如果寫了無超時的 `future.get()`，線程直接**永久掛起**。
   - **建議**：核心寫路徑用 `AbortPolicy`（快速失敗＋觸發限流／降級告警），或自訂 Handler 打 metric + 記錄日誌／落盤補償，並永遠給 `get(timeout)` 加超時。

2. **`execute()` vs `submit()` 異常處理差異**
   - `execute(Runnable)`：未捕獲異常會直達線程的 `UncaughtExceptionHandler` 並打到日誌，線程隨即終止並補建新線程。
   - `submit(Runnable/Callable)`：異常被封裝進 `FutureTask`，**只要沒調 `future.get()`，異常就完全靜默消失**。
   - **對策**：業務任務內部 `try/catch` 統一記錄＋上報；或覆寫 `afterExecute(r, t)` 檢查 `Future` 結果；`ThreadFactory` 必須統一命名（如 `order-risk-%d`）並配 `UncaughtExceptionHandler`。

3. **父子任務共用線程池 → 線程池死鎖（Starvation Deadlock）**
   - 若父任務佔住池內所有核心＋最大線程，又在任務裡 `submit(子任務).get()` 等結果，而子任務排在 `workQueue` 後面沒有空閒線程執行 → **永久互相等待**。
   - **對策**：父子任務拆成不同線程池（按資源／依賴隔離，Bulkhead 艙壁模式），避免同步嵌套等待同一池。

4. **為什麼禁用 `Executors` 快捷工廠 & 線上治理**
   - `newFixedThreadPool` / `newSingleThreadExecutor` 用無界 `LinkedBlockingQueue` → 堆積 OOM。
   - `newCachedThreadPool` 允許 `Integer.MAX_VALUE` 線程 → 突發流量線程爆炸 OOM／CPU 瘋狂上下文切換。
   - **監控核心指標**：`activeCount / maxPoolSize`、`queue.size() / queueCapacity`、`rejectedCount`、任務排隊耗時（提交時間到開始執行時間）。
   - **優雅關閉**：先 `shutdown()` 停接新任務，再 `awaitTermination(T)` 等存量跑完，超時才 `shutdownNow()` 中斷並記錄未完成清單。

### 常見追問／陷阱

- **「把 `corePoolSize` 調大或設 `allowCoreThreadTimeOut(true)` 會即時生效嗎？」**
  → `setCorePoolSize()` 支援運行期動態調整（例如動態線程池框架）；但標準 `ArrayBlockingQueue`／`LinkedBlockingQueue` 的 `capacity` 是 `final`，線上要動態擴縮隊列容量通常得自訂可變容量隊列（如參考 ResizableCapacityLinkedBlockingQueue）。另外剛啟動時核心線程是懶建立的，低延遲交易路徑可調 `prestartAllCoreThreads()` 預熱。
