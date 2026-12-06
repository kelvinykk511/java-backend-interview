# Redis 事務 MULTI/EXEC vs Lua 腳本

## 面試問題

Redis 嘅 `MULTI/EXEC` 算唔算事務？同 Lua 腳本比，「扣庫存」或者「限流」應該用邊個？

## 答法

- **MULTI/EXEC 做到咩**：命令先排隊，`EXEC` 時一次過連續執行，中間唔會插入其他客戶端命令（隔離）。
- **做唔到咩**：
  - **冇回滾**：排隊時語法錯（命令名錯）→ 成個事務放棄；但執行時錯（例如對 String 做 `LPUSH`）→ 嗰條失敗，**其他照樣執行**。
  - **唔可以「先讀再判斷」**：排隊期間攞唔到結果，冇得寫 `if 庫存 > 0 then 扣`。
  - 要條件判斷就加 `WATCH`（樂觀鎖）：被 watch 嘅 key 喺 EXEC 前被改 → EXEC 返回 nil，自己重試。高並發下重試多、浪費。
- **Lua 腳本**：成個腳本喺 Redis 單線程入面一次過跑完，**可以讀、判斷、再寫**，期間冇其他命令插入。扣庫存、限流、釋放分布式鎖（比較 value 先 DEL）都用 Lua。
  - 但 Lua **都冇回滾**：跑到一半 `redis.call` 報錯，之前嘅寫入唔會撤銷。要自己先檢查、後寫。
- **實戰寫法**：
  - 用 `EVALSHA` + 緩存 SHA；遇到 `NOSCRIPT`（重啟/切主後腳本冇咗）就 fallback `EVAL`。Spring 嘅 `DefaultRedisScript` 已經幫你做。
  - 所有 key 經 `KEYS[]` 傳入，唔好喺腳本入面拼 key。
  - Redis 7 可以用 **Functions**（`FUNCTION LOAD`），會持久化同複製，唔怕 NOSCRIPT。

## 常見追問 / 陷阱

- **腳本跑太耐**：Lua 執行期間 Redis 處理唔到任何請求，全部客戶端卡住。超過 `lua-time-limit` / `busy-reply-threshold`（預設 5 秒）其他客戶端收到 `BUSY`，只能 `SCRIPT KILL`（腳本未寫過嘢先殺到）；已經寫過就只得 `SHUTDOWN NOSAVE`。→ 腳本要短，唔好喺入面循環大 key。
- **Cluster 跨 slot**：腳本或 MULTI 涉及嘅 key 必須喺同一個 slot，否則 `CROSSSLOT`。用 hash tag：`stock:{sku1}`、`order:{sku1}`。
- **Pipeline ≠ 事務**：pipeline 只係減少網絡往返，命令之間可以被其他客戶端插隊，亦唔原子。
- 腳本要確定性：Redis 7 預設按效果複製（effects replication），但仍唔好依賴隨機值做業務判斷。

## 一句話

MULTI = 打包連續執行、冇回滾、冇得判斷；Lua = 可以判斷嘅原子操作、都冇回滾、要短、Cluster 要同 slot。

---

## 深入（2026-12-06）：先讀再寫、WATCH 重試風暴、切主 NOSCRIPT

**面試問題**：用 Redis 做「讀額度 → 判斷 → 扣減／凍結」時，`MULTI/EXEC` 包住 `GET` + `DECRBY` 夠唔夠原子？同 `WATCH`、Lua 點揀，各會喺邊度踩坑？

**答法**

- **GET 再 MULTI 寫，唔夠原子**：`MULTI` 只保證 `EXEC` 時排隊命令連續執行、中間唔會插入其他客戶端命令。佢**隔離唔到 EXEC 之前嗰次 GET**。兩個請求都見到額度 10、都判斷夠扣 10，之後各自 `DECRBY` → 超賣。呢個唔係「MULTI 壞咗」，而係事務包唔住你喺 MULTI 外嘅讀。
- **WATCH 係樂觀鎖，熱 key 會打爆**：正確模式係 `WATCH key` → `GET` → 判斷 → `MULTI` … `EXEC`。被改過就 `EXEC` 回 `nil`，自己重試。開盤同一個 `quota:{uid}` 被高頻改，大量請求空轉重試，Redis CPU 同應用重試一齊升。熱路徑（扣額、限流、解鎖）唔適合靠 WATCH。
- **Lua 先至係「讀 + 判斷 + 寫」嘅原子做法**：腳本喺單線程一次過跑完。但 **Lua 都冇回滾**：中途 `redis.call` 對錯類型／缺參數報錯，前面已經做過嘅 `DECRBY` / `SET` **唔會撤**。要先校驗再寫，而唔好邊寫邊賭後面一定成功。
- **EVALSHA 同切主**：SHA 緩存在節點記憶體。重啟或 failover 之後常見 `NOSCRIPT`，要 fallback `EVAL`（Spring `DefaultRedisScript` 已處理）。Redis 7 Functions 會持久化同複製，少呢個問題。
- **Cluster**：腳本／MULTI 涉及嘅 key 必須同一 slot，否則 `CROSSSLOT`。額度同凍結集合要用同一個 hash tag，例如 `quota:{uid}`、`frozen:{uid}`。
- **腳本要短**：Lua 跑緊時呢個實例幾乎處理唔到其他命令。超 `lua-time-limit`（預設 5s）其他客戶端收到 `BUSY`；未寫過先至 `SCRIPT KILL` 得，寫過就只得更重手段。唔好喺腳本入面掃大集合，更唔好幻想喺 Lua 打 HTTP／查庫。

**追問／陷阱**

- **Pipeline ≠ MULTI**：Pipeline 只減 RTT，命令之間可以被插隊，亦唔原子。唔好把「批量發出」講成「事務」。
- `WATCH` 只睇 key 有冇被改，唔等如 MySQL 行鎖；`UNWATCH` / 連線斷開會釋放。
- 腳本入面拼 key（唔經 `KEYS[]`）喺 Cluster 會令代理／槽檢查失效，可能誤寫錯節點。
