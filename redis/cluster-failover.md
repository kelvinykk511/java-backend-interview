# Redis Cluster Failover

## 面試問題

Redis Cluster 某個 master 掛了，failover 怎麼走？客戶端會看到什麼？跟單機 Redis 差在哪？

## 答法

**角色與偵測**

- 每個 hash slot 由一個 **master** 負責寫；通常配 **replica** 異步複寫。
- 節點彼此心跳；超過 **`cluster-node-timeout`** 多數派認為該 master 失敗（PFAIL → FAIL）→ 進入 failover。

**選主（簡化）**

1. 該 master 的 replica 們發起選舉（帶 epoch）。
2. 多數 master 投票；勝出的 replica **升主**，接管原 slot。
3. 叢集配置 epoch 遞增並廣播新拓撲。

**客戶端影響**

- 打到舊節點／錯節點：常見 **`MOVED`**（永久重定向，slot 已歸新主）或連線失敗後重連。
- **`ASK`**：遷移中的臨時重定向（reshard），跟 failover 的 `MOVED` 不同，別混。
- SDK 必須能**刷新 slot map**、重連；否則會持續打錯節點或超時。
- Failover 窗口內該 slot **可能短暫不可寫**。

**寫入安全**

- 預設**異步**複寫：剛寫進舊 master、尚未傳到 replica 的資料**可能丟失**（跟異步主從同一取捨）。

**vs 單機 Redis（面試常踩）**

| | 單機 | Cluster |
|---|---|---|
| 故障 | 整實例掛＝全掛（或靠哨兵另套） | 單 master 掛 → 該 slot 的 replica 升主 |
| 客戶端 | 連一個 endpoint | 要懂 slot／MOVED／拓撲刷新 |
| 多 key | 任意 | **同 slot**（或 hash tag）才能跨 key 原子／事務 |
| 一致性 | 單點無複寫丟窗 | 異步複寫仍有極短丟窗 |

**面試一句話**：超時被多數派判定 FAIL → replica 選舉升主並廣播 slot；客戶端靠 MOVED／刷新拓撲接上，並接受異步複寫下的極短丟資料風險。

## 常見追問 / 陷阱

「開了 replica 就一定不丟資料？」

→ 否。預設異步；要更強需業務層（寫後確認、或接受更高延遲）。另一陷阱：維護／手動 `CLUSTER FAILOVER` 後客戶端快取舊拓撲 → 錯路由或超時。還有：把 Cluster 當單機用（跨 slot 事務／`KEYS`／單連接假設）會踩坑。

## 小練習

CEX 熱路徑用 Redis Cluster 做成交緩存。自動 failover 後部分鍵讀到舊值、部分超時。你會先查節點／epoch、客戶端 slot 快取，還是業務 TTL？為什麼？


## 深入：偵測窗口、選主資格、CLUSTERDOWN、客戶端舊拓撲（2026-12-03 warm-up）

**面試題**：CEX 用 Redis Cluster 做持倉／限額緩存。某 master 短暫 GC 或閃斷之後，有時成個叢集報 `CLUSTERDOWN`，有時只有部分 slot 超時；failover 後有 Pod 仍打舊節點、部分鍵消失。把 `cluster-node-timeout` 調到幾百毫秒「切快啲」係咪就穩？有 replica 係咪一定自動升主？

### 從「掛咗」到「新主可寫」中間有空窗

- 心跳超過 **`cluster-node-timeout`**（預設 15s）先標 **PFAIL**；要 **多數 master** 都認為失敗，先升成 **FAIL**，該組 replica 先可以選舉。
- 選舉有先後：複製 **offset 較新**嘅 replica 較早發起，需要拿到 **多數 master 嘅票**，勝出後升主、抬高 **config epoch**、廣播 slot 新歸屬。客戶端之後先會收到 **`MOVED`**，或打到已降從嘅舊主時收到 **`READONLY`**。
- 所以 ping 唔通 ≠ 已經切完。呢段空窗該 slot **唔可寫**。若業務超時遠短過 node-timeout，請求會先失敗——唔等於 Cluster 冇做 failover。

### 調細 timeout 唔等於更快更穩

- 把 `cluster-node-timeout` 調到幾百 ms，JVM safepoint／短暫網絡抖會被當成 master 已死，**假 failover** 反覆換主，丟寫同超時往往更多。
- **`cluster-replica-validity-factor`**（預設 10）：replica 同舊主斷開太耐、數據太舊，會被當成無效、**唔參加選舉**。「有從庫但升唔成」常見係呢個檢查，而唔係選舉壞咗。設 0 可關閉，但可能把很舊嘅副本升上去，丟更多已 ack 嘅寫入。
- **`cluster-replica-no-failover yes`**：呢條 replica 只讀、唔會自動升主。跨機房備援好常見，唔好當成 HA 副本。
- 該 master **根本冇合格 replica**（未配、掛咗、太舊、被 no-failover）：呢段 slot 會一直不可用，直到舊主返來。

### `CLUSTERDOWN` 同單 slot 失敗要分開

- **`cluster-require-full-coverage`** 預設 **yes**：任何一個 slot 暫時冇人服務（舊主已 FAIL、新主未就緒），**成個叢集**幾乎所有命令都回 `CLUSTERDOWN Hash slot not served`，包括仲活住嘅分片。熱路徑好多會改成 **no**，令其他 slot 繼續服務，再用告警補嗰段。
- 面試要講清：呢個唔係「所有 master 都掛咗」，而係覆蓋率策略。

### 寫入安全同手動切主

- 複製仍然預設 **異步**：已寫入舊主、未傳到即將升主嘅 replica，切主後**會丟**。`WAIT` 只等副本記憶體 ACK，唔等於跨故障強一致。詳見 [主從複製](master-replica-replication.md)。
- **`CLUSTER FAILOVER`**：協調式，盡量等 replica 追上先切。
- **`FORCE`**：唔等舊主同意，但仍走選舉。
- **`TAKEOVER`**：**跳過選舉／多數票**直接升主。分區時用得唔好會雙主／腦裂，只適合成不了多數、人工介入嘅最後手段。

### 客戶端仲寫舊節點

- 智能客戶端必須能 **刷新 slot map 同連線**。Lettuce 遇 `MOVED`／斷線通常會適應性刷新，但 **週期 topology refresh 往往要自己開**；只靠偶然一次重定向，有啲 Pod 會持續打舊地址，表現係超時、`READONLY`、或重試打轉。
- 舊主喺少數派分區超過 node-timeout 之後應拒寫；但超時窗口內，加上本地快取，可以出現「部分鍵仲喺舊視圖、部分已經 `MOVED`」。
- Cluster **唔用 Sentinel**。唔好把「等 VIP／DNS 指去新主」套過來，要靠叢集協議 + 會刷新拓撲嘅 SDK。同 slot 遷移期間嘅 `ASK` 亦唔好混：failover 完成後係永久 `MOVED`，見 [Hash Slot](cluster-hash-slot.md)。

**面試一句話**：多數派確認 FAIL 之後，合格 replica 先選得上；空窗期間 `require-full-coverage` 可能令成個叢集 CLUSTERDOWN。客戶端要刷新拓撲，並接受異步複製下嘅丟寫風險。盲目調細 node-timeout，換嚟嘅往往係假切主。

### 追問／陷阱

- 「有 replica 就一定能自動切？」→ 唔一定：太舊、no-failover、選唔到多數票，都會升唔成。
- 「timeout 調細就少丟數據？」→ 假切主、反覆換主通常丟得更多。
- 「failover 後讀到舊值／鍵消失，一定係客戶端 bug？」→ 先分三件事：異步複製丟咗未跟上嘅寫、SDK 仲打舊主、定讀到未追上嘅 replica。
