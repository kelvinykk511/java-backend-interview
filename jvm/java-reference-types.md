# Java 四種引用：強 / 軟 / 弱 / 虛

## 面試題
強、軟、弱、虛引用分別幾時被回收？實際喺邊度用到？

## 答案要點
- **強引用**：一般 `new` 出嚟嘅引用。只要仲可達就唔會收，寧願 OOM。
- **軟引用 `SoftReference`**：內存唔夠（準備 OOM 之前）先清。HotSpot 實際按 `-XX:SoftRefLRUPolicyMSPerMB`（預設每 MB 空閒堆保留約 1 秒）決定。
  - 理論上適合做緩存，但**生產唔推薦**：回收時機唔可控，GC 壓力大時可能一次過清晒 → 緩存雪崩，仲會令 Full GC 更頻繁。用 Caffeine/Guava 嘅 `maximumSize` + 過期時間更穩陣。
- **弱引用 `WeakReference`**：冇強引用時，**下一次 GC 就收**（唔理內存夠唔夠）。
  - `WeakHashMap` 嘅 key、`ThreadLocalMap.Entry` 嘅 key 都係弱引用。
- **虛引用 `PhantomReference`**：`get()` 永遠返回 null，唯一用途係配 `ReferenceQueue`，喺對象被回收後收到通知做清理。
  - 取代已廢棄嘅 `finalize()`；Java 9+ 用 `java.lang.ref.Cleaner`。
  - `DirectByteBuffer` 靠 Cleaner 釋放堆外內存 → 堆外內存要等 GC 先釋放，所以要設 `-XX:MaxDirectMemorySize`。
- **`ReferenceQueue`**：引用指向嘅對象被回收後，引用對象本身會入隊，方便清走 map 入面已失效嘅 entry（`WeakHashMap.expungeStaleEntries` 就係咁做）。

## 常見追問 / 陷阱
- **ThreadLocal key 係弱引用，點解仲會洩漏？**
  - ThreadLocal 對象被回收後 entry 嘅 key 變 null，但 **value 仍然被強引用**：`Thread → ThreadLocalMap → Entry → value`。
  - 線程池線程長命 → value 一直喺度：內存洩漏 + 下一個請求讀到上一個用戶嘅數據。
  - 解法：`try { ... } finally { threadLocal.remove(); }`。詳見 [ThreadLocal / TTL](../concurrency/threadlocal-ttl.md)。
- **WeakHashMap 唔清嘅情況**：value 反過嚟強引用 key；或者用字串字面量做 key（常量池一直強引用住）。
- 軟引用緩存大到某個程度，可能導致 GC 後老年代仍然好滿 → 連續 Full GC。


---

## 深入（2026-12-15）：WeakHashMap 做本地緩存、軟引用緩存、Cleaner 強引用

### 面試問題

幣種元數據本地緩存用 `WeakHashMap<Long, CoinMeta>`，key 係 `coinId`。低峰命中率正常，流量一大、Young GC 變頻之後命中率跌到接近 0，DB 被打穿。另一個同事改用 `SoftReference<CoinMeta>` 包住 value，話「內存夠就唔會被收」。仲有人自訂一個帶 `Cleaner` 嘅資源類，但寫成匿名內部類，入面用咗外層對象嘅欄位，結果清理永遠唔執行。點解？

### 答法

- **WeakHashMap 嘅 key 係弱引用**：只要 key 冇其他強引用，**下一次 GC** 就會清走 entry，唔理內存夠唔夠。
- **`Long` 做 key 嘅陷阱**：
  - `coinId` 喺 -128～127 之間會命中 `Long` 緩存，嗰個 `Long` 對象被 JVM 一直強引用 → 唔會被清。
  - 大過 127 嘅 `coinId` 每次裝箱都係新對象；如果冇其他地方強引用住呢個 key，Young GC 一嚟 entry 就冇咗。
  - 低峰 GC 少，entry 留得耐，所以睇落正常；高峰 GC 頻密，緩存等於冇。
- **value 強引用 key**：如果 `CoinMeta` 入面存返嗰個 `coinId` 對象，value 經 WeakHashMap 被強引用，又反過嚟強引用 key → entry 永遠唔清，變成洩漏。
- **軟引用唔係「內存夠就一定留」**：HotSpot 按剩餘空間同距上次使用時間判斷（`-XX:SoftRefLRUPolicyMSPerMB`），壓力一大可能一次清晒 → 雪崩。本地緩存用 Caffeine（`maximumSize` + `expireAfterWrite`）可控。
- **Cleaner 要喺對象不可達之後先跑**：
  - 匿名／非靜態內部類、lambda 會隱含持有外層實例；如果 Cleaner 或清理動作由外層持有，外層就一直可達，清理唔會執行。
  - 清理動作要用**靜態巢狀類**或者只捕捉需要釋放嘅資源（例如原生地址），唔好引用被清理嘅對象本身。
  - 清理線程係背景線程，唔保證幾時執行，亦唔保證 JVM 退出前執行 → 關鍵資源要顯式 `close()`。

### 常見追問／陷阱

- **WeakHashMap 可以當緩存？** 唔適合：GC 時機唔可控，而且唔係線程安全。要容量上限同過期策略。
- **虛引用 `get()` 永遠係 null**，唔可以用嚟攞返對象；佢只係「對象已死」嘅通知。
- **DirectByteBuffer** 靠 Cleaner 釋放堆外內存：堆仲有好多空間時可能一直唔觸發 GC，堆外先爆。要限制 `-XX:MaxDirectMemorySize`，並盡量池化重用。
