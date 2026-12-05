# Spring @Transactional 失效場景

## 面試問題

「`@Transactional` 有咩情況會唔生效或者唔 rollback？」

## 根本原因

Spring 事務靠 **AOP 代理** + 綁定喺 **ThreadLocal** 嘅 connection。繞過代理、換咗線程、或者例外冇傳到代理，都會失效。

## 答法（按「代理 → 異常 → 配置」三類講）

### A. 冇經過代理（事務根本冇開）
1. **同類自調用**：`this.methodB()` 唔經 Spring 代理 → B 上嘅 `@Transactional` 無效。解法：抽到另一個 Bean；注入自己（`@Lazy self`）；或 `AopContext.currentProxy()`（要 `exposeProxy=true`）。
2. **方法可見性 / 修飾**：`private` 一定失效；Spring 6.0 之前非 public 都唔生效（6.0 起 class-based 代理支援 protected / package-private）；`final` / `static` 方法 CGLIB 覆寫唔到。
3. **個類唔係 Spring Bean**：自己 `new` 出嚟嘅對象冇代理。

### B. 異常冇傳到代理（代理以為成功）
4. **異常俾自己 `try-catch` 食咗**，冇再拋出 → 照 commit。要 rethrow，或 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。
5. **拋 checked exception**（例如 `IOException`）：默認只對 `RuntimeException` / `Error` 回滾 → 要 `rollbackFor = Exception.class`。
6. **多線程 / `@Async`**：新線程拎唔到原本 ThreadLocal 嘅 connection，子線程嘅 SQL 唔喺同一個事務；子線程出錯父事務唔會 rollback。

### C. 配置或傳播設錯
7. **傳播行為設錯**：`NOT_SUPPORTED` / `NEVER` / `SUPPORTS`（冇外層時）根本冇事務；`REQUIRES_NEW` 開新事務，外層 rollback 唔會帶埋佢。
8. **多數據源用錯 TransactionManager**：事務開喺 A 庫，SQL 打去 B 庫；或者冇配置事務管理器。
9. **存儲引擎唔支持事務**（MyISAM）。

## 一句總結

> 繞過代理、例外冇傳出去、換咗線程，三類原因涵蓋大部分失效。

## 常見追問 / 陷阱

- **內層 `REQUIRED` 拋 RuntimeException，外層 catch 住繼續行**：內層已經將共享事務標記 rollback-only，外層 commit 時拋 **`UnexpectedRollbackException`**（*Transaction silently rolled back because it has been marked as rollback-only*）。想內層失敗唔影響外層，用 **`REQUIRES_NEW`** 或 **`NESTED`**（savepoint）。
- **長事務**：`@Transactional` 入面做 RPC / HTTP 調用，鎖同 DB connection 揸住好耐，拖垮連接池。遠程調用移出事務。
- **事務內發 MQ**：消息喺 commit 之前發出 → 下游可能查唔到資料（未 commit），或者事務 rollback 咗但消息已發。用 `@TransactionalEventListener(phase = AFTER_COMMIT)` / `TransactionSynchronization.afterCommit` 喺 commit 後發；要唔丟就用 [Transactional Outbox](../distributed/transactional-outbox.md)。

相關：[transactional-propagation-rollback](transactional-propagation-rollback.md)、[tx-propagation-scenarios](tx-propagation-scenarios.md)、[aop-jdk-cglib-proxy](aop-jdk-cglib-proxy.md)

---

## 深入：自調用 REQUIRES_NEW、checked 業務異常、同 @Async 疊加（2026-12-05 warm-up）

**面試題**：外層方法冇 `@Transactional`，用 `this.freeze()` 調一個標咗 `REQUIRES_NEW` 嘅方法，再調 `insertOrder()`；插入拋自訂 `BizException extends Exception`，外層 catch 住回錯誤碼。凍結仲會唔會回滾？`@Async` 同 `@Transactional` 標同一個方法會點？

### 自調用：REQUIRES_NEW 一樣開唔到

- `REQUIRES_NEW` 同樣靠代理攔截。`this.freeze()` **唔經代理**，註解完全無效：唔會掛起外層、亦唔會新開事務。freeze 同後面嘅 insert 要嘛都冇事務，要嘛（若外層有事務）喺同一個事務。
- 面試常挖：同事以為「我已經標咗 REQUIRES_NEW，內層失敗唔應影響凍結」。自調用之下呢句唔成立。
- 解法仍然係抽 Bean／注入 `@Lazy self`／`AopContext.currentProxy()`。

### checked 業務異常：事務開咗都會 commit

- 默認 `rollbackFor` 只包括 `RuntimeException` 同 `Error`。
- `BizException extends Exception`（checked）從 `@Transactional` 方法拋出，代理會當成功並 **commit**。
- 若 freeze 真係開咗獨立事務並已提交，外層再 catch 都 **回滾唔到** 已提交嘅凍結——呢個係傳播語義，唔單止係異常類型。
- 業務異常要嘛改成 `RuntimeException`，要嘛顯式 `rollbackFor = Exception.class`（或該業務例外類）。catch 住唔再拋，一樣會 commit，要 `setRollbackOnly()`。

### `@Async` 同 `@Transactional` 疊加

- 兩個都係 AOP。`@Async` 會把實際方法丟去另一條線程執行。
- 呼叫線程上可能只提交咗「排程任務」，**真正 SQL 喺異步線程**；切面順序／代理唔對時，會出現：呼叫方以為事務已開始、子線程其實各自開或不開事務，異常亦傳唔返外層。
- 實務：**唔好標喺同一個方法**。先把事務做完（或用 afterCommit），再顯式提交到異步池做通知。通知自己若要寫庫，用獨立、明確嘅事務邊界。

### `@TransactionalEventListener` 冇事務就唔著

- `phase = AFTER_COMMIT` 要依附**正在進行嘅 Spring 事務**。發事件嘅方法如果根本冇開事務（或者因為自調用而冇開），listener **會被 silently skip**，唔係拋錯。審計／通知唔見咗，先查係咪唔喺事務內 publish。
- 冇事務時要用普通 `@EventListener`，或者保證 publish 發生喺有效事務方法內。

### 其他

- `@Transactional(timeout = n)`：超時喺 Spring 側標記 rollback，DB 上已發出嘅慢 SQL **唔一定即時取消**（視驅動／`Statement.setQueryTimeout`）。
- 長事務入面做 RPC／發 Kafka：仍然係經典錯法，見上文。

**面試一句話**：先問「經唔經代理、例外出唔出到代理、係咪同一條線程」；`REQUIRES_NEW` 同 `rollbackFor` 都救唔到自調用同被吞掉嘅 checked exception。

### 追問／陷阱

- 「內層寫咗 REQUIRES_NEW，外層失敗凍結會唔會留低？」→ 先確認有冇經代理；經代理且已提交先至留低。
- 「我 catch 咗業務例外回錯誤碼，做咗回滾未？」→ 默認冇；checked 仲可能已經 commit。
- 「通知方法又 `@Async` 又 `@Transactional`，外層 rollback 通知會唔會一齊回？」→ 通常唔會，甚至唔喺同一個事務／線程。
