# Spring Bean 生命週期

## 面試問題

Spring 容器裡一個 Bean 從創建到銷毀，大致經過哪些關鍵階段？`@PostConstruct` 和 `InitializingBean` 誰先誰後？

## 答法

- **大致順序**：實例化 → 屬性注入（依賴注入）→ Aware 回調（如 `BeanNameAware` / `ApplicationContextAware`）→ `BeanPostProcessor.postProcessBeforeInitialization` → 初始化（`@PostConstruct` → `InitializingBean.afterPropertiesSet` → 自訂 `init-method`）→ `BeanPostProcessor.postProcessAfterInitialization`（AOP 代理常在這裡包一層）→ 使用中 → 銷毀（`@PreDestroy` → `DisposableBean.destroy` → 自訂 `destroy-method`）。
- **記住兩點就夠面試**：先注入再初始化；銷毀時先註解/接口再開自訂方法。
- **實務**：業務初始化優先用 `@PostConstruct`（清楚、不綁 Spring 接口）；需要改所有 Bean 行為才寫 `BeanPostProcessor`。

## 常見追問 / 陷阱

「為什麼 `@Transactional` 在同類自調會失效？」

→ 代理通常在 **初始化之後** 才套上。同類內部 `this.method()` 不走代理，事務攔截器進不去（跟生命週期/代理時機有關）。

---

## 進階（2026-10-30）：BeanFactoryPostProcessor vs BeanPostProcessor + 啟動預熱陷阱

### 面試問題

`BeanFactoryPostProcessor` 同 `BeanPostProcessor` 有咩分別？如果喺 `@PostConstruct` 入面調自己嘅 `@Transactional` 方法做緩存預熱，事務會唔會生效？

### 答法

- **兩個擴展點，時機唔同**：
  - `BeanFactoryPostProcessor`（BFPP）：**Bean 未實例化之前**，改 **BeanDefinition**（設計圖）。例子：`PropertySourcesPlaceholderConfigurer` 解析 `${}`、`ConfigurationClassPostProcessor`（它係 `BeanDefinitionRegistryPostProcessor`）掃 `@Configuration`/`@ComponentScan`/`@Import` 註冊更多 BeanDefinition。
  - `BeanPostProcessor`（BPP）：**每個 Bean 實例化 + 注入之後**，改 **Bean 實例**。例子：`AutowiredAnnotationBeanPostProcessor` 處理 `@Autowired`、`CommonAnnotationBeanPostProcessor` 處理 `@PostConstruct`、`AbstractAutoProxyCreator` 喺 `postProcessAfterInitialization` 包 AOP 代理（事務、`@Async`）。
  - 一句記：**BFPP 改圖紙，BPP 改成品**。
- **`@PostConstruct` 調自己 `@Transactional` 方法**：**唔生效**。
  - `@PostConstruct` 喺 `postProcessBeforeInitialization` 階段跑，代理要到 **After** 先包；而且 `this.xxx()` 本身就唔經代理。
  - 改法：預熱放到 `ApplicationRunner` / `@EventListener(ApplicationReadyEvent.class)`（容器全部就緒、代理已經包好），並經由注入嘅另一個 Bean（或 `TransactionTemplate`）調用。
- **`@PostConstruct` 做重活嘅風險**：拖慢啟動、K8s readiness 未 ready 前就打外部依賴、拋異常會令整個 context 啟動失敗。

### 常見追問 / 陷阱

- **BFPP 用 `@Bean` 聲明要 `static`**：否則要先實例化成個 `@Configuration` 類，令該類入面嘅 `@Value`/`@Autowired` 喺 BFPP 階段處理唔到（Spring 會 log 警告）。
- **BPP 自己都係 Bean，會好早被創建**；佢依賴嘅 Bean 會被提前創建，可能錯過其他 BPP 處理。
- `SmartInitializingSingleton.afterSingletonsInstantiated()`：所有單例創建完先回調，比 `@PostConstruct` 晚、比 `ApplicationReadyEvent` 早。


---

## 深入（2026-12-07）：初始化時機、`this` 逃逸、銷毀範圍

### 面試問題

`@PostConstruct`、`InitializingBean.afterPropertiesSet`、自訂 `init-method` 同 AOP 代理邊個先邊個後？如果喺初始化裡把 `this` 註冊到靜態表，或者喺建構子就去 Redis 拉數，會有咩問題？`@PreDestroy` 係咪所有 Bean 都會被叫到？

### 答法

- **三個初始化回調都喺包代理之前**：屬性注入同 Aware 做完 → `postProcessBeforeInitialization` → **`@PostConstruct` → `afterPropertiesSet` → `init-method`** → `postProcessAfterInitialization`（`@Transactional`／`@Async` 等 AOP 代理通常呢步先包）。佢哋跑喺**原始對象**上，呢時仲未係你最終用嘅代理。
- **唔好喺建構子做業務**：用 field／setter 注入時，構造當下依賴仲係 `null`。就算改構造器注入，別的 Bean 都可能未初始化完。建構子打 Redis／DB，或 `applicationContext.getBean(...)`，好易 NPE、讀到半成品，或者觸發循環依賴嘅 early reference。
- **`this` 逃逸**：喺 `@PostConstruct`／`afterPropertiesSet` 裡 `FeeRegistry.register(this)`，登記嘅係原始 Bean。之後從靜態表取出嚟調帶 `@Transactional`／`@Async` 嘅方法，等同自調用，注解失效。把 `this` 在初始化期間交給其他已存在組件，一樣會洩漏未代理（或只係 early reference）嘅實例。
- **預熱要等就緒同代理**：`@PostConstruct` 調 `this.reload()`（就算方法標咗 `@Transactional`）唔經代理，事務不開。預熱放到 `ApplicationRunner`／`@EventListener(ApplicationReadyEvent.class)`，並經**另一個 Bean** 或 `TransactionTemplate` 呼叫。
- **銷毀唔係人人有份**：`@PreDestroy`／`DisposableBean.destroy`／`destroy-method` 只保證**容器管理嘅 singleton** 喺 context 關閉時被叫，而且進程要真係收到 SIGTERM、優雅停機時間要夠。**prototype** 一創建完，容器就唔再管生命週期，`@PreDestroy` 預設唔會跑，連線／線程要調用方自己關。SIGKILL 會跳過全部銷毀回調。

### 常見追問／陷阱

- 日誌有 `is not eligible for getting processed by all BeanPostProcessors`：通常係 BFPP／BPP 過早依賴業務 Bean，該 Bean 被提前創建，錯過部分 BPP（包括事務代理）。BFPP 嘅 `@Bean` 方法要 `static`。
- 以為 `@PostConstruct`／`afterPropertiesSet` 已經係「完整成品」——代理仲未包。
- 唔好把「Bean 已創建」當成「應用已 Ready」：預熱、探針、放流量仍然要對齊啟動流程。
