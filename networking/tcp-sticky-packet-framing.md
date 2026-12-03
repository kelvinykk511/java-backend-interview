# TCP 粘包 / 拆包 + Netty 解碼器

> 面試問法：「TCP 會唔會粘包？點解？Netty 點處理？」

## 一句講晒
TCP 係**字節流**，冇「一條消息」嘅邊界；所以應用層自己要定協議切消息。「粘包 / 拆包」其實係**冇做消息分幀**嘅應用層問題，唔係 TCP bug。

## 點解會出現
- 發送端：Nagle 算法 / 寫緩衝將幾次細 write 合成一個 segment → 接收端一次讀到兩條（粘）
- 一條大消息超過 MSS / 接收緩衝 → 分幾次讀到（拆）
- 接收端 `read()` 一次讀幾多，同對方 `write()` 幾次**冇對應關係**
- UDP 冇呢個問題：一個 datagram 就係一條消息（但會丟、會亂序）

## 三種分幀方法
| 方法 | 例子 | Netty 解碼器 |
|---|---|---|
| 定長 | 每條 64 bytes | `FixedLengthFrameDecoder` |
| 分隔符 | `\r\n`（Redis RESP、HTTP header、FIX 用 SOH 分字段 + 長度） | `LineBasedFrameDecoder` / `DelimiterBasedFrameDecoder` |
| **長度字段 + 內容**（最常用） | 4 bytes 長度 + body；gRPC/HTTP2 frame | `LengthFieldBasedFrameDecoder` + 發送端 `LengthFieldPrepender` |

## Netty 點做
- `ByteToMessageDecoder` 內部有**累積緩衝**（cumulation）：字節唔夠一條就等，夠就切出一條交俾下一個 handler，剩低嘅留低等下次。
- `LengthFieldBasedFrameDecoder(maxFrameLength, lengthFieldOffset, lengthFieldLength, lengthAdjustment, initialBytesToStrip)`：記住 `lengthAdjustment` 係「長度字段之後到 body 嘅修正值」，最易填錯。

## 常見追問 / 陷阱
- **一定要設 `maxFrameLength`**：否則對方報個超大長度，decoder 會一直累積 → 內存（直接內存）爆。
- 解碼器**唔可以 `@Sharable`**（有每條連接自己嘅累積狀態），每個 channel 要 new 一個。
- 分隔符法：body 入面出現分隔符就要轉義；二進制數據用長度字段更穩。
- `TCP_NODELAY`（關 Nagle）只係減延遲，**唔會解決**粘包，仲係要分幀。
- WebSocket / HTTP 已經幫你分好幀；自定 TCP 協議（交易所行情 / 撮合網關）先要自己做。

## 相關
- [Netty 線程模型](netty-thread-model.md)、[NIO / Netty EventLoop](nio-netty-event-loop.md)、[TCP 三次握手](tcp-three-way-handshake.md)


## 深入：長度字段填錯、流失步、maxFrameLength（2026-12-03 warm-up）

**面試題**：自定 TCP 行情／下單協議，偶發解出一條「超長垃圾消息」之後，後面全部錯碼；有人開 `TCP_NODELAY` 以為可以解決粘包；壓測或異常長度令 Direct 內存暴漲。你點拆？

### 粘包／半包都只係「未分幀」

- TCP 係字節流：一次 `read()` 可能係半條、一條、或幾條拼接。呢個係常態，唔係 TCP bug，亦唔係「寫咗幾次、對方就應該讀幾次」。
- **`TCP_NODELAY`**（關 Nagle）只減小延遲，**唔會**喺流裏面加消息邊界。開唔開都要應用層分幀。
- HTTP、WebSocket 已經有分幀；TLS record 亦 **唔等於** 你一條業務消息。自定二進制協議（撮合網關、行情推送）先要自己定邊界：常見係 magic + 長度 + body（可再加校驗）。

### 長度字段填錯一次，整條連接就會失步

- Netty `LengthFieldBasedFrameDecoder(maxFrameLength, lengthFieldOffset, lengthFieldLength, lengthAdjustment, initialBytesToStrip)` 最易填錯係 **lengthAdjustment** 同「長度包唔包頭」：
  - 長度值如果 **只包 body**，adjustment 通常 0（decoder 會加上 length 字段本身同前面嘅頭）。
  - 長度值如果 **包埋成幀總長**，就要用負嘅 adjustment 扣返已經數過嘅頭。
  - `initialBytesToStrip` 決定交俾業務前剝唔剝長度頭；endian（大端／小端）兩邊都要一致。
- 填錯之後，第一條可能「剛巧」解到，之後所有長度都錯——表現就係解出巨型垃圾、後面所有單都錯碼。長度前綴流 **很難靠再讀幾個字節自行對齊**；正確做法係 **關掉這條連接**、修協議、再重連。開頭加 magic／checksum，可以及早發現失步，而唔係把垃圾當業務數據處理。

### 上限同超時同狀態

- **`maxFrameLength` 必填且要合理**（按最大訂單／行情幀來設）。對方或 bug 報一個 2GB 長度，decoder 會一直累積 cumulation，**DirectByteBuf／堆外先爆**，唔一定先見到 Java heap OOM。
- 半包遲遲唔齊：要有 **read／idle timeout**，唔好讓累積緩衝永遠佔住。
- 解碼器有每條連接自己嘅累積緩衝，**唔可以 `@Sharable`**；每個 channel 要 new 一個。共用會串數據，或者直接被 Netty 拒絕。

**面試一句話**：粘包／半包要用長度（或分隔符／定長）自己切；長度字段同 max 長度填錯，輕則整條連接錯碼，重則堆外被撐爆。`TCP_NODELAY` 解決唔到。

### 追問／陷阱

- 「我一次 `write`／一次 flush 兩條消息，對方一次 `read` 就應該得到兩條？」→ 唔係；流冇呢個保證，要分幀。
- 「解錯長度之後跳過幾個字節再試？」→ 長度前綴協議通常做唔到可靠重同步，應該斷線。
- 「開咗 TLS 就唔使分幀？」→ TLS 保護傳輸；應用消息邊界仍然要自己定。
