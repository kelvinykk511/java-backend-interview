# Kafka Producer acks

## 面試問題

Kafka Producer 的 `acks` 怎麼配？和可靠性、吞吐怎麼權衡？還要和哪個 broker 參數一起看？

## 答法

`acks` 決定「寫成功」要等多少副本確認：

| 值 | 行為 | 取捨 |
|----|------|------|
| `0` | 發出就當成功，不等 broker | 最快，可能丟 |
| `1` | Leader 寫入本地 log 即 OK | 常見折中；Leader 掛掉且未複製時可能丟 |
| `all` / `-1` | ISR 裡所有副本都確認 | 最穩；慢一點，需配合 `min.insync.replicas` |

**實務口訣**

- 交易／資金類：多半 `acks=all` + 合理重試 + 冪等 producer（`enable.idempotence`），下游仍按至少一次做冪等。
- `acks=all` 真正意義是「ISR 全員」；ISR 縮小時行為靠 `min.insync.replicas` 卡下限（不夠就拒寫，寧願失敗也不假成功）。
- 別只盯 acks：還有 `retries`、`linger.ms`／batch、超時。acks 高但重試亂配，仍可能重複寫（所以要冪等／業務鍵）。

## 常見追問 / 陷阱

「`acks=all` 就絕對不丟？」

→ 不保證。若 ISR 縮到只剩 Leader，而 `min.insync.replicas=1`，故障窗口仍可能丟。要一起看 ISR 與 `min.insync.replicas`（常見 ≥2）。

另一陷阱：把 `acks=all` 當 Exactly-Once——它只是「寫入路徑更不易丟」；端到端還要冪等／事務／下游去重。

## 小練習

設了 `acks=all` 但 `min.insync.replicas=1`，跟 `acks=1` 在「Leader 獨活」時差在哪？一句話。

---

## 深入（2026-12-30）：`acks=all` + 冪等 Producer 的保序邊界與背壓超時陷阱

### 面試問題

Kafka Producer 設了 `acks=all` + `enable.idempotence=true`（Kafka 3.0+ 預設開啟），是不是就保證「單分區絕對不丟、不重、不亂序」？如果網路閃斷或 Broker 變慢，`max.in.flight.requests.per.connection`、`delivery.timeout.ms` 和 `max.block.ms` 會怎麼影響發送鏈路？

### 答法

- **先定邊界：`acks=all` + 冪等 ≠ 端到端絕對不丟不重**：
  - **不丟**還需要 Broker 端配合 `min.insync.replicas >= 2`（否則 ISR 縮到只剩 Leader 時 `acks=all` 退化成 `acks=1`）以及 `unclean.leader.election.enable=false`。
  - **冪等**只保證「**單個 Producer 實例生命週期內、單分區**」因客戶端重試導致的不重不亂（Broker 校驗 `PID + Sequence Number`）。Producer 重啟換新 PID、或業務層在 callback 裡手動再 `send()` 一條新紀錄，冪等立刻失效，仍需下游業務冪等鍵兜底。
- **為什麼開了冪等可以把 `max.in.flight.requests.per.connection` 設到 5 仍保序？**
  - Broker 對每個 `(PID, Partition)` 緩存最近 5 個批次的序號；若批次 1 失敗、批次 2 先到，Broker 發現序號不連續會回 `OutOfOrderSequenceException`，等批次 1 重試成功後再接續寫入，兼顧吞吐與分區內有序。若設 `> 5` 啟動直接報錯。
- **發送鏈路最常踩的兩個超時／背壓參數**：
  - **`delivery.timeout.ms`**（預設 2 分鐘）：涵蓋「進 RecordAccumulator 等待 + 發送 + 所有重試」的總時間上限（必須 `>= linger.ms + request.timeout.ms`）。一旦超時直接丟 `TimeoutException`，即使設了 `retries=MAX_INT` 也會停止重試。
  - **`max.block.ms`**（預設 60 秒）：當 `buffer.memory` 被慢 Broker 塞滿、或拉不到 Metadata 時，**連非同步 `producer.send()` 都會直接阻塞呼叫方的業務線程**，直到有空間或超時丟 `TimeoutException`——這常造成 Tomcat／下單線程池瞬間打滿雪崩。

### 常見追問／陷阱

- **「`acks=all` 收到 `TimeoutException` 或 `NotEnoughReplicasAfterAppendException`，這條消息到底寫進去沒？」**
  → **不確定（可能已寫入 Leader 甚至已完成複製，只是 ACK 沒回來）**。切忌把它當作「肯定失敗」就直接標記業務失敗，正確做法是交由 Producer 在 `delivery.timeout.ms` 內自動重試（靠冪等去重）；若最終超時，則走對帳補償或帶業務冪等鍵重發。
