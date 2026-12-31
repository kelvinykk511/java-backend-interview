# equals 與 hashCode 契約

## 面試問題

為什麼重寫 `equals` 一定要重寫 `hashCode`？契約是什麼？

## 答法

契約（核心兩條）：

1. **`equals` 為 true → `hashCode` 必須相同**
2. `hashCode` 相同 → `equals` 不一定 true（允許碰撞）

`HashMap` / `HashSet` 先用 hash 定位桶，再用 `equals` 比內容。只改 `equals`、忘了 `hashCode` → 邏輯相等的兩個物件可能進不同桶，`contains` / `get` 失敗。

實作要點：

- 用「業務相等」的欄位一起參與兩邊（IDE / Lombok `@EqualsAndHashCode` 可生成，但要懂）
- 可變物件當 key 很危險：改了參與 hash 的欄位會「丟」在 map 裡
- 對稱、反射、傳遞、一致性；`null` 回 false；別跟繼承搞混（常見用 `getClass()` vs `instanceof` 爭議）

## 常見追問 / 陷阱

「兩個物件 `hashCode` 一樣，放進 HashMap 會怎樣？」

→ 進同一桶，再用 `equals` 區分；Java 8+ 鏈太長可能轉紅黑樹。碰撞多只影響效能，不該破壞正確性——正確性靠 equals/hashCode 契約。

## 實戰例子：BigDecimal 做 key

`BigDecimal` 嘅 `equals`/`hashCode` 包含 scale，`1.0` 同 `1.00` 唔相等 → 做 HashMap key 會「查唔到同價」。詳見 [BigDecimal 與金額計算陷阱](./bigdecimal-money.md)。
---

## 深入：生產陷阱——可變 Key 洩漏、JPA Entity、Java `record` 與物件頭（2026-12-31）

### 面試題

重寫 `equals`／`hashCode` 的契約大家都背過，但在實際後端開發（HashMap、JPA/Hibernate、Lombok `@Data`、Java `record`）中，有哪些最容易踩的線上坑？

### 標準答案

- **可變物件當 Key → 查不到也刪不掉（記憶體洩漏）**：
  - 物件放進 `HashMap`／`HashSet` 後，若修改了參與 `hashCode()` 計算的欄位，新算出的 hash 指向別的桶。
  - 結果：`get(k)`、`contains(k)`、甚至 `remove(k)` 都找不到它；舊桶裡卻永遠掛著這個 Entry，成為殭屍物件，直到整個 Map 被回收或遍歷 `entrySet().removeIf(...)`。
  - **解法**：Map Key 優先用**不可變物件**（`String`、包裝類、全不可變欄位的 `record`）。
- **JPA / Hibernate Entity 千萬別無腦用 Lombok `@Data` / `@EqualsAndHashCode`**：
  - **`@GeneratedValue` 主鍵變異**：Entity `new` 出來時 `id == null`，放入 `HashSet` 後執行 `persist()` 拿到資料庫自增 `id`，`hashCode()` 立刻改變 → 變成上面說的「丟在 Set 裡刪不掉」。
  - **延遲載入代理（Proxy）破壞對稱性**：Hibernate 懶載入返回的是子類代理，若 `equals` 用 `getClass() != o.getClass()`，代理與真實 Entity 互比回傳 `false`；若直接讀 `other.field` 而非 getter，還可能讀到代理未初始化的 `null`。
  - **`@Data` 把 `@OneToMany` 關聯集合捲進 `hashCode`**：觸發意外 N+1 懶載入，甚至雙向關聯 `StackOverflowError`。
  - **解法**：Entity 用**不可變業務自然鍵（Natural Key）**實作 `equals`／`hashCode`；或退而求其次，`hashCode()` 返回固定常數（如 `getClass().hashCode()`，犧牲一點單集合效能換穩定），`equals()` 僅在 `id != null` 時比較 `id`，並用 `Hibernate.getClass(this)` 處理代理。
- **Java 16+ `record` 與陣列欄位陷阱**：
  - `record` 編譯器自動生成基於全部組件的 `equals`／`hashCode`，非常適合當複合 Key。
  - **但若組件包含陣列（如 `byte[]`、`int[]`）**：`record` 預設呼叫 `Arrays.equals` 嗎？**不會！** 它用 `Objects.equals(a, b)`（即 `==` 引用相等）與 `Objects.hashCode(a)`（陣列物件位址雜湊），兩個內容相同的 `byte[]` 當 Key 永遠 cache miss。必須改用 `ByteBuffer`／`List` 或自行覆寫 `equals`／`hashCode`（用 `Arrays.equals`／`Arrays.hashCode`）。
- **效能細節：`Objects.hash(...)` 在熱路徑的隱形成本**：
  - `Objects.hash(a, b, c)` 是可變參數 `Object...`，每次呼叫都會**分配一個 `Object[]` 陣列並對基本型別裝箱**。在撮合／高頻快取熱路徑上，手寫 `31 * result + field`（或 IDE 生成）可避免大量短命垃圾物件。
- **預設 `Object.hashCode()` 與 JVM 物件頭（Mark Word）**：
  - 沒重寫 `hashCode()` 時呼叫的是 `identityHashCode`，JVM 會懶生成並**寫入物件頭 Mark Word**。在 JDK 15 之前（有偏向鎖時），呼叫過 `identityHashCode` 的物件會直接撤銷／禁止偏向鎖（因為 Mark Word 放不下 Thread ID 與 hashCode 兩者）。

### 常見追問／陷阱

- **「`IdentityHashMap` 跟一般 `HashMap` 差在哪？」**
  - `IdentityHashMap` 故意違背 `equals` 契約，改用 `==` 與 `System.identityHashCode()`，常用於序列化框架／Spring 追蹤物件圖防循環引用。
- **「繼承體系中 `instanceof` vs `getClass()` 怎麼選？」**
  - 子類新增了影響相等性的欄位時，用 `instanceof` 會破壞**對稱性或傳遞性**（父.equals(子) 為 true，子.equals(父) 為 false）；因此《Effective Java》建議**優先用組合代替繼承**，或只有在類是 `final`／子類不加狀態時才用 `instanceof`。
