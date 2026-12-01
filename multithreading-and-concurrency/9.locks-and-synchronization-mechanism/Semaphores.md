# Semaphores

## The Problem

Imagine a scenario where a premium platform like TUF+ allows access from only a limited number of devices per account. Users may try to log in from several devices simultaneously, exceeding this policy.

## Real World Analogy

Think of a token system at the entrance of a private club. The club has exactly N tokens. Anyone who wishes to enter must take one token and return it when leaving. If no tokens remain, a new visitor must wait or leave. This ensures that no more than N people enter simultaneously.

## The Solution

A Java `Semaphore` maintains a number of permits. A thread acquires a permit before proceeding and releases it after completing its task. If no permit is available, the thread can wait, perform a timed wait, or fail immediately.

Unlike `ReentrantLock`, a semaphore does not track which thread owns a permit. One thread may therefore release a permit acquired by another thread. This can support cross-thread signalling, but every successful acquisition must still be matched by exactly one release.

## Code

```java
import java.util.concurrent.Semaphore;

class TUFPlusAccount {
    private final Semaphore deviceSlots;

    public TUFPlusAccount(int maxDevices) {
        this.deviceSlots = new Semaphore(maxDevices);
    }

    public boolean login(String user) {
        System.out.println(user + " trying to log in...");

        if (deviceSlots.tryAcquire()) {
            System.out.println(
                    user + " successfully logged in."
            );
            return true;
        }

        System.out.println(
                user + " denied login - too many devices."
        );
        return false;
    }

    public void logout(String user) {
        System.out.println(user + " logging out.");
        deviceSlots.release();
    }
}

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        TUFPlusAccount account =
                new TUFPlusAccount(2);

        Thread user1 = new Thread(
                () -> trySession(account, "User-A")
        );

        Thread user2 = new Thread(
                () -> trySession(account, "User-B")
        );

        Thread user3 = new Thread(
                () -> trySession(account, "User-C")
        );

        user1.start();
        user2.start();

        Thread.sleep(100);
        user3.start();

        user1.join();
        user2.join();
        user3.join();
    }

    private static void trySession(
            TUFPlusAccount account,
            String user
    ) {
        if (!account.login(user)) {
            return;
        }

        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            // Release only after a successful login.
            account.logout(user);
        }
    }
}
```

## Key Semaphore Methods

- `tryAcquire()` - Attempts to acquire a permit immediately and returns `true` or `false`.
- `tryAcquire(timeout, unit)` - Waits for a permit for a limited duration.
- `acquire()` - Waits until a permit is available or the thread is interrupted.
- `release()` - Returns a permit. A semaphore does not require the releasing thread to be the thread that acquired it.

## Key Takeaways

- **Fixed-size gate:** Only N simultaneous sessions are allowed.
- **Fairness option:** `new Semaphore(n, true)` enables a fairer queued acquisition policy.
- **Blocking and non-blocking methods:** Choose `acquire()`, `tryAcquire()`, or timed `tryAcquire()` according to the required behavior.
- **No ownership:** Any thread may call `release()`, making semaphores useful for cross-thread signalling and resource pools.
- **Balance acquisitions and releases:** A missing release leaks a permit, while an extra release incorrectly increases the available permit count.

## Use Cases

- Database Connection Pools
- Limiting Concurrent API Requests
- Parking Lot Capacity
- Concurrent Task Execution

These scenarios require precise concurrency limits, which semaphores handle better than basic exclusive locks.

## Comparing Monitors, Reentrant Locks, and Semaphores

The following table compares three core concurrency tools in Java:

| Feature | Monitor (`synchronized`) | ReentrantLock | Semaphore |
|---|---|---|---|
| Type | Intrinsic monitor | Explicit Lock API | Permit-based access |
| Concurrency Limit | One owning thread | One owning thread | Up to N permits |
| Reentrant | Yes | Yes | Not ownership-based |
| Immediate Acquisition Attempt | No | Yes, with `tryLock()` | Yes, with `tryAcquire()` |
| Timed Acquisition | No | Yes, with timed `tryLock()` | Yes, with timed `tryAcquire()` |
| Wait/Notify Mechanism | `wait()` / `notify()` | `Condition.await()` / `signal()` | Permit availability |
| Ownership Semantics | Thread-bound | Thread-bound | No thread ownership |
| Can Another Thread Release It? | No | No | Yes |
| Best Use Case | Simple mutual exclusion | Flexible exclusive locking | Limiting concurrent access |
| Example Use Case | Protecting a shared counter | Ticket booking with timed acquisition | Database connection pool |

This comparison helps clarify when to use each mechanism:

- Use monitors for straightforward mutual exclusion and thread coordination.
- Use `ReentrantLock` when you need timed acquisition, interruptible waiting, optional fairness, or multiple condition variables.
- Use `Semaphore` when you need to control the number of concurrent operations or intentionally support cross-thread permit release.

Each primitive is powerful when used in the right scenario. Understanding their ownership rules is essential for safe and scalable concurrent code.

## Conclusion

Monitors, reentrant locks, read-write locks, and semaphores all support safe coordination in concurrent programs, but they do not have identical ownership rules.

A `ReentrantLock` cannot be forcibly released by a timeout or scheduler thread. Timed `tryLock()` limits how long a waiting thread waits to acquire the lock; it does not expire a lock already held by another thread. When a running operation must stop after a deadline, the owner must cooperate by responding to interruption or another cancellation signal and then releasing the lock from its own `finally` block.

A semaphore is different because it manages permits rather than thread ownership. This allows cross-thread release, but acquisitions and releases must still be balanced carefully.

Synchronization is infrastructure. It prevents threads from corrupting shared state, preserves consistency, and allows concurrent systems to remain reliable as they scale.