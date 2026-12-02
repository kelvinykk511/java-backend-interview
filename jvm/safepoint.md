# JVM Safepoint（安全點）

## 面試問題

什麼是 Safepoint？為什麼「不是只有 GC」才會停頓執行緒？Time-to-Safepoint 跟 GC pause 差在哪？

## 答法

- **Safepoint**：JVM 要求「所有（或指定）Java 執行緒都停在可安全操作的點」——此時堆／執行緒狀態穩定，才能做全局操作。
- **常見觸發**：Stop-The-World GC、deoptimization、biased lock 撤銷、部分 JVMTI／heap dump、線程 dump（`jstack` / `jcmd Thread.print`）等。
- **執行緒怎麼停**：跑編譯碼時在「安全點輪詢」處檢查（方法返回、多數 loop back-edge）；跑解釋碼／阻塞在 JNI／鎖上時另有進入路徑。卡住進不了 safepoint 的執行緒會拖長 **Time-to-Safepoint（TTSP）**。
- **TTSP ≠ GC pause**：應用「停住」的總時間 ≈ **到達 safepoint 的等待** + **safepoint 內實際工作**（含 GC）。Young GC 本身 5ms，但若某執行緒卡在少輪詢熱迴圈，TTSP 可能先燒掉幾十到幾百 ms——日誌裡看起來像「莫名 STW」。
- **日誌怎麼分**：開 `-Xlog:safepoint=info`（舊旗標 `-XX:+PrintGCApplicationStoppedTime`）。對比 **`Reaching safepoint`（TTSP）** 與 **`At safepoint`（點內工作，含 GC）**；`Total` 先至係應用感受到嘅停頓。GC 日誌只接近「At safepoint」其中 GC 嗰段，**別只看 GC pause 就斷定全是回收器**。
- **面試一句話**：Safepoint 是 JVM 做全局動作前的「全員集合點」；線上偶發長停頓不一定是 GC，先分清 TTSP 跟點內工作。

## 常見追問／陷阱

「把 GC 停頓調小就不會卡了？」／「`jstack` 本身安全嗎？」

→ 不一定。數值熱迴圈少輪詢會拉長 TTSP，看起來像莫名 STW。另：**`jstack`／線程 dump 本身也要進 safepoint**——業務尖峰時「dump 卡很久才出結果」常是 TTSP 慢的症狀，不是 dump 工具壞了；此時 dump 還會再疊一層短暫 STW，排查要避開尖峰或先看 safepoint 日誌。

## 小練習

線上 `jstack` 偶發卡很久才出結果，同時業務延遲尖峰；你會先看哪些指標／日誌區分「GC 停頓」和「Time-to-Safepoint 慢」？


## 深入：TTSP vs GC pause、counted loop、JNI／GCLocker（2026-12-02 warm-up）

**面試題**：P99 偶發飆到 80–200ms，GC 日誌 Young pause 只有 3–8ms。尖峰時 `jstack` 要等好耐先出。同事主張把 `MaxGCPauseMillis` 再調低。你點睇？

### 先把「停頓」拆開

- 應用感受到嘅停頓 ≈ **Reaching safepoint（TTSP）** + Cleanup + **At safepoint**（先至包括 GC 工作）。開 `-Xlog:safepoint=info,gc=info`，同一輪事件可以對上：GC 日誌寫 4–6ms，但 safepoint 行嘅 `Total` 可能已經係 100ms+——差額多半喺 `Reaching safepoint`。
- 調低 `-XX:MaxGCPauseMillis` 只係改回收器嘅**停頓目標**，改唔到「有條線程到唔了集合點」。TTSP 長嗰陣，呢招基本救唔到 P99。
- 可再加 `-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=1000`（毫秒），超時會打日誌，方便證實係等線程而唔係 GC 本身慢。

### 邊類線程會拖 TTSP

- **編譯後嘅 Java 熱迴圈**：C2 對 **counted loop**（`int` 計數、迴圈內無呼叫）曾經可以成個 loop 完先輪詢。JDK 10 起有 loop strip mining，較新 JDK（17／21 常見預設已開 `-XX:+UseCountedLoopSafepoints`）會拆成「內層跑一段、外層先 poll」。若跑舊 JDK 8、或者顯式 `-XX:-UseCountedLoopSafepoints`，掃數百萬檔 order book 嘅純計算迴圈就可以令 Reaching 去到幾百 ms 甚至秒級。
- **陷阱：唔係所有 JNI 都會拖 TTSP**。普通 native（`_thread_in_native`）通常已經算安全，VM **唔使等佢返回**先入點。真正拖 `Reaching` 嘅，多數係仲喺 Java 編譯碼、少咗 poll 嘅線程。
- **`GetPrimitiveArrayCritical`／GCLocker** 係另一類：持有 critical section 期間可能 **pin 住陣列、擋 GC**（日誌常見 `GCLocker Initiated GC`），表現係分配卡住或 GC 被推遲，**同 TTSP 要分開講**。JNI 規範要求呢段要盡量短，唔好一次對數十萬 byte 做完先 Release。

### 尖峰慎用 `jstack`／`jmap`

- `jstack`、`jcmd Thread.print`、heap dump 多數都要一次**全局 safepoint**（例如 `PrintThreads`）。TTSP 已經慢時，工具會「等好耐先出」，之後再疊一輪 STW。應先睇已開嘅 safepoint／GC 日誌；要取棧盡量先摘流量，或用較少依賴 safepoint 嘅 profiler（並意識到「safepoint bias」：只在 poll 處取樣會睇唔到嗰條少 poll 嘅熱迴圈）。

### 追問

- 「GC pause 好短就唔會係 JVM 停頓？」→ 唔等於。先對 `Reaching safepoint`。
- 「長 JNI 一定係 TTSP？」→ 唔一定；先分普通 native、critical／GCLocker、同少輪詢嘅 Java 迴圈。
