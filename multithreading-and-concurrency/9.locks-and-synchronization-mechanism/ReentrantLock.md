## ReentrantLock - A More Flexible Alternative to synchronized

A thread waiting to enter a synchronized block cannot specify a timeout or perform an immediate non-blocking attempt.

This is where `ReentrantLock` provides finer and more explicit control over lock acquisition and release.

### What is ReentrantLock?

`ReentrantLock`, from `java.util.concurrent.locks`, is a mutual-exclusion lock with ownership semantics. The thread that acquires it is the only thread allowed to release it.

The same thread may acquire the lock multiple times without deadlocking itself, which is why the lock is called reentrant. Every successful acquisition must be matched by a corresponding call to `unlock()`.

### When Should You Use It?

| Use Case | Why ReentrantLock Helps |
|---|---|
| Explicit control over locking and unlocking | You can decide exactly when to acquire and release the lock, unlike `synchronized`, which is block-scoped. |
| Immediate or timed acquisition | `tryLock()` performs an immediate attempt, while `tryLock(long, TimeUnit)` waits for a limited duration. |
| Interruptible lock acquisition | `lockInterruptibly()` allows a waiting thread to respond to interruption. |
| Optional fairness | `new ReentrantLock(true)` requests a fairer first-in-first-out acquisition policy under contention. |

### Code Walk-through

Below is a simplified ticket-booking example that replaces `synchronized` with `ReentrantLock`.

```java
import java.util.concurrent.locks.ReentrantLock;

class TicketBooking {
    private int availableSeats = 1;
    private final ReentrantLock lock = new ReentrantLock();

    public void bookTicket(String user) {
        System.out.println(user + " is trying to book...");

        lock.lock();

        try {
            System.out.println(user + " acquired the lock.");

            if (availableSeats > 0) {
                availableSeats--;
                System.out.println(user + " successfully booked the ticket.");
            } else {
                System.out.println(user + " could not book. No seats left.");
            }
        } finally {
            System.out.println(user + " is releasing the lock.");
            lock.unlock();
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        TicketBooking bookingSystem = new TicketBooking();

        Thread user1 =
                new Thread(() -> bookingSystem.bookTicket("User 1"));

        Thread user2 =
                new Thread(() -> bookingSystem.bookTicket("User 2"));

        user1.start();
        user2.start();

        user1.join();
        user2.join();
    }
}
```

#### Key Points

- `lock.lock()` - blocks the calling thread until it obtains exclusive access.
- `lock.unlock()` - must be called by the owning thread.
- The call to `unlock()` belongs in a `finally` block so that the lock is released even if the critical section throws an exception.

Using `ReentrantLock` does not make an already-owned lock expire automatically. Timed methods control how long a waiting thread waits to acquire the lock; they cannot remove the lock from its current owner. Handling an idle owner therefore requires cooperative cancellation, as discussed next.

**Reference Sub-Sections:**
- [Cooperative_Lock_Expiry.md](../9.locks-and-synchronization-mechanism/Cooperative_Lock_Expiry.md)