# SPI 與打破雙親委派

## 面試問題

為什麼 JDBC、`ServiceLoader` 這類 SPI 要「打破」雙親委派？`ThreadContextClassLoader` 在解什麼問題？

## 答法

- **雙親委派**：子 loader 先請父加載；核心類由 Bootstrap／Platform 載，避免 classpath 偽造 `java.lang.*`。
- **SPI 矛盾**：JDK 裡的 SPI 介面（如 `Driver`、`ServiceLoader`）由**啟動／平台類加載器**載入，但實作類（MySQL driver、業務插件）在**應用 classpath**。父 loader **看不到**子 classpath，若嚴格委派，介面載得到、實作載不到。
- **打破方式（面試講清楚一種即可）**：
  1. **SPI／ServiceLoader**：介面那邊用**執行緒上下文類加載器（TCCL）**去載實作（常見是 AppClassLoader）。
  2. **容器／熱部署**（Tomcat 等）：Webapp ClassLoader **先找自己**再委派，隔離各應用依賴。
- **類唯一性**仍是「全限定名 + ClassLoader」；兩邊各載一份同名類 → 易 `ClassCastException`。

## 常見追問 / 陷阱

「自己 `new` 一個 ClassLoader 載 plugin，為什麼 `MyService` cast 失敗？」

→ 介面若也被 plugin loader 再載一份，和主應用的 `MyService` 不是同一個類。介面應由**共同的父 loader**載，只讓實作走子 loader。

---

## 深入（2026-12-23）：TCCL 線程池陷阱、NoClassDefFoundError 與類卸載 Metaspace 洩漏

### 面試可以點追

點解線上會出現「`com.xxx.Order cannot be cast to com.xxx.Order`」？jar 入面明明有 class，點解會拋 `NoClassDefFoundError`？插件化／熱部署用自訂 `ClassLoader`，點解清走對象引用依然會 Metaspace OOM？

### 答法

**1. 類唯一性與同名 `ClassCastException`**

- JVM 判定兩個類是否相等 = **全限定類名 + 載入它的 ClassLoader 實例**。
- 主應用與插件各載一份介面／DTO → 轉型時會拋出看似矛盾的同名 `ClassCastException`。
- 解法：把共用 API／介面放在共同父 ClassLoader（如 AppClassLoader）載入，子 ClassLoader 只載實作並設好隔離白名單（Tomcat `WebappClassLoader` 同理）。

**2. `ClassNotFoundException` vs `NoClassDefFoundError`（高頻排障題）**

| | `ClassNotFoundException` | `NoClassDefFoundError` |
|---|---|---|
| 類型 | Checked Exception | Error |
| 常見觸發 | 動態載入（`Class.forName`、`ClassLoader.loadClass`）在 classpath 找不到類 | 編譯期存在，運行期載入／連結／初始化階段失敗 |
| 線上頭號元兇 | 少依賴、拼錯類名、TCCL 指向錯 loader | 該類的 **`static` 初始化塊曾拋出異常**（如 `ExceptionInInitializerError`），JVM 標記其初始化失敗，之後每次再用都直接拋 `NoClassDefFoundError`（jar 明明在！） |

排障口訣：見到 `NoClassDefFoundError`，第一時間往前翻日誌找**第一次**觸發的 `ExceptionInInitializerError` 或 `Caused by`。

**3. TCCL（ThreadContextClassLoader）在線程池的隱患**

- 線程池（Tomcat worker、業務池、`ForkJoinPool.commonPool()`）的線程會長期復用。
- 若插件或框架臨時改了 `Thread.currentThread().setContextClassLoader(pluginCL)` 卻沒在 `finally` 還原，後續任務透過 SPI（JDBC、日誌、JSON 工廠）會載錯類，更會讓整棵 `pluginCL` 一直被線程引用而無法 GC。

**4. 熱部署／插件類卸載的 3 個必要條件（缺一不可）**

一個已載入的類要從 Metaspace 卸載，必須同時滿足：
1. 該類的**所有實例**已被 GC 回收；
2. 載入該類的 **`ClassLoader` 實例**已被 GC 回收；
3. 該類對應的 **`java.lang.Class` 對象**沒有在任何地方被引用（包含反射快取、靜態 Map、未 `remove()` 的 `ThreadLocal`、JDBC `DriverManager` 全局註冊表、或仍存活線程持有的 TCCL）。

只要有一個還被強引用，整批熱更新的類永遠卸載不了，反覆熱更新就會 `OutOfMemoryError: Metaspace`。

### 追問／陷阱

- 「`DriverManager` 為什麼容易在 Tomcat 熱部署時造成 ClassLoader 洩漏？」→ Webapp 載入的 JDBC Driver 會註冊到由 Bootstrap 載入的 `DriverManager` 靜態列表裡；Webapp 停止時若沒反註冊（`deregisterDriver`），父級靜態列表就一直釘住子 `WebappClassLoader`。
