# Redis Hash 與 Pipeline

## 面試問題

什麼場景用 Redis `Hash` 比用一堆獨立 `String` key 更好？`Pipeline` 解決什麼問題？

## 答法

- **Hash**：一個 key 下多個 field→value（物件字段、用戶資料片段、配置項）。
  - 優點：一次 `HGETALL` / 批量 `HMGET`；比 N 個獨立 key 更好管理、常更省記憶體（小 field 壓縮）。
  - 典型：用戶 profile 片段、訂單狀態欄位、幣對行情的多個欄位。
- **別濫用**：超大 Hash（field 過多）會變成大 key；要掃描 / 過期單一 field 時，Hash 的 TTL 是整 key 級，field 不能單獨設過期（需業務自行處理或拆 key）。
- **Pipeline**：客戶端一次把多條命令打包送出，再一次讀回多個回應，減少 **RTT 往返**。
  - 適合：批量寫入、批量讀、初始化預熱。
  - **不是事務**：中間不會原子全成全敗；要原子用 `MULTI/EXEC` 或 Lua。
- **面試一句話**：Hash 管「一個實體的多個欄位」；Pipeline 砍網路來回，但不保證原子。

## 常見追問 / 陷阱

「Pipeline 和 `MGET` / Lua 怎麼選？」

→ 同類型批量讀優先原生批量命令；跨命令、要邏輯判斷用 Lua；只是「少幾次 RTT、命令彼此獨立」用 Pipeline。Pipeline 太大可能撐爆輸出緩衝或超時，要分批。

## 小練習

要把 100 個用戶的 `name`、`status` 從 Redis 撈出來，用 100 次 `HGET`、一次 Pipeline 包 100 次、還是別的做法？你會怎麼選並一句話說明理由？

---

## 深入（2026-11-06）：Hash 編碼、Pipeline 非原子、同連接佔用

### 面試問題

用戶錢包餘額（多幣種）／profile 多 field 點存？Pipeline 批量寫同 `MULTI/EXEC`、一次 `HMGET` 有咩分別？Pipeline 太大會點爆？

### 答法

**Hash 適用同限制**

- **適合金額、profile、配置**：一個 `user:{id}` Hash，field = `USDT` / `BTC` / `name` / `kycStatus`……一次 `HMGET` 攞多個 field，語意清晰。
- **小 Hash 省內存**：field／value 都短且數量少時，Redis 用 **listpack / ziplist** 緊湊編碼；超過 `hash-max-listpack-entries` / `hash-max-listpack-value`（或舊 ziplist 閾值）就升級成 hashtable，內存同 CPU 變差。
- **大 Hash = big key**：上萬 field 嘅 `HGETALL` 阻塞事件循環、主從複製／遷移痛苦；要拆 key（按業務分片）或改用 String + 前綴。見 [big-key](big-key.md)。
- **field 冇獨立 TTL**：`EXPIRE` 只作用喺整個 key。單一 field 要過期 → 自己喺 value 加過期時間戳判斷，或拆成獨立 String key。

**Pipeline vs 原生批量 vs 事務**

| 手段 | 減 RTT | 原子 | 說明 |
|---|---|---|---|
| 多次單命令 | ❌ | 每條自身原子 | 最慢 |
| **Pipeline** | ✅ | ❌ 非事務 | 打包送出；中間別人命令可插入；部分成功部分失敗都可能 |
| `HMGET` / `HGETALL` / `MGET` | ✅（一條命令） | 該命令原子 | **同 key 多 field 優先 HMGET**，唔好 Pipeline 包 N 次 `HGET` |
| `MULTI/EXEC` | 視實現 | ✅ 隊列原子執行 | 樂觀鎖常配 `WATCH`；見 [transaction](transaction-multi-vs-lua.md) |
| Lua | ✅ | ✅ 腳本內原子 | 要邏輯判斷、條件寫入用呢個 |

- Pipeline **唔係事務**：只係客戶端緩衝／少 RTT。要「扣餘額 + 寫流水」原子 → Lua 或 `MULTI/EXEC`，唔係 Pipeline。
- 對**同一個 Hash** 撈多個 field：一次 `HMGET key f1 f2 f3` 優於 Pipeline 打三條 `HGET`（命令數少、服務端更省）。
- Pipeline 適合：**跨好多唔同 key**、命令彼此獨立、只想減往返（例如預熱 1 萬個 key 嘅 `SET`）。

### 追問／陷阱

- **Pipeline 太大**：一次塞幾萬條 → 客戶端／伺服器 **output buffer** 爆、超時、連接被殺。要**分批**（例如每 500～2000 條 flush 一次），同監控 `client-output-buffer-limit`。
- **同步 Pipeline 佔住連接**：Jedis 傳統 sync pipeline 期間連接被佔，連接池變相變細；Lettuce 异步／reactive 較唔會堵死，但仍要限併發同批次大小。高併發下連接池大小同 pipeline 批次要一齊估。
- **Cluster**：Pipeline 入面 key 要落喺同一 slot（或讓客戶端按 slot 分組），否則 `MOVED`／跨槽失敗。
- 小練習參考答：100 用戶各要 `name`+`status` → **100 次 `HMGET user:{id} name status`**，再用 Pipeline **分批**包呢 100 條（或 Redis 7+ 有需要再考慮其他）；唔好 200 次單 `HGET`，亦唔好假設 Pipeline = 事務。

## 關聯

- [Big Key](big-key.md)
- [MULTI vs Lua](transaction-multi-vs-lua.md)

---

## 深入（2026-12-19）：Redis 7.4 `HEXPIRE`、Cluster Pipeline 跨槽同部分失敗重試

### 面試問題

Redis Hash 嘅單個 field 到底能唔能夠獨立設 TTL？喺 Redis Cluster 下用 Pipeline 跨唔同 slot 會點？如果 Pipeline 中間報錯或者客戶端超時，可唔可以成批重試？

### 答法

**1. Hash Field 獨立過期：版本分水嶺**

- **Redis 7.4 之前**（線上大量 6.x / 7.0 / 7.2）：**唔支援** field 級 TTL，`EXPIRE` 只作用喺整條 Hash key；要過期只能拆成獨立 String key，或者喺 value 內帶過期時間戳由業務判斷。
- **Redis 7.4+**（2024 年發佈）：原生新增 **`HEXPIRE` / `HPEXPIRE` / `HTTL`**，可以為單個 field 設過期時間。
- **陷阱**：就算升級到 7.4+，**都唔好把幾十萬用戶塞入同一個大 Hash**——單 key 依然會落喺單個 slot（單節點熱點）、`HGETALL`／遷移／複製依然有 big key 風險；高基數數據應該拆 key 或分桶（sharded hash）。

**2. Redis Cluster 下嘅 Pipeline 行為**

- 原生多 key 命令（如 `MGET`）跨 slot 會直接報 **`CROSSSLOT`**；但 **Pipeline 係多條獨立命令**，唔係單條跨槽命令。
- 實際表現睇客戶端：
  - **Jedis**：傳統 `JedisCluster` 唔提供開箱即用嘅跨 slot Pipeline，需要自己先用 **CRC16(key) % 16384** 按節點分組，再對每個 master 節點分別發 Pipeline，仲要處理槽遷移時嘅 `MOVED` / `ASK` 重定向。
  - **Lettuce**：支援異步發送（`setAutoFlushCommands(false)` → 批量發 → `flushCommands()`），底層會按 slot 路由去對應節點嘅連接各自 flush；但跨節點仍然**無原子性**、唔保證跨節點順序。
- **批次上限**：無論單機定 Cluster，都要分批（通常 **500～2000 條**或按 byte 大小切分），避免撐爆 `client-output-buffer-limit` 或阻塞單線程事件循環。

**3. 部分失敗、超時同隊頭阻塞（生產常踩坑）**

- **中間報錯唔回滾**：Pipeline 第 5 條命令報 `WRONGTYPE`，第 6～100 條照常執行；結果列表只係逐條返回各自成功或錯誤。
- **Timeout ≠ 冇執行**：客戶端收到 `SocketTimeoutException`，可能 server 已經執行完大部分甚至全部命令，只係回包慢／網路抖。如果 Pipeline 內係**非冪等寫命令**（如 `INCRBY` / `HINCRBY` 扣額度、`LPUSH`），**直接整批重試會導致雙扣／重複寫入**！
  - 解法：改用冪等寫（例如直接 `SET` 最終狀態），或者帶 requestId 嘅 Lua 腳本做去重，而唔係裸 `HINCRBY` + 超時重試。
- **隊頭阻塞（HoL Blocking）**：如果 Pipeline 內混入慢命令（如大 key `HGETALL`），喺 Redis 單線程執行模型下會拖慢整批回應，甚至阻塞同一條共用連接上嘅其他請求。

### 追問／陷阱

- 「用 Pipeline 打包 `MULTI ... EXEC` 係咪又快又原子？」→ 可以減少 `MULTI` / 命令 / `EXEC` 之間嘅 RTT（好多客戶端 transaction 本身就用 pipeline 送），但 **Cluster 下 `MULTI/EXEC` 所有 key 必須同 slot**（靠 `{hashTag}`），而且如果唔配合 `WATCH` 或 Lua，仍然冇條件判斷能力。
