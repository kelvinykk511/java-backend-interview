# JIT 預熱與去優化：發佈後 P99 毛刺

> 延伸自 [JIT 與逃逸分析](jit-escape-analysis.md)，這篇講線上實戰角度。

## 面試問題

新版本發佈後頭幾分鐘 P99 很高，過一陣自己好了。為什麼？怎麼處理？

## 答法

- **分層編譯**：代碼先解釋執行 → 熱了交給 C1（快編、輕優化）→ 更熱交給 C2（慢編、激進優化）。剛啟動時大部分熱點代碼還在解釋執行，慢幾倍到幾十倍。
- **冷啟動不只 JIT**：類加載、連接池未建滿、本地緩存是空的、JIT 編譯線程本身在搶 CPU（容器 CPU limit 小時特別明顯）。
- **處理**：
  - readiness 通過前先**預熱**：打一批接近真實的請求（或回放流量）。
  - 負載均衡**慢啟動**：新實例權重逐步放大，不要一上來吃滿流量。
  - 連接池 `minIdle` 預建、熱數據提前載入本地緩存。
  - 啟動階段給夠 CPU；類加載多可考慮 AppCDS（JDK 新版本還有 AOT cache）。

## 常見追問／陷阱

- **去優化（deoptimization）**：C2 按運行時 profile 做假設，例如「這個接口只見過一個實現 → 直接內聯」「這個分支從沒走過 → 不編」。假設被打破（新實現被加載、冷分支突然被走）就退回解釋執行再重編，表現是**跑得好好的突然慢一下**。`-XX:+PrintCompilation` 裡看到 `made not entrant` 就是。
  - 所以預熱流量要**像真實流量**；只打健康檢查或單一接口，profile 偏了，真實流量一來反而觸發去優化。
- **Code Cache 滿**：日誌出現 `CodeCache is full. Compiler has been disabled.` → 之後新熱點不再編譯，性能斷崖。看 `ReservedCodeCacheSize`，大應用要調大並監控。
- 一句話：**發佈毛刺 = 代碼還沒「熱」+ 資源還沒「暖」**；解法是預熱 + 慢放量，而不是一味加機器。


---

## 深入（2026-12-10）：「熱一陣又變慢」、分層編譯、Code Cache 分段

### 面試問題

風控服務跑咗兩個禮拜一直好穩定。今日發佈一個新灰度開關，打開之後某個原本好熱嘅校驗方法 P99 突然升幾倍，幾分鐘後又自己好返。有同事見到日誌 `made not entrant` 就話「JIT 壞咗」，建議加 `-XX:-TieredCompilation` 同將 `-Xmx` 加大。仲有人見到 `CodeCache is full. Compiler has been disabled.` 就將 `ReservedCodeCacheSize` 加大。點解穩定咗兩個禮拜仲會突然慢？`made not entrant` 代表乜？呢兩個建議邊度唔啱？

### 答法

- **跑得耐 ≠ 永遠唔會再編譯**：C2 係按**運行時 profile** 做投機優化：
  - 某個調用點一直只見過一個實現 → 當單態，直接內聯。
  - 某個分支（例如新功能、異常路徑）一直冇走過 → 當「唔常見」，放一個 uncommon trap。
  - 灰度開關打開、新實現類被載入、冷分支第一次被行到 → 假設被打破 → **去優化**：退返解釋執行，之後重新 profile、重新編譯。表現就係「熱咗好耐，突然慢一陣，再好返」。
- **`made not entrant`**：舊嘅編譯版本唔再俾新調用進入（之後冇人用就會 `made zombie` 被回收）。係去優化嘅**結果**，唔係 JIT 壞咗。
- **點確認**：
  - `-XX:+PrintCompilation`：睇編譯層級同 `made not entrant`。
  - `-XX:+TraceDeoptimization` / JFR 嘅 deoptimization 事件：睇去優化原因（例如 `bimorphic`、`unreached`、`class_check`）。
  - 對照時間：灰度開關／發佈時間 vs P99 尖峰。
- **`-XX:-TieredCompilation` 唔啱**：關咗分層編譯，方法只會解釋執行，熱咗直接上 C2（冇 C1 中間層、冇 C1 收集 profile），啟動同重新編譯都更慢，通常令暖機更差。
- **加大 `-Xmx` 唔啱**：編譯後代碼放喺 **Code Cache**（非堆，Metaspace 隔籬），唔喺堆。Code Cache 滿同堆大小無關。
- **Code Cache**：
  - 滿咗 → JIT 停止編譯（`Compiler has been disabled.`），之後新熱點一直解釋執行 → 性能斷崖，而且**唔會自己好**，同去優化「慢一陣再好」唔同。
  - JDK 9+ 預設分段：**non-nmethods**（JVM 自己嘅 stub）、**profiled**（C1 帶 profile 嘅代碼）、**non-profiled**（C2 優化後代碼）。只睇總使用率可能誤判；要睇邊段滿，對應調 `NonNMethodCodeHeapSize` / `ProfiledCodeHeapSize` / `NonProfiledCodeHeapSize` 或總量 `ReservedCodeCacheSize`。

### 常見追問／陷阱

- 「去優化同 Code Cache 滿點分？」→ 去優化：短暫、會重新編譯好返，有 `made not entrant`；Code Cache 滿：持續變慢，有 `Compiler has been disabled`。
- 「OSR 係乜？」→ On-Stack Replacement：一個長循環喺方法**未返回**時已經好熱，JIT 可以喺循環中途將解釋執行換成編譯版本。所以「方法冇被調用好多次」都可能已經編譯咗。
- 「預熱點做？」→ 預熱流量要覆蓋真實分支組合（包括灰度開關兩種狀態）；只打健康檢查，profile 偏咗，真實流量一來反而觸發去優化。
- 「要唔要關投機優化？」→ 唔建議當線上調優旋鈕；重點係知道有呢種抖動、預熱同慢放量、監控編譯／去優化事件。
