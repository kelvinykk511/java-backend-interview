# AQS（AbstractQueuedSynchronizer）

## 面試問題

`ReentrantLock`、`Semaphore`、`CountDownLatch` 底層都是 AQS，AQS 到底做了什麼？公平鎖和非公平鎖差在哪？

## 答法

**一句話**：AQS = 一個 `volatile int state` + 一條 CLH 變體的**雙向等待隊列**；子類只定義「state 怎麼算搶到」，排隊、掛起、喚醒交給 AQS。

**三件套**

- **state**：用 CAS 改。`ReentrantLock` 用它記重入次數；`Semaphore` 記剩餘許可；`CountDownLatch` 記剩餘計數。
- **隊列**：搶不到的線程包成 Node 入隊尾（CAS 接尾），然後 `LockSupport.park()` 掛起。
- **喚醒**：釋放時改 state，再 `unpark` 隊頭的下一個節點，它醒來**再嘗試一次** CAS。

**獨佔 vs 共享**

- 獨佔（`tryAcquire/tryRelease`）：`ReentrantLock`。
- 共享（`tryAcquireShared/tryReleaseShared`）：`Semaphore`、`CountDownLatch`、讀鎖；釋放會向後**傳播**喚醒。

**公平 vs 非公平（ReentrantLock 預設非公平）**

- 非公平：新來的線程先直接 CAS 搶一次，搶到就插隊。好處：少一次 park/unpark 上下文切換，吞吐高。代價：隊列裡的可能餓。
- 公平：先看 `hasQueuedPredecessors()`，有人排隊就乖乖排。順序好、吞吐低。

**Condition**

- `lock.newCondition()` 是另一條**條件隊列**；`await()` 釋放鎖進條件隊列，`signal()` 把節點搬回同步隊列再搶鎖。比 `wait/notify` 好在可以多個條件分開喚醒（例如「非空」「非滿」兩個隊列）。

## 常見追問 / 陷阱

「`synchronized` 和 AQS 鎖都會阻塞，差在哪？」

→ `synchronized` 是 JVM 內建 monitor（有鎖升級），自動釋放；AQS 鎖是 Java 代碼 + CAS + park，**可中斷（`lockInterruptibly`）、可超時（`tryLock(timeout)`）、可公平、多 Condition**，但必須 `finally { unlock(); }`。陷阱：`unlock` 漏寫或寫錯位置 → 鎖永遠不釋放，jstack 看到一堆 `WAITING (parking)` 在 `AbstractQueuedSynchronizer`。

## 小練習

撮合前的風控檢查用了公平 `ReentrantLock`，壓測吞吐只有非公平的一半——為什麼？如果業務要求「不能讓某個帳戶的請求一直搶不到」，除了公平鎖還有什麼做法（提示：按帳戶分片串行化）？


---

## 深入（2026-12-15）：tryLock 超時、可中斷獲取、非持有者 unlock、Condition 丟失喚醒

### 面試問題

提現審批用非公平 `ReentrantLock`。排喺隊列前面嘅請求用 `tryLock(200, MILLISECONDS)`，經常超時失敗，但後到嘅請求反而成功。停機時對等鎖線程發中斷，用 `lock()` 等嘅線程冇反應。有段代碼喺異常分支由另一條線程調 `unlock()`，拋 `IllegalMonitorStateException`。另外用 `Condition` 做「餘額足夠先繼續」，有時線程永遠醒唔返。點解？

### 答法

- **非公平 + 超時**：`tryLock(timeout)` 喺非公平鎖上會先直接 CAS 搶一次，唔理前面有冇人排隊；搶唔到先入隊等待。持鎖者釋放後，新到嘅線程可以喺被喚醒嘅排隊者真正執行之前插隊 → 排隊者等到超時。需要按到達次序就用公平鎖（`new ReentrantLock(true)`），代價係吞吐下降。
- **`lock()` 唔響應中斷**：等鎖期間收到中斷唔會拋異常，只會記低，攞到鎖之後先設返中斷標誌。要等鎖途中可以被取消，用 `lockInterruptibly()`。
- **unlock 只能由持有者調**：`ReentrantLock` 會檢查當前線程係咪 owner，唔係就拋 `IllegalMonitorStateException`。重入幾次就要 unlock 幾次。
- **一定要 `finally` 釋放**：`lock()` 寫喺 `try` 之前，`unlock()` 寫喺 `finally`；如果 `lock()` 放喺 `try` 入面，攞鎖失敗都會執行 unlock。`tryLock` 返回 false 時唔好 unlock。
- **Condition 丟失喚醒**：
  - `await()` 前一定要喺持鎖狀態下**用循環檢查條件**：`while (!ready) cond.await();`，唔好用 `if`。原因：虛假喚醒、被喚醒後重新搶鎖期間條件又被改。
  - 如果先檢查、未 await 之前另一線程已經 `signal()`，而條件冇記錄狀態，就會永遠等。條件要用共享狀態表示，signal 只係通知。
  - `signal()` 都要持有同一把鎖。

### 常見追問／陷阱

- **公平鎖解決唔到持鎖時間長**：臨界區入面做遠程調用或慢 SQL，就算公平，後面都會等。縮短臨界區先係根本。
- **`tryLock()` 無參數**：就算係公平鎖都會直接嘗試插隊；要尊重公平次序就要用帶時間嘅版本。
- **排查**：jstack 見到大量 `WAITING (parking)` 喺 `AbstractQueuedSynchronizer`，配合 `locked ownable synchronizers` 搵邊條線程持有鎖。
