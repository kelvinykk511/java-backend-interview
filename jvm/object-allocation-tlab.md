# 對象分配流程：TLAB、大對象、晉升老年代

## 面試問題

`new` 一個對象，JVM 喺堆入面點分配？多線程同時 new 點解唔會搶同一塊內存？

## 答法

1. **類加載檢查** → 未加載就先加載（見 [類加載](classloader-parent-delegation.md)）。
2. **逃逸分析**：唔逃逸可能做標量替換，根本唔上堆（見 [JIT 逃逸分析](jit-escape-analysis.md)）。
3. **TLAB（Thread Local Allocation Buffer）**：每個線程喺 Eden 預先領一小塊，自己內部用**指針碰撞（bump the pointer）**分配，**唔使加鎖**——呢個就係多線程 new 唔打架嘅原因。TLAB 預設開（`-XX:+UseTLAB`），佔 Eden 好細比例。
4. TLAB 唔夠：剩餘空間細就丟棄、領新 TLAB；對象大過 TLAB 就喺 **Eden 共享區用 CAS** 分配。
5. Eden 都唔夠 → **Minor GC / Young GC**。
6. **大對象**：G1 入面超過 Region 一半 = **Humongous 對象**，直接放 Humongous Region（老年代性質）；Serial/ParNew 用 `-XX:PretenureSizeThreshold`。
7. 分配完：清零（所以字段有預設值）→ 設對象頭（見 [對象布局](object-layout-compressed-oops.md)）→ 執行 `<init>` 構造器。

### 晉升老年代幾時發生

- 年齡到 `MaxTenuringThreshold`（預設 15，因為 age 只得 4 bit）。
- **動態年齡判斷**：Survivor 入面某年齡及以下嘅對象總和超過 Survivor 一半（`TargetSurvivorRatio=50`）→ 嗰個年齡以上直接晉升。
- **Survivor 放唔落**：Minor GC 後存活對象太多 → 直接晉升（premature promotion），係老年代莫名其妙變大嘅常見原因。

## 追問 / 陷阱

- **「Humongous 分配頻繁」點睇**：GC log 見 `G1 Humongous Allocation` 觸發 GC。典型係一次性讀大 JSON / 大 `byte[]` / 大 List。修：**分批／流式處理，唔造大對象**。調大 `-XX:G1HeapRegionSize`（1M~32M，2 嘅冪）只對「半區以下」有效——**Region 最大 32MB，半區=16MB，所以 >16MB 永遠係 Humongous**，加大 Region **救唔到** 20MB `readAllBytes`；仲可能令 Young 區變粗、GC 停頓特性改變。有時會伴隨 `to-space exhausted`（連續 Region／疏散空間唔夠）。
- **TLAB 浪費**：線程好多（例如幾千個平台線程）每個都揸住一塊 TLAB，Eden 碎片化、Young GC 變頻。
- 指針碰撞要堆**規整**（有壓縮嘅收集器）；CMS 呢類標記-清除要用**空閒列表**。
---

## 深入（2026-12-18）：G1 Humongous 排查、TLAB 浪費與過早晉升

### 面試問題

一個行情／對帳服務用 G1（Heap 8GB，預設 Region 4MB），平時延遲穩定，但每次批量匯出或拉取大訂單包（單次反序列化 3MB `byte[]` 或超大 JSON）時，GC log 頻繁出現 `G1 Humongous Allocation`，老年代升得好快甚至觸發 Mixed GC。問：`new` 一個對象點分配？點解 3MB 會繞過 TLAB 直接入老年代性質區域？加大 Region size 定改代碼？

### 答法

- **正常分配路徑**：類加載檢查 → JIT **逃逸分析**（未逃逸可標量替換，唔上堆）→ 線程私有 **TLAB**（Eden 內指標碰撞，無鎖快分配）→ TLAB 唔夠時喺 Eden 共享區 CAS 申請（或領新 TLAB）→ Eden 滿觸發 Young GC。
- **點解 3MB 直接變 Humongous**：G1 規定**對象大小 ≥ Region 一半**就係 Humongous 對象（4MB Region 嘅閾值係 **2MB**）。3MB 對象唔會放 TLAB／普通 Eden，直接佔連續嘅 **Humongous Region**（邏輯上屬老年代），容易觸發併發標記（IHOP）同碎片問題。
- **點解唔好淨係調大 Region**：調 `-XX:G1HeapRegionSize=8m` 雖然令 3MB 落回普通對象，但：
  1. G1 Region 上限只得 32MB（半區 16MB），再大嘅 payload 依然係 Humongous；
  2. Region 變粗可能改變 Young 區粒度同停頓預測。
  **根治係改代碼**：流式解析（Jackson `JsonParser` / `InputStream`）、分頁／分批處理，避免一次過構造幾 MB 嘅連續數組或大字串。
- **TLAB 浪費與線程數**：每條平台線程都會喺 Eden 佔一塊 TLAB；如果線程池亂開幾千條線程，Eden 被切碎、可用空間變少，Young GC 會明顯變頻。
- **除咗大對象，老年代快漲仲有兩個原因**：① **Survivor 放唔落**（單次 Young GC 存活過多，直接過早晉升 premature promotion）；② **動態年齡判斷**（Survivor 中某年齡及以下對象累計超 `TargetSurvivorRatio` 預設 50%，更高年齡直接晉升）。

### 追問／陷阱

- **「開咗逃逸分析點解仲係喺堆分配？」** → 逃逸分析只喺 C2 JIT 編譯熱點代碼後生效（冷代碼唔做）；而且對象如果被放入集合、跨方法傳出、或太大（`-XX:EliminateAllocationArraySizeLimit`），一樣會逃逸上堆。
- **「Humongous 對象要等 Full GC 先收到？」** → 唔係。JDK 8u40+ G1 支援 **Eager Reclaim**：只要該 Humongous 對象無老年代引用（Remembered Set 乾淨），喺普通 **Young GC** 就可以即時回收；怕嘅係佢被緩衝／緩存長期揸住，或者連續分配逼爆 IHOP 觸發併發標記／Full GC。
