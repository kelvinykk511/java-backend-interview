# Redis 單線程點解咁快？6.0 io-threads 改咗乜？

## 面試題
Redis 係單線程，點解仲咁快？6.0 之後仲算唔算單線程？

## 答案要點
- **「單線程」講嘅係命令執行**：讀寫數據由一條主線程順序做。持久化（BGSAVE/AOF rewrite 用 fork 子進程）、`UNLINK`/lazyfree、AOF fsync 由後台線程做。
- **快嘅原因**：
  - 純內存操作，冇磁碟隨機 IO。
  - IO 多路復用（epoll）：一條線程管幾萬條連接，邊條 socket 有數據就處理邊條。
  - 冇鎖、冇線程切換，命令天然原子。
  - 數據結構高效：SDS、listpack、skiplist、hashtable 漸進式 rehash。
- **真正瓶頸**通常係網絡 IO 同單核 CPU，唔係內存。
- **6.0 io-threads**：多線程只負責「讀 socket + 解析協議」同「寫回應」，**命令執行仍然單線程** → 原子性唔變，業務唔使加鎖。預設 `io-threads 1`（即關），讀都多線程要另開 `io-threads-do-reads yes`。只有高 QPS、網絡係瓶頸先值得開，線程數少過 CPU 核數（例如 4 核開 2–3）。

## 常見追問 / 陷阱
- **單線程 = 一條慢命令卡死全部人**：`KEYS *`、大 key `DEL`、大 Hash `HGETALL`、長 Lua、O(N) 命令。改用 `SCAN`/`HSCAN`、`UNLINK`、拆 key；用 `SLOWLOG GET` 搵兇手。io-threads 救唔到慢命令，因為執行仍然喺主線程。
- **「每條命令原子」≠「多條命令原子」**：`GET` 再 `SET` 中間可以被其他 client 插隊 → 用 `INCR`、`SET NX`、Lua 或 `MULTI/EXEC`。
- 想用多核：開多個實例 / Redis Cluster 分片，而唔係指望單實例多線程。

相關：[big key](big-key.md)、[熱 key](hot-key-rebuild-stampede.md)

---

## 深入（2026-12-23）：Reactor 事件循環、`io-threads` 邊界與非命令主線程卡頓

### 面試可以點追

開咗 Redis 6.0 `io-threads` 之後，點解行情 Redis 嘅 P99 依然會突然飆到幾百 ms，而 `SLOWLOG` 仲要冇乜慢命令？`io-threads` 設到等於 CPU 核數係咪越快？

### 答法

**1. `io-threads` 的真實邊界**

- Redis 6.0+ 多線程只負責 **Socket 讀寫 + RESP 協議解析／序列化**；**命令執行本身仍在主線程單線程順序執行**（所以單條命令天然原子）。
- 預設 `io-threads 1`（關閉）；讀也要多線程必須另設 `io-threads-do-reads yes`。
- 流程帶有同步屏障：主線程分派 Socket → IO 線程並行讀並解析 → 主線程統一順序執行命令 → IO 線程並行寫回。
- **不要設到等於或大於 CPU 總核數**：線程過多會造成上下文切換，並與 BGSAVE／AOF 後台線程搶核，反而拉高尾延遲。官方建議 4 核設 2–3、8 核設 6，超過 8 幾乎無收益。要吃滿多核應靠 **Redis Cluster 多分片／多實例**。

**2. `SLOWLOG` 沒慢命令，但 P99 飆高的「非命令主線程卡頓」（面試加分位）**

- **`fork()` 瞬間阻塞**：BGSAVE、AOF rewrite、主從全量同步都需要 `fork()` 複製進程頁表。實例內存越大（如 20GB+），頁表複製越久，主線程會直接卡幾十到幾百 ms；若 Linux 開了 **THP（Transparent Huge Pages）**，寫時複製（COW）每次改一小塊都要複製 2MB 大頁，延遲更會放大。
- **`appendfsync everysec` 撞上磁碟 I/O 繁忙**：雖然 `fsync` 在後台線程做，但主線程寫 AOF buffer 前會檢查「上次後台 `fsync` 是否超過 2 秒未完成」——如果磁碟被 BGSAVE／rewrite 打滿導致 `fsync` 卡住，**主線程也會被阻塞等待**。
- **集中過期／淘汰未開 `lazyfree`**：大量 key 在同一秒過期（單次主動淘汰最多可佔主線程 25ms），或觸發 `maxmemory` 淘汰 Big Key。

**3. 生產排障與治理順序**

1. `SLOWLOG GET`（先排慢命令，注意只記命令執行耗時，不含排隊與 `fork`）。
2. `LATENCY LATEST` / `LATENCY DOCTOR`（能抓出 `fork`、`aof-fsync-always`、`aof-write-pending-fsync`、`expire-cycle` 等非命令事件）。
3. `INFO persistence` 看 `latest_fork_usec`，系統層關閉 THP、避免同機重 I/O 混部。
4. 單實例控內存上限（常見 8–16GB 以內），開啟 `lazyfree-lazy-*`，過期時間加隨機 jitter；要擴容靠分片而不是把單實例做巨無霸。

### 追問／陷阱

- 「`SLOWLOG` 顯示每條命令都 < 1ms，代表 Redis 沒問題？」→ 錯。`SLOWLOG` 只記錄命令執行本身，**不包含網絡傳輸、排隊等待、`fork` 停頓與 AOF 刷盤阻塞**；一定要配合 `LATENCY DOCTOR` 與客戶端 RTT／連接池指標一起看。
