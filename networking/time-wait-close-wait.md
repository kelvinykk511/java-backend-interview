# TCP 四次揮手：TIME_WAIT 與 CLOSE_WAIT

## 面試問題

線上機器 `netstat` 看到大量 `TIME_WAIT` 或大量 `CLOSE_WAIT`，各代表什麼？哪個更危險？怎麼處理？

## 答法

**四次揮手一句話**：主動關閉方發 FIN → 對方 ACK → 對方處理完也發 FIN → 主動方 ACK 後進 **TIME_WAIT** 等 2MSL 才真正消失。

**TIME_WAIT（主動關閉方）**

- 為什麼要等：① 最後一個 ACK 丟了，對方重發 FIN 時還能回；② 讓舊連接的遲到包在網路裡死光，不污染同四元組的新連接。
- 大量出現的典型原因：**短連接**、客戶端頻繁主動關（例如每次 HTTP 調用都 new 連接、沒用連接池），或服務端主動關（HTTP/1.0、`Connection: close`）。
- 風險：耗盡本地臨時端口（客戶端連同一個目標 IP:port 時），報 `Cannot assign requested address`。
- 處理：**首選連接池 / keep-alive 長連接**；其次 `net.ipv4.tcp_tw_reuse=1`（客戶端側，配合 timestamps）、擴大 `ip_local_port_range`。別用已移除的 `tcp_tw_recycle`（NAT 後丟包）。

**CLOSE_WAIT（被動關閉方）**

- 含義：對方已經 FIN 了，**我方應用還沒調 `close()`**。
- 大量出現 = **代碼 bug**：連接/流沒關（漏 `finally`/try-with-resources）、HttpClient 響應 body 沒讀完沒釋放、線程卡住沒走到 close。
- 風險：不會自己消失，fd 洩漏 → `Too many open files`，連接池被佔滿。
- 處理：查代碼釋放邏輯，jstack 看卡在哪；調內核參數**治不了**。

**一句口訣**：TIME_WAIT 多是「設計/用法」問題（短連接），通常正常；CLOSE_WAIT 多是「代碼沒關」問題，一定要修。

## 常見追問 / 陷阱

「為什麼 TIME_WAIT 是 2MSL 不是 1MSL？」→ 一來一回：自己的 ACK 可能要 1MSL 才到/丟失，對方重發的 FIN 再 1MSL 回來。陷阱：說「TIME_WAIT 在服務端很多就調 `tcp_tw_reuse`」——它主要對**發起連接**的一方生效，服務端應該先想為什麼是自己在主動關。

## See also

- [TCP TIME_WAIT 調優](time-wait-tuning.md)（端口耗盡 QPS 估算、`tcp_tw_reuse`、Nginx upstream keepalive）
- [HTTP Keep-Alive 與連線池](http-keepalive-connection-pool.md)

## 小練習

行情網關調用內部報價服務，每次請求 new 一個 HttpClient 用完 close，高峰報 `Cannot assign requested address`；另一台機器 CLOSE_WAIT 持續上漲到幾萬。兩台各是什麼問題、各先改哪裡？


## 深入：端口耗盡、調參陷阱、開咗池仲有 TIME_WAIT（2026-12-01 warm-up）

**面試題**：機器上大量 `TIME_WAIT` 或大量 `CLOSE_WAIT`，各代表咩？邊個更危險？調 `tcp_tw_reuse`、擴大臨時端口、`SO_REUSEADDR` 夠唔夠？

### 先分邊個狀態、邊一方

- 用 `ss -ant state time-wait` / `state close-wait` 睇數量同對端。**TIME_WAIT 喺主動關閉方**，**CLOSE_WAIT 喺仲未 close 嘅被動方**。兩邊處理方法完全唔同。
- 大量 TIME_WAIT 本身唔一定係故障：短連接正常就會堆積，Linux 通常留約 **60s**。真正出事係客戶端對**同一個目標 IP:port** 把臨時端口用光，報 `Cannot assign requested address`。估算同參數表見 [TIME_WAIT 調優](time-wait-tuning.md)。
- 大量 CLOSE_WAIT **一定要修代碼**：對方已 FIN，自己冇 `close()`（漏 try-with-resources、HTTP 響應 body 冇讀完／冇釋放、線程卡死走唔到 close）。fd 同連接池被佔滿，最後 `Too many open files`。**調 sysctl 治唔到。**

### 根治同常見「急救」

- TIME_WAIT 端口耗盡：**首選連接池 + keep-alive**，client 做單例，body 讀完並關閉，先可以復用。擴大 `ip_local_port_range`、`tcp_tw_reuse=1` 只係治標（reuse 主要幫**出站 connect**，要有 TCP timestamps）。
- 服務端自己堆 TIME_WAIT：先問點解係**自己主動關**（`Connection: close`、HTTP/1.0、Nginx upstream 冇 keepalive、idle 超時比對方短），而唔係先喺服務端開 `tcp_tw_reuse`。
- **唔要**用已移除嘅 `tcp_tw_recycle`（NAT 後時間戳唔單調會丟包）。
- **`SO_REUSEADDR`** 主要令服務重啟時可以 bind 返仍喺 TIME_WAIT 嘅**監聽端口**，解決唔到客戶端出站端口耗盡。
- **`SO_LINGER=0`** 用 RST 跳過 TIME_WAIT：可能丟未送完嘅數據，唔應當常規手段。

### 開咗連接池點解仲有大量 TIME_WAIT

- 響應 body 冇讀完／冇 close → 連接還唔到池，只好不停開新連接，主動關完一樣進 TIME_WAIT。
- 兩邊 idle 超時唔對齊：例如下游或 LB idle 30s，客戶端池 idle 60s，**對手下先關**。客戶端若冇及時處理 FIN，仲可能轉成 CLOSE_WAIT 或復用到一條已半關嘅連接。要把池嘅 idle 收得**短過**對方。

### 追問

- 「TIME_WAIT 多就調 reuse／recycle？」→ 先分主動／被動、客戶端／服務端；reuse 幫唔到 CLOSE_WAIT，亦唔係服務端堆 TIME_WAIT 嘅第一刀。
- 「CLOSE_WAIT 同 TIME_WAIT 一齊升，調同一組內核參數？」→ 唔得。CLOSE_WAIT 只查應用釋放邏輯同 `jstack`。
