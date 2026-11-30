# Redis 主從複製（全量 / 增量 / PSYNC）

## 面試問題

Redis 主從複製點運作？從庫斷線重連後一定要全量同步嗎？

## 答法

### 首次同步（全量）

1. replica 發 `PSYNC ? -1`
2. master 回 `FULLRESYNC <replid> <offset>`
3. master `bgsave` fork 出 RDB 發給 replica；期間新寫命令暫存喺該 replica 的 **replication buffer**（client output buffer）
4. replica 清空舊數據、載入 RDB → 回放 buffer → 之後持續命令傳播（**異步**）

### 斷線重連（增量）

- replica 發 `PSYNC <replid> <offset>`
- **replid 對得上**且 **offset 仍喺 `repl_backlog`**（環形緩衝，預設 1MB）範圍內 → master 回 `CONTINUE`，只補缺口
- 否則 → 全量

### PSYNC2（4.0+）

- 切主後新主保留舊 **replid** 做 **replid2**；其他從庫可以增量接上
- 正常重啟可從 RDB 讀回 replid / offset

### 異步複製與 WAIT

- 主宕機時未傳到從庫的寫會丟
- `WAIT numreplicas timeout` 可等 N 個副本 ack，但仍**唔等於強一致**

### 調參（面試常問）

| 參數 | 要點 |
|------|------|
| `repl-backlog-size` | ≈ 寫入速率 × 可容忍斷線秒數 × 2（例：每秒 2MB、容忍 60 秒 → 至少 ~240MB） |
| `client-output-buffer-limit replica` | 太細 → 全量期間 buffer 爆 → 連接被斷 → 再全量，形成死循環 |
| `repl-diskless-sync` | 大實例可考慮無磁碟全量同步 |

### 從庫過期 key

- 從庫唔主動刪，等主庫 `DEL` 傳播
- 3.2+ 讀從庫時已過期 key 會返回不存在

**面試一句話**：首次全量 RDB + buffer；斷線靠 replid + offset 對 backlog 做增量；對唔上就全量；複製默認異步，要控丟窗靠 WAIT 或業務設計。

## 常見追問 / 陷阱

**(a) 讀寫分離**

→ 會讀到舊數據（複製延遲）。要求讀己之寫嘅場景：**讀主**或**帶版本號**。

**(b) 主從 ≠ 高可用**

→ Failover 要靠 **Sentinel** / **Cluster**；主從只解決讀擴展同備份。

**(c) 腦裂**

→ 被隔離嘅舊主繼續收寫，恢復後變從庫會被**全量覆蓋** → 寫入丟失。用 `min-replicas-to-write 1` + `min-replicas-max-lag 10` 令失去從庫嘅主**拒寫**，把丟失窗口限制喺約 10 秒內。

## 小練習

主從延遲 200ms，用戶改密碼後立刻用舊 token 打從庫校驗 —— 你會怎麼設計路由或版本校驗？

## 深入：全量死循環、從庫舊數據、WAIT 唔等於持久化（2026-11-30 warm-up）

**面試題**：主從網絡閃斷幾十秒之後，從庫開始 FULLRESYNC，高峰寫入下反覆斷開、一直做唔完；期間有讀請求打到從庫。點解走唔到增量？點排查同預防？全量期間讀從庫會見到咩？

### 點解唔係增量

- 增量只喺 **replid 對得上**，而且從庫嘅 offset **仍然喺 `repl_backlog`**（環形緩衝，**預設 1MB**）裏面先會 `CONTINUE`。
- 寫入速率 × 斷線時間一旦超過 backlog，主庫 log 會見 `Unable to Partial resync ... lack of backlog` → **FULLRESYNC**。呢個同「斷線夠唔夠耐可以自動恢復」無關，係窗口細唔細。
- `repl-backlog-size` 建議 ≈ 寫入速率 × 可容忍斷線秒數 × 2。每秒幾十 MB 嘅寫入，1MB 只夠幾十毫秒，閃斷 20 秒一定全量。

### 全量做唔完：output buffer 死循環

- 全量期間 master 要 `bgsave`／fork 出 RDB（或 diskless 直接在線傳），期間新寫入暫存喺該 replica 嘅 **client output buffer**。
- 預設 `client-output-buffer-limit replica` 係 **hard 256MB、soft 64MB 60 秒**。高峰下傳 RDB 尚未完成，buffer 已爆 → 主庫踢線 → 從庫重連。若 backlog 仍然對唔上（甚至比 buffer 更細），又再全量 → **死循環**。
- 只加大 output buffer、唔改 backlog，斷線之後仍然好容易再走全量；只加大 backlog、soft limit 仍係 64MB／60s 時，舊版 Redis 亦可能因 soft limit 反覆踢從庫。兩者要一齊估：backlog 覆蓋「可容忍斷線嘅寫入量」，hard limit 要夠全量傳輸期間繼續寫入嘅量，再留餘地。
- 大實例可考慮 `repl-diskless-sync`，減少主庫先落盤再傳送。
- 排查：`INFO replication`（`master_link_status`、`master_sync_in_progress`、兩邊 offset／lag）；`INFO stats` 嘅 `sync_full`、`sync_partial_ok`、`sync_partial_err`；主庫 log 嘅 backlog 不足同 output buffer exhausted。

### 全量／斷開期間讀從庫

- 全量時從庫要清空舊數據再載入 RDB，期間唔穩，唔可以當正常只讀節點。
- `replica-serve-stale-data` **預設 yes**：主從連結斷開（或未完成同步）時，從庫仍然用**舊數據**回覆。限額、session、已讀己之寫呢類關鍵讀，唔好默認打從庫；要就要接受延遲，或者主從斷開時改返錯而唔係舊值（視業務把呢個參數設 `no`）。
- 複製默認**異步**。主宕機時未傳到從庫嘅寫會丟。

### `WAIT` 保證唔到嘅嘢

- `WAIT numreplicas timeout` 只係等 N 個副本**記憶體裏收到**呢條命令，**唔等於**副本已 fsync，亦唔等於跨故障嘅強一致。
- `WAIT 1 100`（100ms）喺延遲或全量進行中可能等唔到就返回；之後讀從庫仍然可以係舊值。不要用佢當「已持久化、可以安心讀從庫」。
- Failover 之後，客戶端若仲寫**舊主**（DNS／連線池未切），呢啲寫喺舊主降從、全量覆蓋之後會消失。主從本身唔係高可用，要 Sentinel／Cluster，並且客戶端要跟新主；可用 `min-replicas-to-write` + `min-replicas-max-lag` 令失去從庫嘅主拒寫，縮細腦裂窗口。

### 追問／陷阱

- 以為「有從庫就係 HA／唔會丟數據」。
- 以為 `WAIT` = 持久化成功或強一致。
- 閃斷後只加大 output buffer 或只加大 backlog，忽略兩者要一齊覆蓋寫入量。
- 關鍵讀默認打從庫，又依賴預設 `replica-serve-stale-data yes`。
