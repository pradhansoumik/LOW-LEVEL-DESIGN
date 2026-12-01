## Using tryLock(timeout, unit): Timed Wait with an Escape Hatch

In the previous example, `lock.tryLock()` performed a one-shot attempt that either succeeded or failed immediately.

But what if a thread is willing to wait for a short duration without blocking forever? That is exactly what `tryLock(long timeout, TimeUnit unit)` provides.

### Code Demo - Ticket Booking with a 2-second timeout

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class TicketBookingTryLock {
    private int availableSeats = 1;
    private final ReentrantLock lock = new ReentrantLock();

    public void bookTicket(String user) {
        System.out.println(user + " is trying to book...");

        boolean lockAcquired = false;

        try {
            lockAcquired =
                    lock.tryLock(2, TimeUnit.SECONDS);

            if (!lockAcquired) {
                System.out.println(
                        user +
                        " could not acquire the lock. Try again later."
                );
                return;
            }

            System.out.println(user + " acquired the lock.");

            if (availableSeats > 0) {
                availableSeats--;
                System.out.println(
                        user + " successfully booked the ticket."
                );
            } else {
                System.out.println(
                        user + " could not book. No seats left."
                );
            }

            // Used only to demonstrate the timeout behavior.
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();

            System.out.println(
                    user + " was interrupted while waiting or working."
            );
        } finally {
            if (lockAcquired) {
                System.out.println(
                        user + " is releasing the lock."
                );
                lock.unlock();
            }
        }
    }
}

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        TicketBookingTryLock booking =
                new TicketBookingTryLock();

        Thread user1 = new Thread(
                () -> booking.bookTicket("User 1")
        );

        Thread user2 = new Thread(() -> {
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }

            booking.bookTicket("User 2");
        });

        user1.start();
        user2.start();

        user1.join();
        user2.join();
    }
}
```

### Understanding

- `tryLock(long timeout, TimeUnit unit)` waits up to the specified duration for the lock.
- It returns `true` if acquisition succeeds and `false` if the timeout expires.
- The method throws `InterruptedException` if the waiting thread is interrupted.
- `TimeUnit.SECONDS` expresses the timeout unit without manual conversion.

### Key Takeaways

- **Timed Wait:** `tryLock(2, TimeUnit.SECONDS)` waits for no more than two seconds.
- **Graceful Fallback:** If acquisition fails, the thread can retry, return an error, or take another path.
- **Acquisition timeout only:** This method limits how long the caller waits. It does not expire a lock already owned by another thread.
- **Safe Release:** Call `unlock()` only when `lockAcquired` is `true`.

**Reference to Next Section:**
- [Read-Write Locks](../9.locks-and-synchronization-mechanism/Read_Write_Locks.md)