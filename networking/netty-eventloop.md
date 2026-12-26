# Netty EventLoop：永不阻塞

## 面試問題

為什麼說 Netty 的 EventLoop **絕對不能阻塞**？Handler 裡同步查庫／打 RPC 會怎樣？正確的卸貨（offload）怎麼做？

## 答法

**模型一句話**

- 一條 **EventLoop = 一條執行緒 + 一個任務佇列**，串行跑：I/O 就緒事件、pipeline handler、你 `execute` 進去的任務。
- 同一個 Channel **黏**在同一條 EventLoop 上 → 該連線狀態幾乎不用加鎖；代價是：**這條執行緒一卡，掛在上面的整批連線一起卡**。

**為什麼不能阻塞**

- EventLoop 數量通常 ≈ CPU 核數級（Worker），遠小於連線數。
- 在 Handler 裡做：同步 JDBC、同步 HTTP、`Thread.sleep`、搶分布式鎖、大 JSON 序列化、等 `Future.get()` → 等於把「I/O 多路複用執行緒」當成業務執行緒用。
- 症狀：不只「這個請求慢」，而是 **同 EventLoop 上其他連線的讀寫、心跳、超時全停**——CEX 行情推送／訂單流常見「一片用戶一起超時」。

**正確拆法**

1. Pipeline 裡只留：解碼、輕量校驗、寫回、把業務丟出去。
2. **重活／阻塞 I/O** → 獨立業務執行緒池（或虛擬執行緒池，但仍要隔離與限流）。
3. 業務做完要寫 Channel：用 `ctx.channel().eventLoop().execute(...)` 或 Netty 執行緒安全 API 跳回 EventLoop，**別在業務執行緒直接亂碰非線程安全狀態**。
4. 編解碼若極重，也可考慮獨立 executor 的 `EventExecutorGroup` 掛到特定 handler（面試提到「可以卸」即可）。

**和已有筆記的分工**

- Boss/Worker 誰接連線 → 見 [Netty 執行緒模型](netty-thread-model.md)
- BIO/NIO 對比入門 → 見 [NIO / Netty Event Loop](nio-netty-event-loop.md)
- 本篇聚焦：**永不阻塞 + 卸貨 + 跳回 EventLoop**

## 常見追問／陷阱

「加更多 Worker 就能解決 Handler 阻塞？」

→ **治標不治本**。阻塞任務會吃光更多 EventLoop，上下文切換更慘；正解是 **業務池卸貨 + 限流**。另一陷阱：在業務執行緒 `channel.writeAndFlush` 後假設「一定立刻送出」——寫入仍由 EventLoop 異步刷；要麼加 listener，要麼別在錯誤執行緒假設順序。

## 關聯

- [Netty 執行緒模型](netty-thread-model.md)
- [NIO / Netty Event Loop](nio-netty-event-loop.md)
- [HTTP Keep-Alive 與連線池](http-keepalive-connection-pool.md)

---

## 深入（2026-11-12）：`ctx.executor()` 唔係卸貨，同寫返 EventLoop

### 面試可以點追

「Handler 裡 `ctx.executor().execute(() -> { 查庫; writeAndFlush; })` 算唔算已經卸貨？業務線程寫完 Channel 要注意什麼？」

### 答法

**`ctx.executor()` 就係呢條 EventLoop**

- `ChannelHandlerContext.executor()` 通常返回 **綁定呢個 Channel 嘅 EventLoop**（除非你顯式把 handler 掛到獨立 `EventExecutorGroup`）。
- 所以 `ctx.executor().execute(task)` 只係把任務排進**同一條** EventLoop 隊列尾，**下一個 tick 仍然喺 I/O 線程跑**。查庫、RPC、`Future.get()` 寫喺入面，阻塞效果同直接喺 `channelRead` 寫一樣。
- 口條：**卸貨要丟去你自己建嘅業務池**（或明確配置嘅 `EventExecutorGroup`），唔係 `ctx.executor()`。

**寫返 Channel：跳回 EventLoop**

- Channel 同 pipeline 狀態幾乎假設單線程。業務池做完要 `writeAndFlush`：用 `ctx.channel().eventLoop().execute(() -> ctx.writeAndFlush(...))`（或 Netty 標明線程安全嘅 write API），**跳返**原 EventLoop。
- 好處：同一條連線上嘅 snapshot → 成交 → 撤單，按你提交回 EventLoop 嘅次序串行寫出，唔會喺業務池亂序互踩。
- 業務線程直接 `writeAndFlush` 之後當「已經送出」係陷阱——寫入仍由 EventLoop **異步刷**；要確認就加 listener，要順序就跳返去排隊。

**阻塞時外表係「心跳死咗」**

- `IdleStateHandler`、超時、讀寫都排喺同一條 EventLoop。線程卡喺同步 I/O，心跳任務排喺後面跑唔到 → 對端當死連線、成片用戶一齊斷。
- 監控：EventLoop `pendingTask`／任務延遲（唔係只睇 JVM CPU）；心跳超時要同業務延遲分開告警。

### 追問／陷阱

「加多幾條 Worker 就得？」→ 治標不治本，見上文。另一個常見疊加：喺 EventLoop 上對業務池 `submit().get()`——I/O 線程自己堵住等業務；若業務池拒絕策略係 `CallerRuns`，任務可能**走返 EventLoop 跑**，阻塞再放大。


---

## 進階（2026-12-26）：寫入背壓（高低水位線）與 Direct `ByteBuf` 洩漏排查

### 面試問題

CEX 用 Netty 做 WebSocket 行情推送，遇到弱網慢客戶端時，為什麼即使 EventLoop 完全沒阻塞，服務還是會 Direct Memory OOM？怎麼用高低水位線做背壓，以及 `ByteBuf` 洩漏與跨線程傳遞怎麼防？

### 答法

1. **慢客戶端為何打爆堆外記憶體（`ChannelOutboundBuffer` 積壓）**：
   - 當對端接收慢、本機 TCP 發送緩衝區（`SO_SNDBUF`）寫滿時，Netty 不會阻塞，而是把每次 `writeAndFlush` 的 Direct `ByteBuf` 排進該 Channel 內部的無界佇列 `ChannelOutboundBuffer`。
   - 行情劇烈波動時推送速率 ≫ 客戶端消費速率 → 堆外記憶體一路暴漲，最終拋 `OutOfMemoryError: Direct buffer memory`，而 EventLoop CPU 看起來還不高。
2. **高低水位線背壓（`WriteBufferWaterMark`）**：
   - 每個 Channel 預設低水位 **32KB**、高水位 **64KB**（可透過 `ChannelOption.WRITE_BUFFER_WATER_MARK` 調整）。
   - 當 `ChannelOutboundBuffer` 待發總位元組超過高水位，`channel.isWritable()` 變為 `false`（觸發 `channelWritabilityChanged`）；直到刷出降回低水位以下才恢復 `true`。
   - **CEX 行情實戰**：發送前先檢查 `if (!channel.isWritable())` —— 行情 tick 可**直接丟棄舊包／只保留最新快照合併發送**，切忌硬塞；若持續不可寫超過閾值，主動 `channel.close()` 踢掉慢客戶端保護全局記憶體。
3. **Direct `ByteBuf` 引用計數（`ReferenceCounted`）與跨線程陷阱**：
   - Netty 預設用 `PooledByteBufAllocator`（堆外池化記憶體），靠 `retain()` / `release()` 歸還記憶體池，而非 GC。
   - **誰最後消費誰負責 `ReferenceCountUtil.release(msg)`**：`SimpleChannelInboundHandler` 在 `channelRead0` 返回後會**自動 `release`**，但 `ChannelInboundHandlerAdapter` 不會（若提前 `return` 沒傳給下一個 handler 又沒手動 `release` 就會洩漏）。
   - **跨線程陷阱**：在 `SimpleChannelInboundHandler.channelRead0` 裡直接把 `buf` 丟進業務線程池，`channelRead0` 一結束就會自動把 `refCnt` 減成 0 → 業務線程一讀就報 `IllegalReferenceCountException: refCnt: 0`。必須在丟進線程池前先 `buf.retain()`（或先拷貝成 POJO/byte[]），並由業務線程在 `finally` 裡 `release()`。
4. **洩漏排查手段**：
   - 線上預設 `-Dio.netty.leakDetection.level=SIMPLE`（1% 抽樣，開銷極低）；測試／單機灰度開 `ADVANCED` 或 `PARANOID`（每次分配都記錄堆疊，**切忌全量開線上**）精準定位哪一行沒釋放。
   - 配合監控 `PlatformDependent.usedDirectMemory()` 與 `PooledByteBufAllocator.DEFAULT.metric()`。

### 常見追問／陷阱

- 「`writeAndFlush` 沒加監聽器，寫失敗會進 `exceptionCaught` 嗎？」→ **不會**！異步寫失敗的異常會被 `ChannelFuture` 吞掉，必須顯式加 `ChannelFutureListener.FIRE_EXCEPTION_ON_FAILURE` 或自訂監聽器記錄／關閉連線。
