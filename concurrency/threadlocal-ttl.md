# ThreadLocal 與跨執行緒上下文（TTL）

## 面試問題

`ThreadLocal` 解決什麼問題？丟進執行緒池為什麼會出大坑？`TransmittableThreadLocal`（TTL）補哪一塊？

## 答法

- **ThreadLocal**：每個執行緒一份獨立變數副本。典型用途：請求上下文（traceId、userId）、SimpleDateFormat 避共用、事務／安全上下文綁定。
- **生命週期**：用完一定 `remove()`，尤其在 **執行緒池**——執行緒會複用，不清就洩漏或串請求（上一個用戶的 userId 殘留）。
- **子執行緒／執行緒池提交**：普通 `ThreadLocal` **不會**自動傳到新執行緒；`InheritableThreadLocal` 只在 **建立執行緒當下** 拷貝一次，對池化複用無效。
- **TTL（阿里 TransmittableThreadLocal）**：在任務**提交**到執行緒池時捕獲父執行緒上下文，執行前後還原。配合 `TtlExecutors` 包裝池，適合把 traceId 傳到 `@Async`／業務執行緒池。
- 對標：MDC（Logback）也常靠類似「提交時拷貝」；沒包裝池就斷鏈。

**面試一句話**：ThreadLocal 解「同執行緒隔離」；池化要 `remove`；跨池要 TTL／顯式傳參，別指望 InheritableThreadLocal。

## 常見追問 / 陷阱

「ThreadLocal 會造成記憶體洩漏嗎？」

→ Entry 的 key 是弱引用，但 **value 是強引用**。執行緒池執行緒長存 → value 不 `remove` 就一直佔著。面試標準答案：**池化場景必須 finally remove**。

另一陷阱：以為設了 TTL 就自動通——沒包 `TtlExecutors`／沒接框架整合，`@Async` 照樣斷。

## 小練習

Tomcat 工作執行緒設了 ThreadLocal，業務又丟到自建固定大小池：不 `remove` 會出現哪兩類症狀？

---

## 深入：線程池串請求、InheritableThreadLocal 無效、TTL 要包池（2026-12-04 warm-up）

**面試題**：請求上下文（uid、traceId）放 `ThreadLocal`，丟去線程池同 `@Async` 之後會發生咩事？`InheritableThreadLocal` 同 TTL 邊個先啱用？

### 池化之後有兩類症狀，唔好只講洩漏

- Tomcat／業務池嘅線程會**複用**。Filter 設咗上下文，任務結束唔 `remove()`：
  - **串請求**：下一單見到上一個用戶嘅 uid／token，通知發錯人。
  - **內存洩漏**：`ThreadLocalMap` 入面 Entry 嘅 **key 係弱引用，value 係強引用**。池線程同線程本身一樣長命，value（例如 `UserContext`）一直達唔到回收。Heap dump 常見大量上下文掛喺 `worker-*` 線程上。
- 面試標準動作：請求／任務邊界用 `try/finally { tl.remove(); }`。只喺 Filter 結尾清 Tomcat 線程係唔夠嘅——丟去 `@Async`／自建池嘅那條線程都要清。

### InheritableThreadLocal 對池化無效

- 普通 `ThreadLocal` **唔會**傳到另一條線程。
- `InheritableThreadLocal` 只喺 **`new Thread` 嗰一下**從父線程拷貝。固定／緩存池嘅 worker 早就建好，之後提交嘅任務**唔會**再更新；更糟嘅係，worker 可能長期帶住「創建它嗰陣」第一個任務嘅上下文。
- 所以用 ITL「修復 @Async／線程池傳 uid」係常見假修復：有時冇 traceId，有時串到別人嘅上下文。

### TTL 要喺提交時捕獲，而且一定要包池

- 阿里 `TransmittableThreadLocal`：喺任務**提交**到線程池時捕獲父線程上下文，執行前還原、執行後恢復。先至對池化有效。
- 只改類型、唔包執行器，仍然斷鏈。要 `TtlExecutors.getTtlExecutorService(pool)`，或者 Spring `ThreadPoolTaskExecutor` 配 `TaskDecorator`（TTL 嘅 decorator／Java agent 都可以）。
- `@Async` 用嘅就是呢個池：冇 decorator 就斷。`CompletableFuture.supplyAsync(supplier)` 唔指定 executor 時走 `ForkJoinPool.commonPool()`，更加唔會幫你拷貝 MDC／ThreadLocal。
- MDC（Logback）同理，要「提交時拷貝」。業務數據能顯式傳參就唔好暗藏 ThreadLocal。

### 同虛擬線程唔好混為一談

- 虛擬線程通常唔池化複用，少咗「串請求」呢類經典坑，但**每條 VT 一份胖 ThreadLocal**（大 buffer、完整用戶對象）仍然會放大內存。能傳參就傳參。虛擬線程本身見 [virtual threads](virtual-threads.md)。

**面試一句話**：ThreadLocal 只隔離「當前線程」；池化必須 `finally remove`。跨池唔好靠 InheritableThreadLocal，要用 TTL／TaskDecorator 喺 submit 時捕獲，或者顯式傳參。

### 追問／陷阱

- 「key 已經係弱引用，唔 `remove` 都唔會漏？」→ value 係強引用，池線程長存就收唔返。
- 「換咗 `TransmittableThreadLocal` 就自動通？」→ 冇包池／冇 TaskDecorator，`@Async` 同 `commonPool` 照樣斷。
