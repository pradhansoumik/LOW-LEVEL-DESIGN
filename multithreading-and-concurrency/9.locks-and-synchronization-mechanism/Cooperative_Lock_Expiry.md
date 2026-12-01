## Cooperative Lock Expiry: Signalling the Owner to Release

A `ReentrantLock` cannot be forcibly released by a scheduler thread. Only the thread that acquired the lock may call `unlock()`.

For example, suppose an idle user owns the lock and a scheduled task runs after three seconds. The scheduled task runs on the scheduler's own thread, not on the idle user's thread. Consequently:

- `lock.isHeldByCurrentThread()` returns `false` inside the scheduler task.
- Calling `lock.unlock()` from the scheduler throws `IllegalMonitorStateException`.
- Updating a separate boolean flag does not change the actual ownership state of the lock.

The safe approach is cooperative cancellation. The scheduler signals or interrupts the owning thread. The owner observes that request, stops its work, and releases the lock from its own `finally` block.

The following example uses interruption because `Thread.sleep()` is interruptible. The scheduler interrupts the idle owner after three seconds. The scheduler never calls `unlock()`.

```java
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class CooperativeTimedLock {
    private final ReentrantLock lock = new ReentrantLock();

    private final ScheduledExecutorService scheduler =
            Executors.newSingleThreadScheduledExecutor();

    public boolean tryLock() {
        return lock.tryLock();
    }

    public ScheduledFuture<?> scheduleCancellation(
            Thread owner,
            long timeoutMillis
    ) {
        return scheduler.schedule(() -> {
            System.out.println(
                    "Timeout reached - interrupting the owner."
            );

            // This is only a cancellation request.
            // The scheduler does not unlock the ReentrantLock.
            owner.interrupt();
        }, timeoutMillis, TimeUnit.MILLISECONDS);
    }

    public void unlockByOwner() {
        if (!lock.isHeldByCurrentThread()) {
            throw new IllegalMonitorStateException(
                    "Only the owning thread may unlock."
            );
        }

        lock.unlock();

        System.out.println(
                "Lock released by " +
                Thread.currentThread().getName()
        );
    }

    public void shutdown() {
        scheduler.shutdownNow();
    }
}

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        CooperativeTimedLock timedLock =
                new CooperativeTimedLock();

        Thread idleUser = new Thread(() -> {
            if (!timedLock.tryLock()) {
                System.out.println(
                        "IdleUser could not acquire the lock."
                );
                return;
            }

            ScheduledFuture<?> timeoutTask =
                    timedLock.scheduleCancellation(
                            Thread.currentThread(),
                            3000
                    );

            try {
                System.out.println(
                        "IdleUser acquired the lock and is now idle."
                );

                // Simulates interruptible work lasting 5 seconds.
                Thread.sleep(5000);

                System.out.println(
                        "IdleUser completed before the timeout."
                );
            } catch (InterruptedException e) {
                System.out.println(
                        "IdleUser observed the timeout request."
                );

                // Restore the interrupt status after handling it.
                Thread.currentThread().interrupt();
            } finally {
                // Prevent a pending timeout from affecting later work.
                timeoutTask.cancel(false);

                // Executed by IdleUser, the actual lock owner.
                timedLock.unlockByOwner();
            }
        }, "IdleUser");

        Thread activeUser = new Thread(() -> {
            try {
                Thread.sleep(1000);

                while (!timedLock.tryLock()) {
                    System.out.println(
                            "ActiveUser still waiting..."
                    );
                    Thread.sleep(1000);
                }

                try {
                    System.out.println(
                            "ActiveUser acquired the lock and booked!"
                    );
                } finally {
                    // Executed by ActiveUser, which owns the lock here.
                    timedLock.unlockByOwner();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "ActiveUser");

        idleUser.start();
        activeUser.start();

        idleUser.join();
        activeUser.join();

        timedLock.shutdown();
    }
}
```

### Key Methods Used

- `lock.tryLock()` - attempts to acquire the lock immediately. It returns `true` if successful and `false` otherwise.
- `owner.interrupt()` - sends a cooperative cancellation request to the owning thread. It does not release the lock.
- `lock.isHeldByCurrentThread()` - checks whether the thread executing the method currently owns the lock.
- `lock.unlock()` - releases the lock and may only be called by the owning thread.
- `ScheduledFuture.cancel(false)` - cancels a pending timeout task without interrupting the scheduler thread if the owner finishes normally.

### Key Takeaways

- **No forced expiry:** A scheduler thread cannot forcibly release a `ReentrantLock` owned by another thread.
- **Interruption is a request:** Calling `interrupt()` does not automatically terminate a thread or release its locks.
- **The owner must cooperate:** The owning thread must respond to interruption, leave the critical section, and execute `unlock()` in its `finally` block.
- **Actual release matters:** Other threads can acquire the lock only after the owner calls `unlock()`, not merely when the timeout is reached.
- **Interruption has limitations:** If the owner performs non-interruptible work or ignores interruption, it may continue holding the lock.
- **Avoid unrelated state flags:** A separate `isLocked` flag can become inconsistent with the real state of the `ReentrantLock`.

**Reference to the Next Note:**
- [Using tryLock(timeout, unit)](../9.locks-and-synchronization-mechanism/Timed_Wait_with_an_Escape_Hatch.md)