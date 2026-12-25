# Kafka：Consumer Rebalance

## 面試問題

Kafka Consumer Group 什麼時候會 rebalance？Eager vs Cooperative 差在哪？對 lag／重複消費有什麼影響？怎麼少觸發？

## 答法

**何時觸發**

- 成員**加入／離開**（啟動、宕機、滾動發布）。
- 超過 `session.timeout.ms`／`max.poll.interval.ms` 被協調器踢出。
- 訂閱的 topic **分區數變化**等。
- 目標：把 topic-partition **重新分配**給組內消費者。

**過程直覺**

- 停／撤銷舊分配（視協議）→ 算新分配 → 再消費。
- 窗口內可能短暫「某些分區沒人消費」→ **lag 短衝**。

**Eager vs Cooperative sticky**

| | Eager（舊 stop-the-world） | Cooperative sticky |
|---|---|---|
| 撤銷 | 先撤銷**全部**分區再重派 | 只撤銷「必須搬走」的分區 |
| 體感 | 全組停一下，抖動大 | 其餘分區可繼續，抖動小 |
| 方向 | 舊行為 | 新版 client 預設方向 |

**對 lag／重複的影響**

- 窗口內吞吐掉零／變慢 → lag 上升。
- 已 **commit** 的 offset 不丟；**未提交**的在新 owner 上可能**再消費一遍**（at-least-once 常態）。
- 坑多半是**重複、亂序窗口、本地狀態失效**，不是 broker 刪消息。

**怎麼減少不必要的 rebalance**

- 業務別堵住 poll：合理 `max.poll.interval.ms`／`max.poll.records`；處理加快或異步化。
- **靜態成員** `group.instance.id`：短時間重啟協調器會等，不立刻當新人踢走 → 滾動發布少抖。
- 用 **cooperative sticky**；狀態外置（Redis／DB），別假設「分區永遠黏同一實例」。
- 回調 `onPartitionsRevoked` 裡**別做重活／阻塞**。

**面試一句話**：成員進退／超時觸發重分配；Eager 全撤、Cooperative 只撤必要；未提交 offset 可能重複，用靜態成員＋cooperative＋別堵 poll 減震盪。

## 常見追問 / 陷阱

「rebalance 會不會丟消息？」

→ 提交過的不丟；未提交的可能**重複**。另一常見：滾動發布没用靜態成員／cooperative → 每次上下線全組抖、lag 突然飆。

## 小練習

三副本消費者滾動發布，每次重啟 lag 衝一波再回落。你會先開 `group.instance.id`、改 cooperative，還是先加大 `max.poll.interval.ms`？各解哪類問題？


---

## 深入（2026-11-11）：同 lag 聯查時多講一句

排查「lag 漲＋頻繁 rebalance」時，優先分清踢人原因係 **session（心跳）** 定 **`max.poll.interval.ms`（poll 被堵／批次太慢）**，再決定用靜態成員減滾動發佈震盪，定係先修處理循環。細節同假好轉（亂加大 interval）見 [consumer-lag](consumer-lag.md) 2026-11-11 節。

靜態成員唔係萬能：實例永久下線後，協調器仍會等到 timeout 先把分區轉走，故障轉移會變慢——要權衡「發佈少抖」同「掛咗更遲切走」。


---

## 深入（2026-12-25）：CooperativeSticky 兩輪機制、KIP-848、Static Membership 踩坑與 Listener 分工

### 面試問題

1. `CooperativeStickyAssignor` 既然已經不用 stop-the-world，為什麼還是要「兩輪」rebalance？Kafka 4.0+ 的 **KIP-848（新 Consumer Group Protocol）** 又解決了什麼？
2. K8s 部署下開 `group.instance.id`（Static Membership）有什麼踩坑點？
3. `ConsumerRebalanceListener` 的 `onPartitionsRevoked` 跟 `onPartitionsLost` 差在哪？為什麼 `onPartitionsLost` 裡**不能** `commitSync()`？

### 答法

**1. CooperativeSticky（兩輪）vs KIP-848（Broker 端驅動）**

- **CooperativeSticky（增量協作）**：
  - 第 1 輪：全組上報現有分區，Group Leader 算出目標分配；需要搬走的分區先通知舊 owner **只撤銷這幾個分區**（其餘分區照常消費，不全組停頓）。
  - 第 2 輪：確認撤銷完成後，才把這些分區分配給新 owner——避免同一分區短暫出現兩個消費者同時寫 offset／重複處理。
- **KIP-848（Next Generation Consumer Rebalance Protocol，Kafka 3.7+ 預覽、4.0 正式預設方向）**：
  - 舊協議（即使 Cooperative）仍由 **client 端的 Group Leader** 算分配，且要等全組在 `JoinGroup/SyncGroup` 同步屏障對齊，只要一台 client 卡住或 GC，全組就卡。
  - KIP-848 把分配計算搬到 **Broker（Group Coordinator）**，消費者只靠輕量心跳就能拿到自己的增減分區指令，**消除全局同步屏障與 client 端 Leader 單點**，大型消費者組（數百實例）擴縮容抖動大幅下降。

**2. Static Membership（`group.instance.id`）在 K8s 的坑**

- **坑 1（最致命）：多個實例共用同一個 `group.instance.id`**。Broker 認定這是同一個靜態成員重連，會直接把舊實例 **fence（`FencedInstanceIdException`）** 踢出組；若兩台不停重啟／重連，會陷入互相踢人的風暴。
- **坑 2：K8s Deployment Pod 名稱每次重建都隨機**。若直接把 Pod name 當 `group.instance.id`，滾動發布時新 Pod 名字跟舊 Pod 不同，協調器當成「新成員加入 + 舊成員超時才下線」，不但沒省掉 rebalance，反而讓舊分區空等 `session.timeout.ms` 才移交。
- **正確用法**：Static Membership 適合 **StatefulSet**（穩定序號如 `consumer-0`, `consumer-1`），且合理設定 `session.timeout.ms`（夠撐過單 Pod 重啟，但不至於宕機後黑洞太久）；一般無狀態 Deployment 優先用 **CooperativeSticky**（或升級後開 KIP-848）即可。

**3. `onPartitionsRevoked` vs `onPartitionsLost`**

| 回調 | 觸發時機 | 正確做法 |
|---|---|---|
| `onPartitionsRevoked` | 正常 rebalance，你還持有分區，即將體面交出 | 同步提交（`commitSync`）已處理完的 offset、flush 本地緩衝，**別做長阻塞** |
| `onPartitionsLost` | 異常被踢出組（例如超過 `max.poll.interval.ms`／心跳斷線），分區**已被別人接走** | **千萬不要 `commitSync`**（會拋 `CommitFailedException` 或更糟）；只清理該分區的本地狀態／緩存、中止進行中的本地任務 |

### 追問／陷阱

- 「已經換成 `CooperativeStickyAssignor`，滾動升級時為什麼還是發生 Eager 全停？」→ 舊版滾動升級時如果配置裡只寫 `CooperativeStickyAssignor`，與還在跑 `RangeAssignor` 的舊節點沒有共同協議會報錯或無法加入；正確做法是兩階段滾動：第一輪配置 `RangeAssignor,CooperativeStickyAssignor`，全集群升級後第二輪再拿掉 `RangeAssignor`。
