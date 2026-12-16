# Raft：選主同日誌複製

## 面試題
用簡單嘅話講 Raft 點樣選 leader、點樣保證已提交嘅數據唔會丟？（etcd、Kafka KRaft、Consul 都用佢）

## 答案要點
- **三種角色**：follower / candidate / leader。`term`（任期）單調遞增，好似「第幾屆」。
- **選舉**：
  - follower 喺 election timeout（隨機，例如 150–300ms，隨機係為咗避免大家同時參選）內收唔到 leader 心跳 → `term+1`，變 candidate 拉票。
  - 每個節點每個 term **只投一票**，而且只投畀日誌「至少同自己一樣新」嘅候選人（先比最後一條日誌嘅 term，再比 index）。
  - 攞到**過半票**就當選，即刻發心跳。
- **日誌複製**：
  - 寫請求只去 leader → 寫自己日誌 → 並行 `AppendEntries` 發畀 follower。
  - **過半節點落盤**就算 commit → apply 到狀態機 → 回覆 client；commit index 隨下一次心跳通知 follower。
  - `AppendEntries` 帶 `prevLogIndex/prevLogTerm`，對唔上就往前退再試；follower 衝突嘅日誌會被 leader 覆蓋（leader 永遠唔刪自己嘅日誌）。
- **點解已 commit 唔會丟**：commit 要過半有，當選又要過半票且日誌要夠新 → 兩個「過半」必有交集 → 新 leader 一定有齊所有已 commit 日誌。
  - 細節：leader 只會用「當前 term」嘅日誌計過半嚟 commit（論文 Figure 8），所以新 leader 上任先寫一條 no-op。
- **節點數**：3 個容 1 個壞、5 個容 2 個壞；偶數冇額外好處。跨機房常見 2+2+1。
- **對比你熟嘅**：Redis 主從 / Sentinel 係異步複製，failover 會丟寫；Kafka ISR 唔係多數派（minISR 控制）；ZooKeeper 嘅 ZAB 同 Raft 好似。

## 常見追問 / 陷阱
- **網絡分區時舊 leader 仲收唔收寫？** 會收，但永遠湊唔夠過半 → commit 唔到 → client 超時。新 leader 喺多數派嗰邊選出；網絡恢復後舊 leader 見到更高 term 自動降做 follower，未 commit 嘅日誌被覆蓋。
- **讀直接讀 leader 會唔會讀到舊值？** 會：佢可能已經被取代都唔知。解法：
  - **ReadIndex**：讀之前先同過半節點確認自己仲係 leader（etcd 預設 linearizable read）。
  - **Lease read**：靠租約時間，快啲但依賴時鐘。
  - etcd 嘅 serializable read 可以由任何節點讀，快但可能舊。
- **PreVote**：被隔離嘅節點不停自增 term，恢復後會打擾集群；PreVote 先試探「有冇機會贏」先真正加 term。


## 2026-12-16 延伸：選舉風暴、term 持久化、舊 leader 寫入

**場景**：5 節點 etcd 做配置中心，跨機房延遲抖動時反覆選主，寫入成批超時，重啟後某個節點 term 倒退。

- **反覆選主（選舉風暴）**：心跳要喺 election timeout 內到達。心跳間隔、網絡延遲同 GC/磁碟卡頓加埋接近甚至超過 timeout，follower 誤以為 leader 死咗就發起選舉，打斷正常服務。
  - 調法：election timeout 要明顯大過 heartbeat interval 乘幾倍（etcd 預設 heartbeat 100ms、election 1000ms），同埋大過網絡 RTT 抖動同停頓。timeout 太長就係故障後恢復慢。
  - 隨機 timeout 減少同時參選，但唔解決 timeout 本身太短。
  - 節點頻繁 GC 或磁碟 fsync 慢，都會令心跳處理延遲。
- **term 要持久化**：投票同 term 要落盤（etcd WAL）。如果重啟後 term 倒退，節點可能喺同一個 term 投第二次票，破壞「每 term 最多一個 leader」。
- **未 commit 嘅寫會點**：client 喺寫入超時時唔知結果。可能已 commit 但回覆丟失，亦可能被新 leader 覆蓋。所以 client 要帶唯一請求 id，由狀態機去重，重試先安全。
- **日誌無限增長**：定期做 snapshot，截走舊日誌；落後太多嘅 follower 直接收 snapshot。
