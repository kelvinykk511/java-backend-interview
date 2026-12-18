# BigDecimal 與金額計算陷阱

## 面試問題

金額點解唔可以用 `double`？用咗 `BigDecimal` 仲有咩坑？

## 答法

- **`double` 唔得**：二進制浮點表示唔到 0.1，`0.1 + 0.2 = 0.30000000000000004`，累計對帳一定差數。
- **構造要用字符串**：`new BigDecimal(0.1)` 得到 `0.1000000000000000055511...`；用 `new BigDecimal("0.1")` 或 `BigDecimal.valueOf(0.1)`（行 `Double.toString`）。
- **比較用 `compareTo`，唔好用 `equals`**：`equals` 連 scale 一齊比，`1.0` 同 `1.00` equals 係 false，`compareTo` 係 0。
- **`divide` 一定要畀 scale + `RoundingMode`**：`1/3` 冇指定會拋 `ArithmeticException: Non-terminating decimal expansion`。
- **捨入方向係業務規則**：`HALF_UP`（四捨五入）vs `HALF_EVEN`（銀行家捨入，減少累計偏差）。交易所常見：向用戶收嘅手續費 `UP`，畀用戶嘅數 `DOWN`，精度按幣種/交易對配置（`setScale(precision, mode)`）。
- **輸出用 `toPlainString()`**：`toString()` 可能出科學記數法（`new BigDecimal("100").stripTrailingZeros()` → `1E+2`）。
- **跨系統**：DB 用 `DECIMAL(p,s)`（例如 `DECIMAL(36,18)`）；JSON 傳字符串，因為 JS number 只得 2^53 精度；Jackson 可開 `WRITE_BIGDECIMAL_AS_PLAIN`。
- **另一派**：用 `long` 存最小單位（分、satoshi），快又冇 scale 問題；ETH wei（18 位）會爆 `long` → 用 `BigInteger`。
- **`BigDecimal` 係不可變**：`a.add(b)` 唔會改 `a`，要接返回值。

## 常見追問 / 陷阱

「用 `BigDecimal` 做 `HashMap`/`HashSet` key 有咩問題？」

→ `hashCode` 同 `equals` 都睇 scale：`put(new BigDecimal("100.10"))` 之後用 `"100.1"` 查唔到，Set 入面仲會有兩個「同價」元素。修正：入 map 前統一 `setScale` 或 `stripTrailingZeros()`；或者用 `TreeMap`（靠 `compareTo`，`1.0` 同 `1.00` 當同一個 key）。訂單簿價格檔位通常本身就用 `TreeMap`/跳表。

相關：[equals 與 hashCode 契約](./equals-hashcode.md)
---

## 深入（2026-12-18）：撮合／結算場景下的精度、尾差與對帳

### 面試問題

撮合與手續費結算服務用 `BigDecimal` 計數，線上遇到幾個問題：
1. 有人從 JSON 反序列化 `double` 後再 `new BigDecimal(d)`，對帳尾數差咗幾位；
2. 盤口用 `HashMap<BigDecimal, Level>`，`"100.10"` 寫入、`"100.1"` 查唔到；
3. 手續費或均價計算 `a.divide(b)` 偶爾拋 `ArithmeticException`；
4. 將一筆總額按比例分畀多個帳戶後，各人相加比總額少咗 0.01（尾差）。

點解會出現？面試官問你點設計金額計算規範，你點答？

### 答法

- **杜絕二進制浮點入口**：JSON／RPC 金額一律傳**字串**，用 `new BigDecimal(str)`；唔好用 `double` 中轉，更唔好 `new BigDecimal(double)`（會把 IEEE-754 誤差帶入去）。
- **Map key 與判等規範**：`BigDecimal.equals` 同 `hashCode` 都計 `scale`（`100.10` ≠ `100.1`）。判等一律用 `compareTo() == 0`；做 `HashMap` key 前統一歸一化（按交易對 `tickSize` 固定 `setScale`，或 `stripTrailingZeros()`），盤口價格檔位更常用 `TreeMap`（按 `compareTo` 排序與判等）。
- **除法必帶精度與捨入**：永遠寫 `divide(divisor, scale, RoundingMode)`；唔指定 `RoundingMode` 遇到無限循環小數（如 `1 / 3`）直接拋 `ArithmeticException`。
- **捨入方向係業務／風控規則**：唔係一律 `HALF_UP`——交易所常見對平台有利原則（收費用 `UP`、派發／提幣用 `DOWN`），且寫入配置按幣種／交易對精度截斷。
- **分賬尾差處理（Penny Allocation）**：按比例拆分後「前 N-1 份向下取整，最後一份 = 總額 − 已分總和」，或者將餘數入專用**尾差／手續費歸集帳戶**，保證借貸平衡（雙重記帳總和嚴格相等）。
- **高頻熱路徑取捨**：`BigDecimal` 不可變，每次運算都 `new` 對象（增 GC 壓力）；撮合引擎內部常改用固定比例 `long`（例如乘 `10^8` 存 satoshi），出入口再轉 `BigDecimal`；超過 `long` 上限（如 ETH 18 位 wei）用 `BigInteger`。

### 追問／陷阱

- **`stripTrailingZeros().toString()` 出科學記數法**：`new BigDecimal("100").stripTrailingZeros().toString()` 會變 `"1E+2"`，寫入對帳檔或傳畀前端／下游可能解析失敗。對外輸出字串一律用 **`toPlainString()`**（Jackson 開 `WRITE_BIGDECIMAL_AS_PLAIN`）。
- **忘記不可變性**：寫 `total.add(fee)` 冇賦值，結果被丟棄。
