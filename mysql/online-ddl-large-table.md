# 大表 Online DDL（加列／改結構）同 MDL 卡死

## 面試題

千萬級線上訂單表要加一個可空列，點樣盡量唔影響寫入？如果出現大片 `Waiting for table metadata lock`，通常發生咗咩事？

## 標準答案

- **先問可不可以 INSTANT**。`ALGORITHM=INSTANT` 只改數據字典，唔重建表、唔複製行，秒級完成，期間可以繼續 DML。
  - 8.0.12 起支援 **表尾**加列，而且加列在可走 INSTANT 時會把它當預設算法。
  - 8.0.29 起多數情況可以喺**任意位置**加／刪列；每次 INSTANT 加／刪會產生一個 row version，最多 64 個（`INFORMATION_SCHEMA.INNODB_TABLES.TOTAL_ROW_VERSIONS`），到上限就要先 `INPLACE`／`COPY` 重建，計數先會歸零。
- **生產請寫明 `ALGORITHM=INSTANT`**。唔支援就立即報錯，你再改方案。如果唔指定算法，一旦 INSTANT 用唔到（見下方限制），MySQL 可能**默默改走 `INPLACE`／`COPY` 重建**，主庫 IO、從庫延遲一齊爆。
- **INSTANT 用唔到就唔好硬喺高峰直接 ALTER**。
  - `INPLACE`：視乎操作可能仍要重建表，耗 IO；即使 `LOCK=NONE` 准併發 DML，複製延遲同磁碟仍然要還。
  - `COPY`：建新表再拷數據，寫入影響最大，線上大表基本唔用。
  - 工具：忙表優先 **gh-ost**（跟 row binlog 灌影子表，可暫停／限速，唔使觸發器）；**pt-osc** 用觸發器同步變更，高峰寫會放大，未必「更穩」。兩者都要有主鍵／唯一鍵，**cut-over 仍然要短暫 MDL**，長事務一樣擋得住。
- **MDL 先於「快唔快」**：任何 DDL（包括 INSTANT）都要攞表嘅排他 MDL。前面有長事務／未提交查詢拎住共享 MDL，DDL 就停喺 `Waiting for table metadata lock`；之後新嚟嘅查詢、DML 要等呢把排他鎖，會**再排喺呢個 DDL 後面**，整張表看起來死咗。INSTANT 只係搶到鎖之後好快，**搶鎖之前一樣可以卡死業務**。
- **排查同操作順序**：
  1. `SHOW PROCESSLIST`、`information_schema.innodb_trx`、`performance_schema.metadata_locks`，搵「自己唔係 Waiting、但持住呢張表」嘅長事務（好多時係 `Sleep`／對帳沒 commit）。
  2. 結束或殺掉呢條事務，唔好先殺 DDL 本身（殺咗個等緊嘅 DDL，下一次仲會撞同一把鎖）。
  3. DDL 設合理 `lock_wait_timeout`，低峰執行；重建類操作要盯從庫延遲，必要時先喺從庫／預發演練。

## 常見追問／陷阱

- 「8.0 加列一定 INSTANT，唔會鎖」✗。以下情況 INSTANT 用唔到，唔寫 `ALGORITHM` 就可能重建：8.0.29 之前喺中間插列、`ROW_FORMAT=COMPRESSED`、表有 FULLTEXT、臨時表、同一次 ALTER 夾咗唔支援 INSTANT 嘅操作、已達 64 個 row version、加 **AUTO_INCREMENT** 列或改欄位類型等。就算真係 INSTANT，等 MDL 期間一樣會堵後面所有語句。
- 「`LOCK=NONE`／半同步就唔會卡、唔會有延遲」✗。`LOCK=NONE` 只描述重建期間可否 DML，唔取消 cut-over／開波嗰一下排他 MDL；半同步保證嘅係 binlog 到達從庫 relay，唔係 apply 完、更唔係冇 MDL。
- 「改用 pt-osc 就一定更穩」✗。觸發器令每個寫都多一次維護；busy 訂單表通常 gh-ost 更合適。工具代替唔到「先清長事務」。
- 從庫要重放同一套 DDL／重建，主庫看起來幾秒、從庫可能落後好多；讀寫分離環境要一齊睇延遲。

## 一句話總結

能 INSTANT 就顯式指定；否則用 gh-ost 等工具控速。DDL 卡住先查長事務同 MDL 排隊鏈，唔好假設「加列＝冇鎖」。
---

## 深入：InnoDB `INPLACE` 三階段、`row_log` 爆掉與 `gh-ost` 無觸發器切表（2026-12-31）

### 面試題

執行大表 `INPLACE` Online DDL（例如加二級索引或重建表）時，InnoDB 內部是怎麼做到「邊改結構邊允許並發讀寫」的？為什麼高併發寫入下常報 `innodb_online_alter_log_max_size` 錯誤，以及 `gh-ost` 的原子切表是怎麼避開鎖表風險的？

### 標準答案

- **InnoDB `INPLACE` Online DDL 三階段**：
  1. **Prepare（準備）**：短暫拿**排他 MDL**，建立臨時數據字典／新索引結構，隨後**降級為共享 MDL**（允許並發 DML）。
  2. **Execute（執行，耗時最長）**：掃描主鍵聚簇索引，在外部排序緩衝（`innodb_sort_buffer_size` / `innodb_tmpdir`）建新索引或重建表；**期間所有並發 `INSERT/UPDATE/DELETE` 會記錄到記憶體／臨時檔的增量日誌 `row_log`**。
  3. **Commit（提交）**：再次短暫升級回**排他 MDL**，把 `row_log` 最後一點增量重放到新表／新索引，替換數據字典元資料後釋放鎖。
- **`ERROR 1799: innodb_online_alter_log_max_size` 為什麼會爆**：
  - 預設上限只有 **128MB**。高寫入表（如每秒數千筆訂單／流水）在漫長的 Execute 階段產生的並發 DML 變更量若超過 128MB，`row_log` 寫不下，整個 DDL 直接中斷回滾、白跑數十分鐘。
  - **解法**：執行前動態調大 `SET GLOBAL innodb_online_alter_log_max_size`（如 1GB~4GB），或避開寫入高峰，或改用 `gh-ost` 控速遷移；同時確認**磁碟剩餘空間 ≥ 表體積 + 臨時排序空間**（重建表需要額外一份完整表空間，剩餘空間不夠會直接把實例磁碟打滿）。
- **合併 ALTER 語句的陷阱**：
  - 把「可 `INSTANT` 的加欄位」和「需 `INPLACE` 的加二級索引」寫在**同一條 `ALTER TABLE`** 裡，整條語句會退化成 `INPLACE`（甚至重建表）。應**拆分執行**：先單獨 `ADD COLUMN ... ALGORITHM=INSTANT`（秒級），再單獨處理加索引或走 `gh-ost`。
- **`gh-ost` 怎麼做無觸發器搬遷與原子切表（Cut-over）**：
  - **不掛觸發器**：以偽裝從庫身份拉取主庫（或從庫）的 **ROW 格式 Binlog**（需 `binlog_format=ROW` 且 `binlog_row_image=FULL`），同時按主鍵 chunk 拷貝存量資料到影子表 `_t_gho`，並可透過 `--max-lag-millis`、`--max-load` 動態限速／隨時暫停。
  - **兩階段安全切表**：透過兩條連線配合哨兵表 `_t_del`——連線 1 鎖原表與哨兵表阻止寫入，連線 2 排隊執行原子 `RENAME TABLE t TO _t_del, _t_gho TO t`；若超過 `--cut-over-lock-timeout-seconds`（如 3 秒）仍拿不到鎖就主動放棄重試，避免把業務寫入長時間堵死。

### 常見追問／陷阱

- **「加二級索引不算重建表，是不是幾乎不佔磁碟？」**
  - 錯！建二級索引需要把大量索引鍵排序，會消耗 `innodb_tmpdir`（預設在 datadir 或 `/tmp`）的臨時排序檔 + 最終索引頁空間；大表建索引前一定要檢查 `tmpdir` 所在分區的剩餘容量。
- **「用了 `gh-ost` 就完全不怕主從延遲和鎖表了？」**
  - 錯！`gh-ost` 雖然能按延遲自動降速，但：(1) 它仍需要**額外 1 倍表空間**放影子表；(2) 若原表有外鍵或無主鍵／非空唯一鍵，`gh-ost` 無法直接套用；(3) 最後 `RENAME TABLE` 切表依然要拿一次短暫排他 MDL，前面若有長事務未提交一樣會堵住切表（只是 `gh-ost` 會超時退讓重試）。
