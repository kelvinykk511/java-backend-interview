# 線上 OOM（Java heap space）排查

**Q:** 線上服務報 `java.lang.OutOfMemoryError: Java heap space` 之後掛咗，重啟就好，但隔幾日又再出。你點樣搵根因？

## 先分清係邊種 OOM（睇錯誤訊息後半句）
- `Java heap space`：堆滿，最常見。
- `GC overhead limit exceeded`：GC 用咗 >98% 時間但收唔返 <2% 內存，本質都係堆唔夠/洩漏。
- `Metaspace`：類太多（動態代理、Groovy、熱部署），見 [metaspace-oom](metaspace-oom.md)。
- `Direct buffer memory`：Netty/NIO 堆外內存，堆 dump 睇唔到，要查 `-XX:MaxDirectMemorySize`、ByteBuf 冇 release。
- `unable to create native thread`：線程開太多（線程池無上限、`ulimit -u`），唔係堆問題。

## 標準步驟
1. **預先配好參數**（事後先加就遲咗）：`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump/`，加 GC 日誌。
2. 拎到 `.hprof` 用 MAT / VisualVM 打開：
   - **Leak Suspects** 報告先睇一眼。
   - **Dominator Tree** 按 Retained Heap 排序，搵佔最大的對象。
   - 對可疑對象睇 **Path to GC Roots**（排除弱/軟引用），睇係邊個一直拎住佢。
3. 未掛但懷疑緊：`jstat -gcutil <pid> 1000` 睇老年代 (O) 每次 Full GC 後係咪越嚟越高 → 洩漏；`jmap -histo:live <pid> | head` 睇邊類對象數量暴升。
4. 區分「洩漏」vs「真係唔夠」：Full GC 後老年代回落到穩定水位 = 唔夠/突發大對象；持續爬升唔落 = 洩漏。

## 常見元兇
- 靜態 `Map` 當緩存冇淘汰、冇上限（用 Caffeine 設 maximumSize/expire）。
- `ThreadLocal` 喺線程池入面用完冇 `remove()`。
- 一次過查大量數據：`SELECT *` 冇分頁、導出 Excel 全部讀入內存（改流式/分批）。
- 無界隊列堆積：`LinkedBlockingQueue` 預設無界，下游慢就無限堆任務。
- 監聽器/回調註冊咗冇註銷；內部類拎住外部大對象。

## 追問 / 陷阱
- 「點解唔直接加大 -Xmx？」→ 洩漏情況下加大只係延遲爆炸，仲令 Full GC 停頓更長。
- 「容器入面點設堆？」→ 用 `-XX:MaxRAMPercentage=75` 跟容器 limit，留位畀 Metaspace、線程棧、Direct memory，否則可能被 cgroup OOM-kill（呢個冇 Java 錯誤，只見 `exit 137`）。
- 大堆 `jmap -dump` 會 STW 好耐，要先將實例從負載均衡摘走。


## 深入：洩漏 vs 唔夠、容器 exit 137、dump 陷阱（2026-12-01 warm-up）

**面試題**：服務隔幾日報 `java.lang.OutOfMemoryError: Java heap space`，重啟就好。你點分「洩漏」同「真係唔夠／突發大對象」？有啲 Pod 冇 Java OOM 日誌、只有 `exit 137`，又點睇？

### 先分清楚「邊種內存死」

- 完整訊息後半句先決定方向：`Java heap space`／`GC overhead limit exceeded` 先當堆；`Metaspace`、`Direct buffer memory`、`unable to create native thread` **唔係**加大 `-Xmx` 能解，見上文同 [Metaspace OOM](metaspace-oom.md)。
- **`exit 137`**（128+9）多數係容器／cgroup 嘅 **OOM killer（SIGKILL）**，JVM 可能嚟唔切寫 heap dump 或 Java 異常。呢個同 `Java heap space` 要分開查：常見係 `-Xmx` 加到接近甚至等於容器 limit，未留位畀 Metaspace、線程棧、Direct memory、native。應用應以 `-XX:MaxRAMPercentage`（例如 70–75）跟 limit，而唔係把 `-Xmx` 設到同 limit 一樣。

### 洩漏 vs 唔夠 vs 突發大對象

- `jstat -gcutil <pid> 1000` 連續睇：每次 Full GC 後老年代（O）**回到穩定水位** → 容量不夠或一陣大分配；**每次 FGC 後水位都更高** → 洩漏。
- 單次好大嘅 `byte[]`／一次性 `readAllBytes`／冇分頁嘅導出，好常見係**突發大對象**，唔等於靜態 `Map` 緩存洩漏。MAT 要睇呢個對象有冇穩定 GC Root（靜態欄位、線程、長生命周期緩存）；一次性請求結束就應該可以被回收。
- 加大 `-Xmx` 喺洩漏場景只係**延遲爆炸**，而且 Full GC 停頓更長；只能當臨時頂住，唔係根治。

### Dump 同 MAT 嘅常見陷阱

- **預先**開 `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=...`，path 要落到**持久卷**。K8s emptyDir／容器銷毀後 dump 會一齊冇咗，事後先加參數已經遲。
- 生產 `jmap -dump`／`jcmd GC.heap_dump` 會 STW。高峰要先從 LB 摘就緒再做，見 [CPU 100% 排查](cpu-100-troubleshooting.md)、[Safepoint](safepoint.md)。
- `jmap -dump:live` 會先做一次 GC 再 dump：STW 更長，而且剛好被回收嘅大對象可能唔見咗，令「突發分配」更難證實。OOM 當下由 JVM 自己 dump 通常更有用。
- MAT：**Retained Heap** 同 Path to GC Roots（排除弱／軟引用）先判斷「邊個一直拎住」；Dominator 第一名係一個大 `byte[]` 只係起點，唔好即刻標洩漏。

### RSS 遠大於 heap used

進程 RSS 已經接近 limit，但 heap used 只有一兩 GB：先查堆外同 native，而唔好再加堆。常見係 Netty／NIO Direct ByteBuffer 冇 release、線程數 × 棧、Metaspace、或其他 native 庫。可用 NMT（`-XX:NativeMemoryTracking=summary` + `jcmd VM.native_memory`）、Direct 指標、線程數對一下。
