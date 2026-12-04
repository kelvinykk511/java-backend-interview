# Kafka：冪等 Producer 與 Exactly-Once

## 面試問題

Kafka 的「冪等 Producer」解決什麼？跟「Exactly-Once（EOS）」差在哪？後端寫入下游 DB 時還夠不夠？

## 答法

- **至少一次（at-least-once）**：broker 確認前網路超時，Producer 重試 → 可能重複訊息。
- **冪等 Producer**（`enable.idempotence=true`）：同一個 Producer 對**同一個 partition** 帶 `PID + sequence`；broker 丟棄重複序号 → **單分區、單會話內不重複寫 log**。
- **Exactly-Once（事務 Producer）**：跨多 partition／「讀-處理-寫」時用 transactional id；搭配 `isolation.level=read_committed` 的 consumer，才接近端到端 EOS（Kafka 內部）。
- **對 DB 不夠**：Kafka 不重複 ≠ 你的消費端寫 MySQL 不重複。消費端仍要：**業務冪等鍵**（訂單號）、唯一索引、或「先寫 outbox／再標 offset」等。
- **面試一句話**：冪等 Producer 防「重試造成的重複寫入同一 partition」；真正業務 exactly-once 還要消費端冪等 +（必要時）Kafka 事務。

## 常見追問 / 陷阱

「開了冪等就永遠不重複？」

→ 不是。Producer 重啟換 PID、換 partition、或下游 DB 重試，仍可能重複。面試官常接著問：消費端用訂單號做唯一約束怎麼設計。

## 小練習

充值回調先寫 Kafka、再由消費者入帳。只開冪等 Producer、消費者用「自動 commit」且入帳 SQL 無唯一約束——最容易在哪一步重複入帳？你會改哪兩處？

---

## 深入（2026-11-02）：Kafka 事務 + consume-transform-produce

**面試問題**：「讀 topic A → 處理 → 寫 topic B」點樣做到 exactly-once？Kafka 事務點樣實現？

**答法**

- 冪等 producer（PID + 每分區 sequence）只保證**單分區、單會話**唔重複；跨分區、重啟後就唔夠 → 要事務。
- 設 `transactional.id`（穩定、每個實例唯一，例如按輸入分區分配）→ 自動開冪等。
- 流程：`initTransactions()` → `beginTransaction()` → `send()` 去 B → `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` → `commitTransaction()`。
  - 重點：**消費 offset 同輸出消息喺同一個事務提交**，要麼一齊成功要麼一齊作廢。consumer 要關 `enable.auto.commit`。
- 背後：Transaction Coordinator 寫 `__transaction_state`，兩階段提交，最後喺每個分區寫 **commit/abort marker**。
- 下游 consumer 要 `isolation.level=read_committed`（預設係 `read_uncommitted`！），只讀到 **LSO**（Last Stable Offset）之前嘅數據，abort 咗嘅消息會被過濾。

**追問／陷阱**

- **殭屍實例（zombie fencing）**：舊實例 GC 停頓咗，新實例用同一個 `transactional.id` 啟動，`initTransactions()` 會令 epoch +1，舊實例再寫就收 `ProducerFencedException` → 必須關閉，唔好 retry。
- 一個未提交嘅長事務會卡住 LSO → read_committed 嘅 consumer lag 睇落飆升但其實係等緊事務（`transaction.timeout.ms` 預設 60s）。
- EOS 只喺 **Kafka 到 Kafka** 之內成立。寫 DB、調 HTTP、發郵件呢啲外部副作用唔會跟住 rollback → 外部仍然要冪等鍵 / outbox。
- 有成本：每次 commit 要寫 marker，事務太細吞吐跌，通常按批（例如每 100ms 或每 N 條）一個事務。

---

## 深入：冪等 Producer 嘅保證邊界、必備配置、重啟換 PID（2026-12-04 warm-up）

**面試題**：開咗 `enable.idempotence=true`，下單／入帳流水仲會唔會重複？同 Kafka 事務（EOS）、同寫 MySQL 各差喺邊？Producer 進程重啟之後呢？

### 冪等 Producer 實際保證咩

- Broker 用 **PID + producer epoch + 每個 partition 嘅 sequence** 去重：同一個 Producer 會話、同一個分區，網絡超時之後嘅**重試**唔會喺 log 再寫多一條。
- 範圍好窄：只覆蓋「呢個 Producer 實例對呢個 partition 嘅重試」。下面呢啲**唔喺範圍內**：
  - 業務調咗兩次 `send`（用戶雙擊、回調重放、上游至少一次投遞）
  - 發去**另一個 partition**（換咗 key／改咗分區器）
  - **進程重啟**之後用新 PID 再發（見下）
- 冪等 ≠ 唔丟。仍然要 `acks=all`，再配合 `min.insync.replicas` 先擋瘦 ISR；詳見 [ISR / min.insync](isr-min-insync.md)。

### 必備配置，唔好一邊開冪等一邊拆掉

- `enable.idempotence=true` 會要求 `acks=all`、`retries` > 0。較新客戶端預設已開冪等。
- 你再手動設 `acks=1`／`acks=0`「換低延遲」：啟動可能直接失敗，或者等於冇冪等。唔好以為配置寫咗 `idempotence=true` 就一定生效，要睇啟動日誌同實際 `acks`。
- `max.in.flight.requests.per.connection`：舊版本要 ≤ 5 先保證分區內順序；而家有 PID／sequence 之後可以更高，但亂改 `acks` 仍然會令去重失效。

### 重啟換 PID，同事務要分開講

- 冇 `transactional.id` 時，進程掛咗再拉起就係**新 PID**。Broker 唔會同舊 PID 去重；先前 inflight、客戶端本地再 send 一次嘅批次，可以喺 log 出現重複。
- 要跨重啟、跨多個 partition，或者「讀 A 寫 B + 提交消費 offset」原子，先用事務 Producer：穩定且**每個實例唯一**嘅 `transactional.id`、`initTransactions()`／`commitTransaction()`，下游 `isolation.level=read_committed`。細節見上一節。
- 多個 Pod **共用同一個** `transactional.id` 會互相 **fencing**：後啟動嘅抬高 epoch，舊嘅一寫就 `ProducerFencedException`，最後可能只剩一個活實例，或者反覆互踢。

### 對 DB 仍然不夠

- Kafka 事務只包 Kafka 內嘅消息同 offset。同一個方法入面 `INSERT` 賬本，`commitTransaction()` 失敗**唔會**回滾 MySQL；反過來，DB 提交成功、Kafka abort，對賬會對唔齊。
- 入帳／出金仍然要：**業務唯一鍵**、消費端冪等，或者 [Transactional Outbox](../distributed/transactional-outbox.md)。開冪等、開事務都代替唔到呢層。

**面試一句話**：冪等 Producer 只防「同一會話、同一分區嘅重試重複」；重啟換 PID、兩次業務發送、寫 DB，都要另外設計。EOS 仍然只係 Kafka 到 Kafka。

### 追問／陷阱

- 「開咗冪等就 exactly-once？」→ 唔係，連「跨重啟唔重複」都未必有。
- 「Kafka 事務失敗，我寫咗嘅 MySQL 會一齊回滾？」→ 唔會。
- 「所有副本共用一個 `transactional.id` 方便運維？」→ 會互相 fencing，唔可以咁做。
