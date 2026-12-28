# 熱點 Key 重建（擊穿／Stampede）

## 面試問題

熱點緩存剛好過期，瞬間幾千請求同時 miss，怎麼避免一起打垮 DB？（和穿透、雪崩怎麼分）

## 答法

**先對齊名詞（別混）**

- **擊穿（stampede）**：一個**熱點** key 過期 → 併發重建打 DB。
- **穿透**：key **根本不存在** → 每次都打 DB（空結果也要短 TTL／布隆）。
- **雪崩**：大量 key **同時**過期，或 Redis 掛了 → 流量整體砸庫。

**三種重建策略（面試主線）**

1. **互斥鎖 / Singleflight**：只有拿到鎖的請求查 DB 並回寫；其他人短暫等待或讀舊值。代價：鎖超時、單點重建延遲。
2. **邏輯過期**：value 裡帶 `expireAt`，物理上永不過期；過期後仍返回舊值，並**異步**觸發一次重建。代價：短暫讀到舊數據（可接受則很香）。
3. **熱點永不（或極長）過期 + 主動更新**：寫路徑刪/更新緩存；讀路徑幾乎不 miss。代價：寫複雜、要防漏更新。

面試口訣：**熱點少用「純 TTL 到期再全員重建」；用鎖串行化，或邏輯過期換一致性窗口。** 可接受舊值 → 優先邏輯過期；要強一致 → 互斥＋超時降級。

**實作細節（加分）**

- 鎖用 Redis `SET key token NX PX`，釋放要核對 token（防誤刪別人的鎖）。
- **等待方必須設超時**：否則 miss 潮下「等鎖」把 Tomcat／業務線程池與隊列打滿——DB 還沒倒，HTTP 先 503／超時雪崩（Spring MVC 尤其痛）。
- 空結果仍要短 TTL 緩存，否則擊穿修了、穿透還在。

## 常見追問 / 陷阱

「加分布式鎖重建，是不是就 Exactly-Once 寫入緩存了？」

→ 鎖只保證「同時只有一個去查 DB」。DB 查完、寫 Redis 前進程掛了，別人還會再查一次——**可接受的重複查庫**，不是業務冪等問題。別把緩存重建鎖和「扣款冪等」混談。另：**鎖＋無限等待 = 線程池排隊陷阱**，跟「有沒有鎖」一樣常考。

## 小練習

秒殺商品詳情頁，QPS 極高、可接受 1～2 秒舊庫存展示：互斥鎖和邏輯過期你選哪個？為什麼？若選互斥，等待超時與線程池隊列要怎麼設才不會先把自己打掛？


---

## 深入（2026-11-13）：熱 key ≠ 擊穿，CEX 行情價點防

### 面試可以點追

「BTCUSDT 最新成交價緩存在一個 Redis key，平常 Redis CPU 已經偏高；key 一過期 MySQL 被打爆。熱 key、擊穿、穿透有咩分別？加把分布式鎖就夠未？」

### 答法

**三個詞分清（同 11-09 穿透筆記對照）**

| 問題 | 特徵 | 典型防法 |
|------|------|----------|
| **穿透** | key **從不存在** → 每次打 DB | Bloom／空值短 TTL（見 [布隆與穿透](bloom-filter-penetration.md)） |
| **擊穿（stampede）** | **一個熱點** key 剛好過期 → 併發重建打 DB | 互斥／singleflight、邏輯過期、寫路徑主動更新 |
| **熱 key** | 就算**未過期**，流量集中喺極少 key → Redis 單線程／單分片被打滿 | 本地緩存、過期抖動、讀 replica、拆 key／多副本快照 |

CEX 典型熱 key：標記價／指數價、盤口最優價、熱門幣對 ticker、熱門用戶持倉。擊穿修嘅係「別一起打 DB」；熱 key 修嘅係「別所有讀都打同一個 Redis key」。兩者成對出現，只鎖 DB 重建解決唔到 Redis CPU。

**重建：鎖只串行化查庫**

- 互斥鎖／singleflight：一人查 DB 回寫，其他人短等或讀舊值。鎖用 `SET key token NX PX`，釋放核對 token。
- **等鎖一定要超時／立即降級**：無限忙等會令 Tomcat／網關線程池先滿，DB 還沒倒，接口已經 503。
- 邏輯過期：物理不過期，value 帶 `expireAt`；過期仍回舊值，**異步**觸發一次重建。可接受 1～2 秒舊行情時，呢個通常比互斥更穩。
- 熱點極長 TTL + 寫路徑主動更新：讀路徑幾乎不 miss。

**熱 key 本體：先擋在應用進程**

- 進程內 Caffeine／單飛（`compute`／Guava `LoadingCache`）：同一個 JVM 只打 Redis／DB 一次。
- 本地同 Redis TTL **加隨機抖動**，避免多 Pod 同時啟動或同時過期變成「對齊 stampede」。
- Redis Cluster 下一個熱 key 只落喺**一個 slot／一個節點**；監控 `hotkeys`、單分片 CPU、該 key QPS。讀多可考慮副本讀或把快照拆到多個只讀 key（視一致性窗口）。

### 追問／陷阱

「有分布式鎖就係只查一次 DB？」→ 否。鎖 TTL 短過重建時間會再放一群人進去；重建中間進程掛了，別人會再查一次——緩存重建允許重複查庫，唔好同扣款冪等混談。另一陷阱：所有 Pod 只做 Redis 層 singleflight、進程內無互斥，20 個實例仍可能 20 次同時查庫，而且等鎖期間 Redis 本身仲係熱 key。


---

## 深入（2026-12-28）：線上熱 Key 定位與 Caffeine + Redis 多級緩存實戰

### 面試問題

Redis Cluster 某分片 CPU 突然飆到 95%，懷疑是熱點 Key。(1) 線上怎麼安全定位熱 Key？(2) 加了進程內 Caffeine 本地緩存後，怎麼處理**多 Pod 本地緩存一致性**（如費率／風控參數更新）？(3) Caffeine 的 `refreshAfterWrite` 和 `expireAfterWrite` 在防擊穿上有什麼差別？

### 答法

**1. 線上定位熱 Key（由輕到重，嚴禁生產開 `MONITOR`）**

- **`redis-cli --hotkeys`**：底層基於 `OBJECT FREQ`，前提是 `maxmemory-policy` 為 LFU 類（`allkeys-lfu` / `volatile-lfu`），否則直接報錯；內部會 `SCAN` 全庫，大實例建議在從庫或低峰執行。
- **Proxy／客戶端採樣（最推薦）**：在 Redis Proxy 或應用側（Lettuce/Jedis 攔截器，配合滑動窗口 Top-K／HeavyKeeper）統計高頻 key，發現即自動推給各 Pod 升入本地緩存（如京東 hotkey 思路）。
- **旁路抓包**：`tcpdump` / eBPF 抓短時間流量離線分析，對 Redis 主進程零影響。
- **反模式**：生產開 `MONITOR` 會把所有命令同步複製到輸出緩衝區，直接令吞吐腰斬甚至打爆記憶體。

**2. 多級緩存（Caffeine + Redis）一致性**

- **允許秒級舊值**（行情、幣對展示）：本地短 TTL（如 3～5s）+ 隨機抖動，簡單且抗故障。
- **要求快生效**（費率、風控開關、下架幣種）：更新 DB → 更新／刪除 Redis → **發 Redis Pub/Sub（或 MQ 廣播）通知所有 Pod 失效本地 key**；**必須保留本地兜底 TTL**，防網路閃斷或重啟時漏收廣播。

**3. Caffeine `refreshAfterWrite` vs `expireAfterWrite`**

- **`expireAfterWrite`**：到期後舊值直接失效，併發請求若走 `get(key, loader)` 雖會單飛（singleflight），但所有線程都要**阻塞等待**這次載入完成，形成 P99 毛刺。
- **`refreshAfterWrite`**（配 `LoadingCache` + 異步 `Executor`）：到期後由第一個請求在背景異步刷新，**其餘請求立刻拿到舊值返回**，無等待毛刺；實務上會同時配一個較長的 `expireAfterWrite` 兜底，避免冷 key 長期殘留過期數據。

### 常見追問 / 陷阱

- **Redis Pub/Sub 不是可靠消息**：沒有持久化與 ACK，Pod 重啟或斷線重連期間的失效通知會直接丟失，絕對不能「只靠 Pub/Sub、本地永不過期」。
- **本地緩存把 JVM 打爆**：Caffeine 不設 `maximumSize`／`maximumWeight` 或緩存大對象（如整張深度簿），會讓 Old Gen 迅速膨脹觸發頻繁 Full GC。
