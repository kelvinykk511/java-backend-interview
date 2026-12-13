# 線程中斷 interrupt：點樣正確停止一條線程

## 面試問題

點樣停止一條正在跑嘅 Java 線程？`interrupt()` 係咪會即刻殺死線程？

## 答法

- **`Thread.stop()` 已廢棄**：會喺任意位置拋 `ThreadDeath`、釋放所有鎖，數據可能改到一半 → 唔一致。JDK 20+ 直接拋 `UnsupportedOperationException`。
- **`interrupt()` 只係「舉手示意」**：設一個中斷標誌，線程要**自己配合**先會停。
  - 線程喺 `sleep` / `wait` / `join` / `BlockingQueue.take` / `Lock.lockInterruptibly` 等阻塞中 → 拋 `InterruptedException`，**同時清除標誌**。
  - 線程喺普通計算中 → 乜都唔會發生，要自己檢查 `Thread.currentThread().isInterrupted()`。
- **三個 API 分清楚**：
  - `t.interrupt()`：設標誌。
  - `t.isInterrupted()`：查標誌，唔清除。
  - `Thread.interrupted()`（static）：查**並清除**當前線程標誌 —— 好易誤用。
- **標準寫法**：
  ```java
  while (!Thread.currentThread().isInterrupted()) {
      try {
          Task t = queue.take();
          handle(t);
      } catch (InterruptedException e) {
          Thread.currentThread().interrupt(); // 恢復標誌
          break;                               // 收尾退出
      }
  }
  ```
- **線程池**：`shutdown()` 唔收新任務、等舊任務做完；`shutdownNow()` 對所有 worker 調 `interrupt()` 並返回未執行任務；`Future.cancel(true)` 都係靠 interrupt。任務唔配合中斷 → 停唔到。

## 常見追問 / 陷阱

- **最常見 bug：食咗 InterruptedException**：`catch (InterruptedException e) { log.warn(...); }` 之後標誌已被清除，外層 `while (!isInterrupted())` 永遠 true → `shutdownNow()` 停唔到、應用優雅停機卡住。要麼往上拋，要麼 `Thread.currentThread().interrupt()` 恢復。
- 唔好用 `Thread.interrupted()` 做循環條件判斷再唔處理，會偷偷清咗標誌。
- `synchronized` 等鎖**唔響應中斷**；要可中斷就用 `ReentrantLock.lockInterruptibly()`。
- 業務層亦可以用 `volatile boolean running` 做停止旗，但阻塞喺 `take()` 時睇唔到旗，通常要配 interrupt 一齊用。

## 一句話

interrupt 係協作式：設標誌 + 阻塞方法拋異常；catch 到要恢復標誌或者退出，唔好食咗佢。

---

## 補充（2026-11-02 drill）：BIO Socket read 唔響應中斷

- 傳統 `Socket.getInputStream().read()` 唔係可中斷 I/O，`interrupt()` 只設標誌，線程照卡。
- 解法：`setSoTimeout` + loop 檢查中斷標誌；停機時另一線程 `socket.close()`（read 拋 `SocketException`）；或改用 NIO `SocketChannel`（`ClosedByInterruptException`）。
- JDK 21 虛擬線程例外：阻塞喺 Socket I/O 時被 interrupt 會關 socket 拋 `SocketException`。

---

## 深入（2026-12-13）：停機時中斷、線程池 worker、鎖與阻塞 I/O

### 面試問題

服務停機時線程池 `shutdownNow()`，但有啲任務停唔到，優雅停機等到超時。點解？中斷喺 `synchronized`、阻塞 I/O、線程池入面分別有咩限制？

### 答法

- **中斷係協作式**：`shutdownNow()` 只係對 worker 調 `interrupt()`，任務要自己響應。
- **食咗 InterruptedException**：catch 之後只 log，標誌已被清除。之後 `take()`／`sleep()` 唔會再因之前嘅中斷而拋，循環條件 `!isInterrupted()` 一直成立 → 停唔到。處理：往外拋，或者 `Thread.currentThread().interrupt()` 恢復標誌再退出。
- **普通計算**：唔會自動停，長循環要定期檢查 `isInterrupted()`。
- **`synchronized` 等鎖唔響應中斷**：線程會一直等。需要可中斷、可超時就用 `ReentrantLock.lockInterruptibly()`／`tryLock(timeout)`。已經持有鎖之後被中斷，唔會自動放鎖。
- **阻塞 Socket read**：傳統 BIO `read()` 唔響應中斷；用 `setSoTimeout`、由另一線程 close socket，或 NIO。
- **線程池重用 worker**：任務結束時如果中斷標誌仲喺度，下一條任務可能一開始就見到已中斷。任務退出前要決定：恢復標誌（讓池知道）或者清掉並唔再重用該語義；池本身喺任務之後會處理 worker 狀態，但業務代碼唔好依賴殘留標誌。
- **`Future.cancel(true)`**：同樣只係 interrupt 正在跑嘅任務；`cancel(false)` 唔會中斷已開始嘅任務。
- **停機時間預算**：等待上限到咗仍然唔配合嘅任務會被強制結束，寫入要靠冪等或狀態機。

### 常見追問／陷阱

- `Thread.interrupted()` 會清除標誌；`isInterrupted()` 唔會。
- `interrupt()` 唔會釋放 `synchronized` 鎖，亦唔會令等鎖嘅線程醒來。
- catch 咗 InterruptedException 又繼續循環，係停機卡住嘅常見原因。
