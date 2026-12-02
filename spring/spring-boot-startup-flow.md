# Spring Boot 啟動流程（SpringApplication.run → refresh）

## 面試問題

`SpringApplication.run()` 做了什麼？自動配置的 Bean 喺邊一步被建立？

## 答法

### `new SpringApplication`

- 推斷 web 類型（**SERVLET** / **REACTIVE** / **NONE**）
- 從 `spring.factories`（自動配置喺 Boot 2.7+ 改讀 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`）載入 `ApplicationContextInitializer`、`ApplicationListener`
- 推斷 main class

### `run()` 主線

1. RunListeners **starting**
2. 準備 **Environment**（命令行參數、`application.yml`、profile；`EnvironmentPreparedEvent`）
3. Banner
4. **createApplicationContext**
5. **prepareContext**（跑 Initializer、註冊主類 `BeanDefinition`）
6. **refreshContext** ← 核心
7. afterRefresh → **started**（`ApplicationStartedEvent`，隨後 liveness = `CORRECT`）
8. 調用 `ApplicationRunner` / `CommandLineRunner`
9. **ready**（`ApplicationReadyEvent`，隨後 readiness = `ACCEPTING_TRAFFIC`）

### `refresh()` 重點

| 階段 | 做咩 |
|------|------|
| `invokeBeanFactoryPostProcessors` | `ConfigurationClassPostProcessor` 解析 `@Configuration` / `@ComponentScan` / `@Import`；自動配置喺呢步經 `AutoConfigurationImportSelector` 讀 `AutoConfiguration.imports`，按 `@Conditional` 篩選 —— **只係註冊 BeanDefinition，未建對象** |
| `registerBeanPostProcessors` | 註冊 BPP |
| `onRefresh` | Servlet 應用喺呢度建立內嵌 Tomcat（**未對外收流量**） |
| `finishBeanFactoryInitialization` | 實例化所有非 lazy 單例：構造/依賴注入 → Aware → BPP before → `@PostConstruct` / `afterPropertiesSet` → BPP after（**AOP 代理喺呢度生成**） |
| `finishRefresh` | `SmartLifecycle` start（Web server **開始監聽**）、`ContextRefreshedEvent` |

**面試一句話**：自動配置喺 **BeanFactoryPostProcessor** 階段只註冊定義；**真正建 Bean** 喺 `finishBeanFactoryInitialization`；對外收流量喺 `finishRefresh` 之後。但 **端口已聽 ≠ 已 Ready**：Runner 同 `ApplicationReadyEvent` 更後。

## 常見追問 / 陷阱

**(a) BPP 失效**

→ 喺 `BeanFactoryPostProcessor`（或過早被依賴的 Bean）注入普通 Bean 會令佢**提早實例化**，錯過 BPP → `@Transactional` / `@Async` 代理失效。日誌會見到 *"is not eligible for getting processed by all BeanPostProcessors"*。

**(b) Runner 與流量**

→ `ApplicationRunner` / `CommandLineRunner` 喺 **Web server 已監聽之後**先跑 → 預熱未完成流量可能先到。K8s readiness 應跟 `ApplicationReadyEvent` 之後的 `ReadinessState.ACCEPTING_TRAFFIC`（`/actuator/health/readiness`），**唔好用 TCP probe 只探端口**。

**(c) 啟動慢排查**

→ `BufferingApplicationStartup` + actuator `/actuator/startup` 睇邊個 Bean 慢；`spring.main.lazy-initialization=true` 可加快但會把錯誤**推遲到第一次請求**。

## 小練習

啟動後第一個 HTTP 請求才報 `NoSuchBeanDefinitionException`，但 `--debug` 顯示 auto-config matched。你會懷疑 lazy、條件評估階段，定係 `@Import` 順序？先查哪兩個配置？


## 深入：端口已聽 ≠ Ready、TCP probe、BFPP 提早建 Bean（2026-12-02 warm-up）

**面試題**：服務端口已開，K8s 用 TCP 探活就標 Ready，滾動期間首批請求超時；同時有 `@Transactional` 失效，日誌有 *not eligible for getting processed by all BeanPostProcessors*。你點解釋 `run()` 到收流量嘅順序？

### 監聽同 Ready 差喺邊幾步

官方順序（簡化）喺 `refresh` 完成之後：

1. Web server **開始監聽**（`finishRefresh` / `WebServerInitializedEvent`）——呢刻 TCP 已通
2. `ApplicationStartedEvent`，然後 liveness = `CORRECT`（進程「仲活」，唔等於可以收流量）
3. `CommandLineRunner` / `ApplicationRunner`（預熱、載入字典應放呢度，**唔好**放 `@PostConstruct`）——期間 readiness 仍係 `REFUSING_TRAFFIC`
4. `ApplicationReadyEvent`，**然後**先把 readiness 改成 `ACCEPTING_TRAFFIC`

所以「端口已聽」只係第 1 步。Runner 要跑 30 秒預熱，TCP／只探 `8080` 嘅 readinessProbe 會喺預熱中途就放流量進來，首批超時好常見。正確做法：開 health probes（`management.endpoint.health.probes.enabled=true`，Boot 2.3+），K8s HTTP 探 `/actuator/health/readiness`（live 用 `/actuator/health/liveness`），等 Ready 事件之後先接客。

### matched ≠ 已經有呢個單例

- 自動配置喺 BFPP 階段 **只註冊定義**。`--debug` 見到 matched，只說明條件通過、定義已註冊，**唔等於** `finishBeanFactoryInitialization` 已 new 出嚟。
- `spring.main.lazy-initialization=true` 令非 lazy 單例都延到**第一次用**先建：啟動變快，但缺 Bean、條件失敗、初始化異常會喺**第一個請求**先爆（例如 `NoSuchBeanDefinitionException`）。生產預熱路徑唔適合開全域 lazy 來「加快發版」。

### BFPP 注入業務 Bean

- 自寫 `BeanFactoryPostProcessor` 若 `@Autowired` 一個帶 `@Transactional` / `@Async` 嘅 Service，呢個 Service 會喺 **BPP 註冊完之前被提早實例化**，代理加唔上，扣款可能「冇事務就寫咗半步」。
- 日誌紅旗：`is not eligible for getting processed by all BeanPostProcessors (for example: not eligible for auto-proxying)`。修法：PostProcessor 唔好直接依賴業務 Bean（改 `BeanDefinition`、或延到 `ApplicationRunner` / `SmartInitializingSingleton`）；需要代理嘅 Bean 等常規初始化。

### 追問

- 「`ApplicationReadyEvent` 監聽器入面係咪已經 ACCEPTING？」→ 事件先發，readiness 狀態隨後先改；要以 readiness endpoint／`AvailabilityChangeEvent` 為準，唔好假設「聽到 Ready 就已經在收流量」。
- 「Liveness 同 Readiness 可唔可以都探同一條 TCP？」→ 唔好。Live 只表示進程未死；Ready 先表示可以接客。啟動預熱同優雅停機都靠 Ready 先拒流。
