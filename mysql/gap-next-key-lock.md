# Gap Lock / Next-Key Lock

## 面試問題

InnoDB 在 RR 下怎麼防幻讀？Gap Lock、Record Lock、Next-Key Lock 差在哪？為什麼兩個事務往「同一個空隙」插**不同**主鍵仍可能死鎖？

## 答法

**三種鎖（記公式）**

| 鎖 | 鎖什麼 |
|----|--------|
| Record Lock | 索引上記錄本身 |
| Gap Lock | 索引記錄之間的**間隙**（不含記錄），阻止他事務 INSERT 進該區間 |
| Next-Key Lock | **Record + Gap**（常見記法：左開右閉區間） |

RR 下防幻讀的主力是 **Next-Key**：範圍／部分等值的**當前讀**會鎖住「已有行 + 行前空隙」，別的事務插不進 → 同一事務兩次當前讀不會突然「多出行」。

**幻讀場景（講清楚）**

- 幻讀指：同一事務兩次**當前讀**（`SELECT … FOR UPDATE` / `UPDATE` / `DELETE`）看到「多出來的行」。
- 普通 `SELECT` 在 RR 是快照讀（Read View），看不到他事務新提交的行——那是另一套機制；**別跟 next-key 混談**。
- 跟昨天 [RC vs RR](./rc-vs-rr.md) 連起來：RR = **事務級 Read View**（快照讀）+ **next-key／gap**（當前讀防插入）；當前讀一律走鎖，不是「RR 只靠快照」。

**RC vs RR（鎖）**

- **RC**：通常**沒有 gap lock**（可往空隙插）；當前讀主要 Record Lock → 插入死鎖少很多，但仍有行鎖死鎖。
- **RR**：range／部分等值當前讀可能加 **next-key／gap** → 防幻讀，也更容易 gap 相關死鎖。

**Insert Intention（死鎖經典題）**

- 插入前要先在目標 gap 上拿 **Insert Intention**；若該 gap 已被他事務的 gap／next-key 鎖住 → 等待。
- 多個事務要插**不同 row** 進**同一 gap**，卻各自先持有（或互相等待）該 gap 上的鎖 → 互相等 → **死鎖**。
- 口條：不是「主鍵撞車」才死鎖；**同一空隙上的意向鎖對撞**就夠。

**陷阱**

- **唯一索引等值且命中**：常退化成 **Record Lock**（不再鎖 gap）。
- **非唯一索引／範圍掃描／等值未命中**：更容易加 gap／next-key，鎖範圍也更大。
- 沒合適索引 → 鎖範圍膨脹（甚至接近表級）；`EXPLAIN` 看用哪條索引。
- 寫衝突多、可接受「同事務兩次讀可能不同」時，很多業務改 **RC + 業務防幻**，就是為了少 gap。

## 常見追問 / 陷阱

「RR 下對非唯一索引做 range 當前讀，兩個事務插入『不同』新主鍵為什麼還可能死鎖？」

→ 兩個 INSERT 落在**同一被鎖住的 gap** 裡；各自要 Insert Intention，又可能與對方已持有的 gap／next-key 形成等待環——跟新主鍵是否相同無關。

## 小練習

`SELECT … FOR UPDATE` 掃 `status=1`（非唯一二級索引），事務 A、B 同時再各插一筆 `status=1` 但主鍵不同。畫一下誰鎖了哪個 gap、Insert Intention 怎麼互等。


---

## 深入（2026-11-11）：唯一索引「唔存在」嘅 FOR UPDATE，同「先查再插」陷阱

### 面試問題

RR 下用「先 `SELECT … FOR UPDATE` 再決定是否 `INSERT`」做冪等（例如唯一鍵 `client_oid`）。若呢行**仲未存在**，其實鎖了什麼？兩個事務用**同一個**新 oid、同用**兩個不同**嘅新 oid，分別會點？改 RC 呢？

### 答法

**先溫三種鎖同「何時先有鎖」**

- Record／Gap／Next-Key 嘅定義見上文。普通 `SELECT` 喺 RR 係**快照讀**，唔加呢啲鎖；`FOR UPDATE`／`UPDATE`／`DELETE` 先係**當前讀**。
- **唯一索引等值且命中**：常退化成 **Record Lock**，唔鎖 gap。
- **唯一索引等值但唔命中**（行仲未在）：會鎖住「呢個鍵應該插入嘅 **gap**」（鄰近已有記錄之間的空隙，極端時空表／稀疏區間會去到 **supremum** 一類虛擬記錄，等於鎖住好大一段）。目的係擋住別人插入呢條「幻影行」。

**同一個新 oid**

- T1 `SELECT … FOR UPDATE` 唔中 → 持有該 gap；T2 用同一個 oid 再 `FOR UPDATE` 或 `INSERT`，要喺同一 gap 拿鎖／Insert Intention → **等 T1**。
- T1 再 `INSERT` 並提交後，T2 醒來可能見到行已在，或 `INSERT` 撞唯一鍵（Duplicate）。呢條路徑比較多係「串行 + 重複鍵」，唔一定死鎖；若兩邊仲持有其他鎖、順序相反，先至容易死鎖。

**兩個不同嘅新 oid（面試加分）**

- 若兩個鍵落喺**同一條 gap**（中間冇其他已有記錄），RR 下 T1 為咗「唔存在嘅 A」鎖咗成段 gap，T2 插 B 都要等——**主鍵／oid 根本唔撞車，都會互擋**。
- 空表、冷區、UUID 剛好相鄰，都可能把大量「唔相關」的插入打進同一 gap → 併發崩潰，甚至同 Insert Intention 形成**等待環死鎖**。
- 口條：Gap 鎖嘅粒度係**空隙**，唔係「只鎖你查嘅嗰個值」。

**RC 差在邊**

- RC 一般**唔持有 gap lock**（插入時仍有 Insert Intention／唯一約束檢查）。
- 兩個事務用不同 oid：多數唔會因「同一空隙」互相擋。
- 同一個新 oid：兩邊都可以見到「未存在」，再搶 `INSERT`，一個成功、一個 Duplicate——要用唯一索引兜底，而唔係靠 RR 的 gap 做業務互斥。
- 改 RC **減 gap 死鎖**，但唔等於冇行鎖死鎖，亦唔再靠 next-key 擋當前讀幻讀。

**業務建議（CEX 下單／充值 txid 好常見）**

- 冪等優先：**唯一索引 + 直接 INSERT**，撞鍵當「已受理」，唔好用「先 FOR UPDATE 再插」當並發鎖。
- 真要鎖已有行，先確保等值命中唯一索引；範圍／非唯一二級索引嘅當前讀，鎖範圍可以好大。
- 讀 `SHOW ENGINE INNODB STATUS`／`performance_schema.data_locks` 時，留意 `GAP`／`INSERT INTENTION`／`supremum`，唔好只揾 record 對撞。

### 追問／陷阱

- 「唯一索引就一定冇 gap？」→ 只係**等值命中**時常退化；**唔命中**同範圍掃描仍然有 gap／next-key。
- 「兩個 INSERT 主鍵都唔同，點會死鎖？」→ 同一 gap 上的 gap／Insert Intention 對撞就夠，見上文 Insert Intention。
- 「改 RC 之後仲有死鎖就怪了？」→ 行鎖順序、唯一鍵衝突等待，RC 一樣可以死鎖；只係少咗 gap 呢一類。


---

## 深入（2026-12-25）：鎖相容矩陣、唯一鍵衝突 S 鎖死鎖（RC 也逃不掉）與 `ON DUPLICATE KEY` 陷阱

### 面試問題

1. 為什麼兩個事務可以同時對「同一段空隙」加 Gap Lock，卻在各自 `INSERT` 時死鎖？
2. 已經把 MySQL 隔離級別降成 **RC（Read Committed）**，為什麼三個事務並發 `INSERT` **同一個唯一鍵** 還是會死鎖？
3. 高並發下用 `INSERT ... ON DUPLICATE KEY UPDATE` 做冪等或計數更新，有什麼鎖陷阱？

### 答法

**1. Gap Lock 與 Insert Intention Lock 的鎖相容矩陣（核心口條）**

- **Gap Lock 與 Gap Lock 是相容的（不互斥）**：Gap Lock 的目的只是「不讓別人往這個空隙裡插新行」，所以事務 A 和 B 可以**同時持有同一個 gap 的 Gap Lock**（例如兩者都執行 `DELETE` 或 `SELECT ... FOR UPDATE` 一條不存在的記錄）。
- **Gap Lock 會阻塞 Insert Intention Lock（插入意向鎖）**：當 A 和 B 接著各自執行 `INSERT` 時，都要先申請該 gap 的 Insert Intention Lock；A 被 B 的 Gap Lock 擋住，B 被 A 的 Gap Lock 擋住 → **經典交叉死鎖**。
- 反過來：**Insert Intention Lock 與 Insert Intention Lock 之間是相容的**（只要不是同一行主鍵衝突，多事務可以並發往同一個 gap 插入不同行）。

**2. 三事務並發 `INSERT` 同一唯一鍵（RC 也逃不掉！）**

場景：表有唯一鍵 `tx_hash`，T1、T2、T3 同時 `INSERT` 同一個 `tx_hash='0xabc'`：
1. **T1** 先插入成功，持有該記錄的 **X 鎖（行鎖）**，尚未提交。
2. **T2、T3** 接著插入同一 `tx_hash`，InnoDB 做唯一性檢查（duplicate-key check）時發現衝突，**不論 RR 還是 RC**，T2 和 T3 都會在該記錄上申請 **S 鎖（共享鎖）** 並進入等待隊列（等 T1 決定提交還是回滾）。
3. **T1 發生異常並 ROLLBACK**，釋放 X 鎖。
4. **T2 和 T3 同時獲得 S 鎖**（S 與 S 相容）！接著兩者都準備把這行插進去，都需要升級申請 **X 鎖（或 Insert Intention + X）**：T2 等 T3 釋放 S 鎖，T3 等 T2 釋放 S 鎖 → **立即觸發死鎖（Deadlock）**，InnoDB 回滾其中一個事務。

> **關鍵結論**：改成 **RC** 只能去掉大多數範圍掃描／不存在記錄引起的 Gap Lock，但**唯一性衝突檢查（duplicate-key check）依然會加 S 鎖／Next-Key 檢查**，所以「並發插同一唯一鍵 + 持有者回滾」在 RC 下照樣死鎖。

**3. `INSERT ... ON DUPLICATE KEY UPDATE`（IODKU）的坑**

- 發生唯一鍵衝突轉 UPDATE 時，InnoDB 需要鎖定衝突行（在 RR 下若涉及多唯一索引，甚至會鎖住比預期更大的 Next-Key 範圍）；高並發搶同一熱點鍵時極易引發死鎖或鎖等待超時。
- MySQL 8.0 之前（以及部分版本下的自增鎖模式），IODKU 撞鍵後自增 ID 仍會遞增產生空洞。

**線上治理建議（CEX 充值／冪等表）**

- **應用層先擋重複**：充值回調／冪等鍵先用 Redis `SETNX` 或按 `tx_hash` 路由到單一分區／單線程隊列，減少同一鍵同時打進 DB。
- **縮短事務＋減少回滾**：`INSERT` 冪等記錄單獨盡快提交，不要在同一個大事務裡夾帶容易失敗回滾的外部 RPC。
- **捕獲 Deadlock（1213）做有限次重試**：唯一鍵並發衝突下的死鎖在所難免，業務層把冪等寫入包一層短重試（或直接 `INSERT IGNORE` 配合影響行數判斷，避免多餘回滾）。

### 追問／陷阱

- 「如果 T1 不是 ROLLBACK，而是 **COMMIT** 呢？」→ T1 提交釋放 X 鎖後，T2、T3 拿到 S 鎖時確認該唯一鍵已真實存在，兩者都會直接報 **Duplicate entry（1062）** 失敗，而**不會死鎖**。所以這個死鎖的觸發條件必須是「T1 回滾（或鎖被刪除）」！
