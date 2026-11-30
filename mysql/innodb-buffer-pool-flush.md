# InnoDB Buffer Pool 與刷髒頁

## 面試題
一條 UPDATE 改完點解唔即刻寫數據文件？Buffer Pool 點運作？乜嘢時候刷髒頁？點解 MySQL 會偶發「抖一下」（TPS 突然跌）？

## 答案要點
- **Buffer Pool**：InnoDB 喺內存緩存 16KB page。讀寫都先打 Buffer Pool；改咗嘅 page 叫**髒頁**。持久性靠 **redo log（WAL）**：先寫 redo 就算提交成功，髒頁之後異步刷盤。
- **改良 LRU**：分 young / old 兩段（old 預設約 3/8，`innodb_old_blocks_pct=37`）。新讀入 page 插 old 頭；喺 old 停留超過 `innodb_old_blocks_time`（1000ms）再被訪問先升 young → 防全表掃描/mysqldump 洗走熱數據。
- **四個刷髒時機**：
  1. **redo log 寫滿**：checkpoint 推唔前，要同步刷髒，**寫入全停** → 最傷，抖動主因。
  2. **free page 唔夠**：淘汰髒頁要先刷，查詢線程自己等刷盤 → 查詢變慢。
  3. **後台 page cleaner** 定期/自適應刷（adaptive flushing）。
  4. **正常關機**。
- **調優**：`innodb_io_capacity` 設到接近磁碟真實 IOPS（預設 200 對 SSD 太低 → 平時刷太慢，一滿就爆）；`innodb_max_dirty_pages_pct`；redo 開大（8.0.30+ `innodb_redo_log_capacity`）；SSD 用 `innodb_flush_neighbors=0`（8.0 預設 0）。
- **大小**：專用機約 50–75% 內存；`innodb_buffer_pool_instances` 減鎖競爭；命中率 ≈ 1 − `Innodb_buffer_pool_reads` / `Innodb_buffer_pool_read_requests`。
- **Change Buffer**：**非唯一**二級索引嘅修改，如果 page 唔喺內存，先記喺 change buffer，之後讀到/後台再 merge → 省隨機讀。**唯一索引用唔到**（要讀 page 檢查唯一性）。

## 追問 / 陷阱
- 「唯一索引 vs 普通索引寫入邊個快？」→ 寫多讀少（日誌、流水）普通索引有 change buffer 更快；但寫完即刻讀嘅場景 merge 頻繁，change buffer 反而白做。業務要唯一就用唯一索引，唔好為性能犧牲正確性。
- 「命中率 99% 就冇問題？」→ 唔一定；全表掃描/大查詢會洗 LRU，要睇 `Innodb_buffer_pool_wait_free`、髒頁比例同 checkpoint age。

## 深入：checkpoint 抖動、命中率陷阱、重啟變慢（2026-11-30 warm-up）

**面試題**：高峰期 MySQL 突然「抖一下」、TPS 急跌。Buffer Pool 命中率仍然 99%，有人要把 `innodb_max_dirty_pages_pct` 調到好低，或者再加大 Buffer Pool。點解 UPDATE 唔即刻寫 `.ibd`？你會點排查？

### 提交唔等於髒頁已落盤

- UPDATE 改嘅係 Buffer Pool 入面嘅 page（改完就叫**髒頁**）。事務提交嘅持久性靠 **redo log（WAL）**：redo 先落盤就可以回 COMMIT，髒頁之後先由 page cleaner 異步刷去數據檔。
- 所以「命中率高」同「寫入會唔會突然停」係兩條線：前者只說明讀大多唔使入盤，後者睇 redo／checkpoint 同刷髒進度。

### 點解會抖

常見有兩條路，往往一齊出現：

1. **Redo 接近寫滿、checkpoint 推唔前**：要等髒頁刷到足夠前面，LSN 先可以覆蓋。嚴重時變成**同步刷髒**，用戶寫入停頓——呢個係高峰「突然跌一截」嘅經典原因。
2. **Free page 唔夠**：淘汰要先刷髒頁，查詢／更新線程自己等刷盤。`Innodb_buffer_pool_wait_free` 持續上升就係呢個訊號。

後台 page cleaner 會按髒頁比例同 redo 年齡做**自適應刷盤**。`innodb_io_capacity` **預設 200**，對 SSD 往往太低：平時刷得太慢，髒頁同 checkpoint age 堆到水位就一次爆。`innodb_io_capacity_max` 控制急刷上限，要按磁碟真實 IOPS 估，唔好留預設又期望高峰平穩。

### 兩個常見「急救」其實會更差

- 把 `innodb_max_dirty_pages_pct` 調到好低（例如 5）：系統會不停刷盤，讀寫都被 I/O 拖死，唔係治療。正確係讓 page cleaner **提早、平滑**地刷：`innodb_max_dirty_pages_pct` 保持合理上限（預設 90），用 `innodb_max_dirty_pages_pct_lwm`（**預設 10%**）做低水位提早刷；設成 **0 會關閉**呢個提早刷。
- SSD 開 `innodb_flush_neighbors=1`：會把同一 extent 鄰近髒頁一齊刷，機械碟或者有用，SSD 上多數係多餘 I/O。MySQL 8.0 預設已係 **0**，唔好改返 1。
- 只加大 Buffer Pool：讀命中可能更好，但可容納嘅髒頁同 redo 壓力可以更大，**救唔到**已經發生嘅 checkpoint stall。

### 點查

- `SHOW GLOBAL STATUS`：`Innodb_buffer_pool_wait_free`、`Innodb_buffer_pool_pages_dirty`、`Innodb_buffer_pool_reads` / `read_requests`（命中率）。
- `SHOW ENGINE INNODB STATUS` 嘅 LOG／BUFFER POOL：checkpoint age、pending flush、dirty pages。
- 對一下 `innodb_io_capacity`／`innodb_io_capacity_max` 同盤嘅真實 IOPS；8.0.30+ 把 redo 容量用 `innodb_redo_log_capacity` 開夠，避免 log 先滿。

### 重啟之後變慢、關機參數

- `innodb_buffer_pool_dump_at_shutdown`／`load_at_startup` **預設開**，但 dump 嘅係熱頁清單（`innodb_buffer_pool_dump_pct` **預設 25%**），而且載入喺背景跑，**唔阻塞啟動**。所以發版後首幾分鐘變慢，好常見係池仲喺預熱，唔等於池太細就要加倍。
- `innodb_fast_shutdown`：**1**（預設）跳過 purge／change buffer merge，但仍會刷髒頁；**2** 連髒頁都唔刷，等同 crash，下次啟動要 **crash recovery**，K8s 為咗殺 Pod 快而開 2，恢復時間可能更長、更抖。**0** 先做完 purge 同 merge，關機最慢但最乾淨。

### 追問／陷阱

- 命中率 99% 就判斷「唔係內存／Buffer Pool 問題」，忽略 `wait_free` 同 checkpoint age。
- 把「COMMIT 已返回」當成 `.ibd` 已經寫完。
- 為咗「少啲髒頁」把 `max_dirty_pages_pct` 壓到接近 0，或者喺 SSD 開 `flush_neighbors`。
- 用 `innodb_fast_shutdown=2` 換短暫關機，把成本推去下次啟動。
