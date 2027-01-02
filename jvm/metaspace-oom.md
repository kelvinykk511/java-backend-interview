# Metaspace 與 OOM

## 面試問題

`OutOfMemoryError: Metaspace` 跟堆 OOM 差在哪？Metaspace 放什麼、常見成因、怎麼防？

## 答法

**Metaspace 放什麼（Java 8+）**

- 類別**元資料**：klass、方法元資料、常數池、註解等（以前在 PermGen）。
- 在**本地記憶體**（native），**不在堆**；預設可長到本機上限，可用 `-XX:MaxMetaspaceSize` 設硬頂。

**vs 堆**

| | Heap | Metaspace |
|---|---|---|
| 放什麼 | 實例對象 | 類別元資料 |
| OOM 典型 | 洩漏、無界快取、一次載太大 | 類別／ClassLoader 卸不掉、動態類爆量 |
| 調參直覺 | `-Xmx` | `-XX:MaxMetaspaceSize` |

**常見成因**

- 動態產生大量 class：熱部署、CGLIB／JDK Proxy 大量生成、Groovy／字節碼框架、每次請求 `new ClassLoader`。
- **ClassLoader 洩漏**：Loader 被靜態集合／ThreadLocal／緩存引用 → 對應類元資料**卸載不了** → Metaspace 單調爬升。
- 容器／插件反覆加載卸載失敗。

**排查與防**

- 看 loaded classes／classloader 數量是否持續上升（`jcmd GC.class_histogram`、`jmap -clstats`、或監控 NMT／Metaspace used）。
- 對比重啟前後；查熱部署頻率、是否每次請求新建 Loader。
- 根治：修洩漏、限制動態類產生；`MaxMetaspaceSize` 只是**保險絲**，調大只延後爆炸。

**面試一句話**：堆 OOM 看對象；Metaspace OOM 看**類別與 ClassLoader 是否卸不掉**。

## 常見追問 / 陷阱

「把 `MaxMetaspaceSize` 調大就好了？」

→ 只能延後。根因多半是 **ClassLoader／動態類洩漏**。調大前先確認 loaded classes 是否單調上升。另：`OutOfMemoryError: Direct buffer memory` 是堆外 NIO，**別跟 Metaspace 混談**。

## 小練習

線上 Metaspace used 緩升、loaded classes 也緩升，重啟後歸零再爬。你會先查熱部署／動態代理，還是先把 MaxMetaspaceSize 加倍？為什麼？

---

## 深入：CompressedClassSpace、類卸載三條件與線上排查（2027-01-02 warm-up）

### 面試題
線上交易系統 Heap 還有 60% 空閒卻突報 `OutOfMemoryError: Metaspace`（或 `Compressed class space`），調大 `MaxMetaspaceSize` 也只是延後爆炸。(1) Metaspace 在堆外為何仍跟 Full GC 有關？(2) 類卸載的 3 個條件是什麼？(3) 線上如何一步步定位元兇？

### 標準答案
- **結構與 GC 關係**：
  - Java 8+ Metaspace 在 Native Memory，分為 **Class Space**（放 `Klass`，受 `-XX:CompressedClassSpaceSize` 預設 1GB 限制）與 **Non-Class Space**（方法元資料、常數池、字節碼等）。
  - `-XX:MetaspaceSize` **不是初始分配大小**，而是**首次觸發 Metaspace GC 的高水位閾值**（預設僅約 21MB）；觸及閾值就會觸發 Full GC / 併發類卸載。
- **類卸載 3 個必要條件（缺一不可）**：
  1. 該類的**所有實例**已被 GC 回收；
  2. 加載該類的 **`ClassLoader` 實例**本身已被回收（AppClassLoader 不會死，只有自定義 ClassLoader 才可卸載）；
  3. 對應的 `java.lang.Class` 對象沒有任何引用（沒被靜態 Map、快取或 `ThreadLocal` 捏住）。
- **高頻元兇**：
  - 每次請求動態建類未快取：CGLIB `Enhancer`、`BeanCopier.create()`、`GroovyClassLoader.parseClass()`、ByteBuddy。
  - JDK 8～17 反射膨脹（同方法調用 >15 次生成 `GeneratedMethodAccessor`；JDK 18+ JEP 416 已改用 MethodHandle）。
  - 插件／熱部署舊 `ClassLoader` 被靜態集合、JDBC Driver 或 `ThreadLocal` 引用而卸不掉。
- **排查步驟**：
  1. `jcmd <pid> VM.classloader_stats`（或 `jmap -clstats`）查哪個 ClassLoader 實例／類數量單調暴漲；
  2. `jcmd <pid> VM.metaspace` 區分是 Class Space 還是 Non-Class Space 爆掉；
  3. 加 `-Xlog:class+load,class+unload` / NMT，或抓 Heap Dump 在 MAT 追 `ClassLoader` 的 GC Roots 引用鏈。

### 常見追問／陷阱
- **不設 `-XX:MaxMetaspaceSize` 在 K8s 容器會怎樣？**
  - Metaspace 無上限增長吃光容器 cgroup 記憶體，JVM 甚至來不及拋 `OOM: Metaspace` 就直接被 K8s **OOMKilled (Exit Code 137)**。生產務必設合理 `MetaspaceSize`（避開啟動期頻繁 Full GC）與 `MaxMetaspaceSize` 保險絲。
- **只看 Metaspace 總量忽略 `CompressedClassSpace`**：
  - 即使 `MaxMetaspaceSize` 很大，動態類過多撐爆預設 1GB 的 `CompressedClassSpace` 仍會拋 `OutOfMemoryError: Compressed class space`。
