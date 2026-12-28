# TCP vs HTTP/2（面試對比）

## 面試問題

HTTP/2 解決了 HTTP/1.1 的什麼痛點？跟「多開幾個 TCP 連線」比，差在哪？

## 答法

- **TCP**：可靠位元流（序號、ACK、重傳、擁塞控制）。應用層自己切消息邊界。
- **HTTP/1.1**：一條連線上請求大多 **隊頭阻塞（HOL）**——前一個沒回完，後面卡住。常見緩解：多連線（瀏覽器 6 條）、Keep-Alive、管線化（實務少用）。
- **HTTP/2**：
  - **多路複用（multiplexing）**：同一條 TCP 上多個 stream 並行，幀交錯傳送。
  - 二進制幀、標頭壓縮（HPACK）、伺服器推送（實務漸少）。
  - 仍跑在 **一條 TCP** 上 → TCP 層丟包仍會拖住整條連線（這是後面 HTTP/3/QUIC 要解的）。
- 後端面試加分：gRPC 預設 HTTP/2；連線池設計要懂「連線數 ≠ 並行度」（H2 一條連線可很多 stream）。

## 常見追問 / 陷阱

「HTTP/2 還有隊頭阻塞嗎？」

→ **應用層 HOL 大幅緩解**，但 **TCP HOL 仍在**：一個丟包，整條連線上所有 stream 都等重傳。別把「多路複用」說成「完全沒阻塞」。


---

## 深入（2026-12-28）：HTTP/2（gRPC）在 K8s 的 L4 負載均衡黏滯、流控與 GOAWAY

### 面試問題

微服務間從 HTTP/1.1 切到 HTTP/2（或 gRPC）後，在 K8s 環境遇到兩個問題：(1) 下游從 2 個 Pod 擴到 10 個 Pod，流量幾乎全壓在舊的 2 個 Pod；(2) 高併發或混跑大回應時，偶發大批小請求延遲飆升或收到 `GOAWAY`。原因是什麼？怎麼解？

### 答法

**1. 擴容後負載極度不均（L4 連線黏滯）**

- K8s 預設 `Service (ClusterIP)` 是 **L4（TCP 連線級）** 負載均衡（iptables / IPVS）。
- HTTP/2 / gRPC 把大量請求複用在**極少數 TCP 長連線**上；舊連線沒斷，L4 就不會把新請求導向新擴出來的 Pod。
- **解法**：
  - **L7 請求級負載均衡**：引入 Envoy / Istio / Linkerd / Nginx gRPC proxy，在 L7 按請求／stream 輪詢分發。
  - **Client-side LB**：用 K8s **Headless Service**（`clusterIP: None`）暴露各 Pod IP，客戶端（如 gRPC `round_robin`）自行維護到各 Pod 的連線池並輪詢。
  - **連線定期輪換**：服務端設定 `maxConnectionAge`，到期送 `GOAWAY` 促使客戶端定期重連以重新平衡。

**2. 高併發卡頓、流控與優雅下線**

- **`MAX_CONCURRENT_STREAMS` 上限**：單條 HTTP/2 連線預設並發流上限常為 100（部分實現 128/256），超過會在客戶端排隊；高併發需要多條連線或調大上限。
- **雙層流控（Connection Window + Stream Window）**：除了每個 stream 有獨立流控窗口，整條連線還共享一個 **Connection Flow-Control Window**。如果同連線上一個大回應（例如 20MB 對帳查詢）把連線窗口吃滿且消費慢，會卡住其他小請求發送。解法：大查詢與核心低延遲小請求**隔離連線／隔離服務**，並合理調整初始窗口大小。
- **TCP 層隊頭阻塞（TCP HOL）**：同一條 TCP 只要丟一個封包，核心必須等重傳完成才往上交付，該連線所有 stream 同時停擺（HTTP/3 用 QUIC 跑 UDP 實現真正獨立流）。
- **優雅下線 `GOAWAY`**：滾動發布不能直接硬斷 TCP，應先發 `GOAWAY`（帶 `last_stream_id`）告知不再接新流，等進行中的請求完成再關連線，客戶端收到後立刻將新請求切往新連線。

### 常見追問 / 陷阱

- **「HPACK 標頭壓縮在並發亂序時怎麼辦？」** → HPACK 維護**連線級動態表**，必須嚴格按 TCP 順序解碼；這也代表即使換成 UDP，HPACK 也無法直接用，因此 HTTP/3 改用支援亂序的 **QPACK**。
