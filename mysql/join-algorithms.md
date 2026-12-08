# MySQL JOIN 算法：NLJ / BNL / Hash Join + 小表驅動大表

## 面試問題

`SELECT ... FROM orders o JOIN users u ON o.user_id = u.id` 喺 MySQL 入面係點執行？點解成日話「小表驅動大表」？被驅動表連接字段冇索引會點？

## 答法

- **驅動表 vs 被驅動表**：外層 loop 嗰張叫驅動表，每一行拎去內層表搵匹配。`EXPLAIN` 第一行通常就係驅動表。
- **Index Nested-Loop Join（NLJ）**：被驅動表連接字段**有索引** → 每行驅動表做一次 B+ 樹查找。成本約 `N × log M`，N 越細越好 → 所以「小表驅動大表」。
- **被驅動表冇索引**：
  - **8.0.18 之前：Block Nested-Loop（BNL）**。將驅動表一批行塞入 `join_buffer`，再全表掃被驅動表逐行對比。比較次數仍然係 `N × M`，只係減少掃表次數。`Extra: Using join buffer (Block Nested Loop)`。
  - **8.0.18+：Hash Join**（8.0.20 起完全取代 BNL）。細嗰邊建 hash 表（build），大嗰邊掃一次去 probe，等值連接近似 `N + M`。`Extra: Using join buffer (hash join)`。buffer 唔夠會落盤分塊。
- **「小表」要點理解**：唔係睇整張表大細，係睇**過濾條件之後參與 join 嘅行數 × 需要嘅列**。WHERE 過濾完得 100 行嘅大表都可以係「小表」。
- **BKA / MRR**：被驅動表用二級索引查回表時，MRR 將主鍵排序再回表，順序 I/O 更快；BKA 係 NLJ + MRR。

## 常見追問 / 陷阱

- **`LEFT JOIN` 唔可以隨便換驅動表**：左表一定係驅動表；但如果 WHERE 對右表字段做非 NULL 過濾（例如 `WHERE u.status=1`），優化器會改寫成 INNER JOIN，可以重新揀順序。
- **連接字段類型 / 字符集唔一致**（例如 `varchar` vs `int`、`utf8` vs `utf8mb4`）→ 隱式轉換令被驅動表索引失效，NLJ 退化成 hash join / 全表掃。線上好常見。
- **`STRAIGHT_JOIN`** 可以強制左表做驅動表，但係止痛藥；先修統計信息（`ANALYZE TABLE`）同索引。
- 大廠規範常寫「禁止超過 3 表 join」：原因係執行計劃難預測 + 難分庫分表，唔係 MySQL join 一定慢。CEX 場景：分庫之後跨庫 join 做唔到，通常改為應用層兩次查詢或寬表 / 冗餘字段。

關聯：[EXPLAIN 與索引選擇性](explain-index-selectivity.md)、[慢查詢排查](slow-query-troubleshooting.md)

---

## 深入（2026-12-08）：LEFT JOIN 嘅 ON vs WHERE、hash join 落盤

### 面試問題

想列出某日**所有**訂單，包括未成交嘅，用 `LEFT JOIN fills`。有人將右表條件 `f.status = 'SETTLED'` 寫喺 `WHERE`，未成交訂單全部消失。將條件搬去 `ON` 就返晒。點解？另外 EXPLAIN 見到 `hash join`，被驅動表明明有索引，點解唔行 NLJ？hash join 係咪一定喺內存做到 N+M？

### 答法

- **ON 係連接條件，WHERE 係連接之後再過濾**：
  - `ON f.order_id = o.id AND f.status = 'SETTLED'`：右表只拎 SETTLED 嘅行嚟配；配唔到嘅左表行照樣保留，右表列補 NULL。
  - `WHERE f.status = 'SETTLED'`：LEFT JOIN 已經產生「右表全 NULL」嘅行，`NULL = 'SETTLED'` 係 UNKNOWN，呢啲行被 WHERE 丟走 → **LEFT JOIN 實際變成 INNER JOIN**。
- **例外：`WHERE f.id IS NULL` 係刻意要嘅 anti-join**（搵「冇成交嘅訂單」），唔算寫錯。
- **半吊子修法**：`WHERE (f.status = 'SETTLED' OR f.id IS NULL)` 只救返「一筆成交都冇」嘅訂單；有成交但全部唔係 SETTLED 嘅訂單，右表列唔係 NULL，照樣消失。要保留所有訂單，條件要放 `ON`。
- **有索引都可能 hash join**：優化器按**成本**揀。被驅動表係二級索引、要回表，而驅動表過濾後行數好多，每次隨機回表好貴 → 可能改為掃一次被驅動表 + hash。
- **索引根本用唔到**：連接字段類型唔一致（BIGINT vs VARCHAR）、字符集／collation 唔同、對列套函數 → 退化成 hash join。
- **版本**：8.0.18 hash join 只用於有等值條件嘅 inner join；**8.0.20 起**取代 BNL，外連接、semi／anti join、非等值 inner join 都可以用 hash join。
- **落盤**：build 側（通常細嗰邊，要計**過濾後行數 × 需要嘅列寬**）放唔入 `join_buffer_size`，就分塊寫臨時文件，probe 側每個 chunk 再讀一次 → 唔再係一次過 N+M。
- **排查**：`EXPLAIN ANALYZE`（8.0.18+）睇實際行數同時長；`EXPLAIN FORMAT=TREE` 分得清 hash join／NLJ 同 build 喺邊邊；optimizer trace 睇點解唔揀索引。

### 常見追問／陷阱

- `STRAIGHT_JOIN` 只改驅動順序，**改唔到** ON／WHERE 嘅語義；buffer 唔夠嘅根因都唔係順序。
- 加大 `join_buffer_size` 係 session 級、每條 join 各自分配，並發高會食內存；先減少 build 側行數同列（只 SELECT 需要嘅列、先過濾），或者令被驅動表用得返索引行 NLJ。
- 分庫分表之後跨庫 join 做唔到：應用層兩次查詢（先攞訂單，再 `IN` 批量攞成交），或者冗餘寬表。
