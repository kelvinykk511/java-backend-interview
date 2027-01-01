# Spring Boot：自動配置與 @Conditional

## 面試問題

Spring Boot「自動配置」是怎麼生效的？`@ConditionalOnClass` / `OnMissingBean` / `OnProperty` 各解決什麼？怎麼 debug「starter 引了卻沒 Bean」？

## 答法

**機制（面試版）**

1. `@SpringBootApplication` 含 `@EnableAutoConfiguration` → 啟動時載入自動配置清單。
2. 清單來源：Boot 2.7+ 用 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`；舊版是 `META-INF/spring.factories`（`EnableAutoConfiguration` 鍵）。
3. 每個 `*AutoConfiguration` 上掛一堆 **`@Conditional*`**：條件成立才註冊裡面的 `@Bean`。
4. 你自己的 `@Configuration` / `@Bean` 通常優先；Boot 用 `OnMissingBean` 做到「有自訂就不裝預設」——**自動配置不跟用戶 Bean 搶**。

**常見條件（記名字就夠）**

| 註解 | 意思 |
|------|------|
| `@ConditionalOnClass` | classpath 有某類才啟用（有沒有依賴） |
| `@ConditionalOnMissingBean` | 容器裡還沒有同型／同名 Bean 才建預設 |
| `@ConditionalOnProperty` | 某個 `application.yml` 屬性匹配才開 |
| `@ConditionalOnWebApplication` | Web 環境才裝 |

**覆蓋／關閉**

- 自己宣告同型 `@Bean`（觸發 `OnMissingBean` 讓路）
- `spring.autoconfigure.exclude=…` 排除整個 AutoConfiguration
- 改對應 `spring.xxx.enabled=false`（若該模組有提供）

**怎麼 debug**

- 啟動加 `--debug`（或 `debug=true`）→ 印 **ConditionEvaluationReport**：哪些 auto-config matched / negative matched。
- 對照 exclude、屬性、自己是否已提供同型 Bean。

**面試一句話**：自動配置 = **條件化的預設 Bean 工廠**；條件不滿足就不裝，有你的 Bean 就讓路。

## 常見追問 / 陷阱

「classpath 有類（OnClass 過了）為什麼還是沒有那個 Bean？」

→ OnClass 只是門檻之一。還可能：`OnProperty` 沒開、`OnMissingBean` 被你（或別的 starter）的同型 Bean 擋掉、被 `exclude`、或 `@Bean` 方法上還有更細的條件沒過。看 Report，別只看依賴樹。

「`@Conditional` 寫的順序／放類上還是方法上有差嗎？」

→ 有。類級條件不過 → 整個配置類跳過；方法級只影響該 `@Bean`。條件評估有階段（parse vs register），自訂條件別假設「一定看得到別的 Bean」。

「自訂 starter 常見坑」

→ `AutoConfiguration.imports`（或 factories）路徑／類名寫錯；忘記加 `@AutoConfiguration`／條件；把業務 `@Component` 掃進自動配置包導致重複或循環；用戶沒引對依賴 → OnClass 永遠不過。

## 小練習

引了 `spring-boot-starter-data-redis`，卻沒有 `RedisTemplate` Bean。你會先查哪三件事？`--debug` 報告裡 matched / negative 分別代表什麼？


---

## 深入（2027-01-01）：`@ConditionalOnMissingBean` 順序坑、`proxyBeanMethods` 與自訂 Starter 實戰

### 面試問題

寫公司內部 `*-spring-boot-starter` 時，在自動配置類裡用 `@ConditionalOnMissingBean` 提供預設 Bean，為什麼有時業務方自訂的 Bean 會被搶先覆蓋或啟動報衝突？另外，Spring Boot 3 官方 `@AutoConfiguration` 為什麼預設 `proxyBeanMethods = false`，這會帶來什麼坑？

### 答法

- **`@ConditionalOnMissingBean` 只該用在自動配置類，不要用在業務 `@Configuration` 之間互相兜底**：
  - Spring 啟動時會先解析 `@ComponentScan` 掃到的業務 `@Configuration`，最後才透過 `DeferredImportSelector` 載入 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 裡的自動配置類。
  - 若在兩個普通業務配置類之間互相寫 `@ConditionalOnMissingBean`，評估順序取決於掃描順序，極易出現「先解析的誤判沒有 Bean 而搶先註冊」。
- **切忌讓自動配置類被 `@ComponentScan` 掃到**：
  - Starter 的 `*AutoConfiguration` 必須放在業務主包之外（或單獨包名），**只透過 `AutoConfiguration.imports` 註冊**。
  - 一旦放進業務主包被 `@ComponentScan` 提前掃入，它就退化成普通 `@Configuration`，在業務自訂 Bean 註冊前就評估 `@ConditionalOnMissingBean`，直接搶佔預設 Bean。
- **多個自動配置類之間的順序**：
  - 使用 `@AutoConfiguration(before = ..., after = ...)`（Spring Boot 2.7+/3.x 取代舊的 `@AutoConfigureBefore/After`）。
  - 注意：這組順序註解**只對自動配置類生效**，對普通 `@ComponentScan` 掃描進來的 `@Configuration` 無效。
- **`@AutoConfiguration` 與 `proxyBeanMethods = false`（Lite Mode）**：
  - 普通 `@Configuration` 預設 `proxyBeanMethods = true`，Spring 會為其生成 CGLIB 代理子類，攔截內部 `@Bean` 方法互調以保證回傳同一單例。
  - `@AutoConfiguration` 預設 `proxyBeanMethods = false`，跳過 CGLIB 代理，加快啟動並減少 Metaspace 佔用。
  - **代價**：在配置類內部直接 `this.otherBean()` 呼叫另一個 `@Bean` 方法**不會被攔截**，每次呼叫都會真的 `new` 出新物件；必須改用**方法參數注入**（如 `auditLogger(AuditFormatter formatter)`）。
- **排錯方式**：啟動加 `--debug` 看 `ConditionEvaluationReport`（`Positive matches` / `Negative matches`），或開 Actuator `/actuator/conditions` 逐條核對。

### 常見追問／陷阱

- **可選依賴觸發 `NoClassDefFoundError`**：Spring 解析類級 `@ConditionalOnClass(Foo.class)` 時是讀位元組碼（ASM）不會立刻載入 `Foo`；但如果把可能缺席的 `Foo` 直接寫在該配置類 `@Bean` 方法的**回傳型別或參數簽名**裡，JVM 載入該配置類反射方法時仍會拋 `NoClassDefFoundError`。解法：把相關 `@Bean` 拆進獨立的靜態內部配置類（`@Configuration(proxyBeanMethods = false)`），或條件註解改用 `name = "com.xxx.Foo"`。
- **Spring Boot 3 移除 `spring.factories` 自動配置**：Boot 2.7 廢棄、3.0 正式移除 `META-INF/spring.factories` 的 `EnableAutoConfiguration` 載入，升級後舊自訂 Starter 靜默失效，必須遷移到 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`。
