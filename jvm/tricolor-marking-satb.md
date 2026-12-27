# 三色標記 + 並發標記漏標（SATB vs 增量更新）

> 面試問法：「G1 / CMS 並發標記時，用戶線程仲喺度改引用，點樣保證唔會將活對象當垃圾清走？」

## 一句講晒
並發標記用「三色」記錄進度；用戶線程同時改引用可能令**活對象漏標**。修法係用**寫屏障**記低改動：CMS 用**增量更新**，G1 用 **SATB（開始時快照）**，最後一個短 STW（remark）補返。

## 三色係咩
- **白**：未掃到（標記完仲係白 = 垃圾）
- **灰**：自己掃到，但佢引用嘅對象未掃完
- **黑**：自己同所有直接引用都掃完

## 漏標要同時滿足兩個條件
1. 用戶線程將一個**白對象**掛到**黑對象**下面（黑唔會再被掃）
2. 同時刪咗所有**灰對象 → 該白對象**嘅路徑

兩個同時發生 → 白對象明明仲有人用，但冇人再掃到佢 → 被當垃圾回收 → 程序出錯（唔係慢，係錯）。

## 兩種修法：各破一個條件
| | 增量更新（Incremental Update） | SATB（Snapshot-At-The-Beginning） |
|---|---|---|
| 誰用 | CMS | G1（Shenandoah 都係 SATB 一類） |
| 破哪個條件 | 條件 1：黑對象新增引用 → 將黑重新變灰，remark 再掃 | 條件 2：刪引用前，將**舊值**記低當活 |
| 屏障位置 | 寫後屏障（記新值） | 寫前屏障（記舊值） |
| 代價 | remark 要重掃變灰嘅對象，可能好耐 | 會有**浮動垃圾**（本輪死咗都當活，下輪先清），但 remark 短 |

- 新分配嘅對象：G1 用 TAMS（Top At Mark Start）指針，標記開始之後分配嘅一律當活。

## 常見追問 / 陷阱
- **「多標」同「漏標」唔同**：多標 = 浮動垃圾，只係晚啲清，冇害；漏標 = 錯殺活對象，係正確性 bug，所以一定要防。
- **點解仲要 STW？** 初始標記（GC Roots）同 remark（處理 SATB 隊列 / 重掃）都要短暫停頓；並發階段先唔停。
- **ZGC 呢？** 用**讀屏障 + 染色指針**，連移動對象都並發做，思路唔同（見 [zgc-vs-g1](zgc-vs-g1.md)）。
- 寫屏障唔係內存屏障（volatile 嗰種）；呢度係 GC 喺每次寫引用時插入嘅一小段代碼。

## 相關
- [G1 基礎](g1-gc-basics.md)、[G1 調優](g1-tuning.md)、[Safepoint](safepoint.md)

---

## 深入（2026-12-27）：G1 SATB 實戰退化、Remark 變長與 ZGC 染色指針／讀屏障對比

### 面試可以點追

G1 已經用了並發標記 + SATB，為什麼壓測或大促時 `Remark` 偶爾還是會 STW 幾百毫秒，甚至並發標記還沒跑完就退化成 Full GC？ZGC 的「染色指針 + 讀屏障」跟 G1 的寫屏障有什麼本質差異？

### 答法

**1. G1 兩種寫屏障各做各的事（別混為一談）**
- **寫前屏障（Pre-Write Barrier → SATB）**：只在**並發標記期間**生效，覆寫引用前把「舊引用」塞進線程私有的 SATB Buffer，滿了提交到全域 SATB Queue，避免灰→白斷裂造成漏標。
- **寫後屏障（Post-Write Barrier → Card Table / RSet）**：平時也在跑，記錄跨 Region 引用（老年代→年輕代等），維護 Remembered Set（RSet），讓 Young/Mixed GC 不必全堆掃描。

**2. 為什麼 `Remark` 還是要 STW 且可能變長？**
- 並發標記結束前必須短暫 STW 做 **Remark**，排空最後一批還沒處理完的 **SATB Buffer**、處理 **Weak/Soft/Phantom Reference** 佇列與類卸載（Class Unloading）。
- 如果並發標記期間業務大量修改引用、產生大量短命／弱引用物件（例如大促大量緩存淘汰或 Reflection／動態代理），SATB Queue 與 Reference 處理就會拉長 Remark 停頓。

**3. 為什麼並發標記還沒跑完會退化成 Full GC？**
- SATB 的代價是**浮動垃圾（Floating Garbage）**：標記開始後才死掉的物件本輪照樣當活，標記期間新分配的物件（TAMS 之上）也一律當活。
- 如果 **IHOP（`InitiatingHeapOccupancyPercent`，預設 45%，JDK 9+ 開啟自適應 IHOP）** 觸發太晚、物件分配速率高，或頻繁產生 **Humongous 大物件**直接吃掉老年代 Region，在並發標記 + Mixed GC 騰出空間前堆就滿了 → 先 `Evacuation Failure (to-space exhausted)` → 嚴重時退化成 **STW Full GC**。
- 應對：留足預留空間（`G1ReservePercent`）、避免高頻大物件分配、確認沒有關掉自適應 IHOP 或手動設得過高、必要時適度增大堆或調整 `ConcGCThreads`。

**4. ZGC 為什麼能連「移動物件」都並發？**
- G1 的疏散（Evacuation／複製活物件）必須 **STW**，否則用戶線程會讀寫到舊地址。
- ZGC 把標記與轉發狀態直接編碼進 64 位指針的高位（**染色指針 Colored Pointers**），並在用戶線程**讀取引用時觸發讀屏障（Load Barrier）**：若發現指針顏色舊或物件已搬遷，就透過轉發表（Forwarding Table）當場把指針修正為新地址（**自愈 Self-Healing**），所以標記和搬遷都能並發做，停頓幾乎只剩掃描 GC Roots 的亞毫秒級 STW。

### 追問／陷阱
- **「寫屏障會不會拖慢寫入？」**：會，G1 既有寫前（SATB）又有寫後（RSet）屏障；ZGC 讀屏障則增加少量讀引用開銷（吞吐略低於 G1，換取極低尾延遲）。
- **「浮動垃圾會不會造成 OOM？」**：正常不會（下輪 GC 會清），但若分配速率 > 並發標記與回收速率，會觸發 `to-space exhausted` 甚至 Full GC 抖動。
