# Kafka 消費失敗：重試 + 死信（DLT）設計

> 相關：[消息順序](./message-ordering.md)、[consumer rebalance](./consumer-rebalance.md)、[冪等](../distributed/idempotency.md)、[消息丟失](./message-loss-end-to-end.md)

## 面試問題

消費者處理某條消息失敗（例如下游返 503），點設計重試同死信，**唔好卡死成個 partition，又唔丟消息**？

## 模範答案

- **先分類錯誤**：
  - 可重試：超時、503、鎖衝突。
  - 唔可重試（毒消息）：反序列化失敗、數據非法、業務規則拒絕 → 唔好重試，直接入 DLT。
- **第一層：原地短重試**：少次數 + 退避（Spring Kafka `DefaultErrorHandler` + `ExponentialBackOff`，失敗會 seek 返去同一 offset）。總等待時間要遠小於 `max.poll.interval.ms`，否則被踢出 group 觸發 rebalance。
- **第二層：重試 topic（非阻塞）**：例如 `orders-retry-10s` → `orders-retry-1m` → `orders-retry-10m` → `orders-dlt`。原 partition 提交 offset 繼續行，唔阻塞後面消息。Spring 用 `@RetryableTopic`。
- **DLT 要帶齊上下文**：headers 記原 topic/partition/offset、異常類型同 message、重試次數、首次失敗時間；有告警 + 人手/工具重放；重放必須冪等。
- **送 DLT 失敗就唔好提交 offset**，否則真係丟咗。
- **整體係 at-least-once** → 消費端必須冪等（業務唯一鍵 / 去重表）。

## 常見追問／陷阱

- **重試 topic 會打亂順序**：同一 key 嘅後續消息會比失敗嗰條先處理。對順序敏感（帳戶入帳/扣款）：
  - 要麼原地阻塞重試 + 告警（犧牲吞吐保順序）；
  - 要麼做 **key 級 park**：一條入咗 retry，同 key 後續消息都要跟住排去 retry/暫存，直到前面成功。
- **喺 retry consumer 入面 `Thread.sleep` 等延遲** → 超 `max.poll.interval.ms` → rebalance 風暴。正確做法係 `pause/resume` 分區（Spring 已內置 back-off 機制）。
- **反序列化錯誤發生喺 listener 之前**：唔配 `ErrorHandlingDeserializer` 會不斷拉同一條、無限循環。
- 唔好將所有異常都重試：業務校驗失敗重試 100 次都係失敗，只會塞爆 retry topic。

---

## 深入（2026-12-08）：毒消息、DLT 寫入次序、退避 sleep 觸發 rebalance

### 面試問題

消費者見到 lag 直線上升，同一 offset 一直重拉，仲不停 rebalance；日誌係反序列化失敗。另一段代碼 catch 到業務異常之後先 `commitSync`，再異步 `kafkaTemplate.send(dlt)`。重試用 listener 入面 `Thread.sleep` 做退避。三處各有咩問題？

### 答法

- **反序列化錯誤喺 listener 之前發生**，業務 try/catch 同預設 error handler 都接唔到，consumer 會不斷重新 fetch 同一條壞消息 → 卡住成個 partition。解法：value（同 key）用 `ErrorHandlingDeserializer` 包住原本嘅 deserializer，佢將錯誤放入 header，交俾 `DefaultErrorHandler`，就可以直接送 DLT。
- **人手撥 offset 跳過壞消息**（`--shift-by 1`）等於**靜默丟消息**：冇記錄、冇告警、冇得重放。要跳都要先將原文落到 DLT 或檔案。
- **先 commit 再寫 DLT = 可能丟**：異步 send 失敗（broker 抖、DLT topic 唔存在、權限）冇人知，原 offset 已經過咗。正確次序：**DLT 發送成功（同步等 ack，或喺 callback 確認）先提交原 offset**。Spring `DeadLetterPublishingRecoverer` 預設會等發送結果；自己寫 recoverer 要保留呢點。
- **listener 內 `Thread.sleep` 計入 poll 間隔**：時間由上一次 `poll()` 返回計到下一次 `poll()`。一條消息原地重試幾次，或者一批 `max.poll.records` 條都失敗，總 sleep 超過 `max.poll.interval.ms` → 被踢出 group → rebalance → 重複消費 → 再失敗，形成風暴。
- **正確退避**：用 error handler 嘅 back-off（會 seek 返同一 offset 再交返），長延遲用 retry topic 分級；要停某分區就 `pause`／`resume`，唔好霸住消費線程。

### 常見追問／陷阱

- **DLT 重放唔冪等**：原消費可能已經做咗一半（例如已寫帳本先拋異常），重放就重複入帳。DLT 消息要帶業務唯一鍵，重放前查狀態機。
- **retry topic／DLT 嘅分區數同原 topic 唔同**：Spring 預設嘗試用同一 partition，DLT 分區較少會發送失敗；要配置 partition resolver。
- **所有異常都重試**：數據非法、業務拒絕屬於唔可重試，應直接入 DLT（`addNotRetryableExceptions`）。
