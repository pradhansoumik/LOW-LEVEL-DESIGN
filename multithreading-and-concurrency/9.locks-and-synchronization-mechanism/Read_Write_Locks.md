## Read-Write Locks

When a data structure is read-heavy, such as stock quotes, configuration caches, or product catalogs, blocking every reader while one writer updates a value wastes parallelism.

`ReadWriteLock` provides two related locks:

- **Read lock:** Multiple threads may hold it simultaneously as long as no thread owns the write lock.
- **Write lock:** Exclusive access that blocks other readers and writers.

### Real-life Analogy

Think of a public library:

- Visitors may read books simultaneously without disturbing one another.
- When the librarian must update or re-shelve a book, the aisle is temporarily closed to both readers and other librarians.

### Code: Live Stock Price Feed

```java
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

class StockData
{
    private double price = 100.0;

    private final ReadWriteLock lock =
            new ReentrantReadWriteLock();

    public void updatePrice(double newPrice) 
    {
        lock.writeLock().lock();

        try {
            System.out.printf(
                    "%s updating price to %.2f%n",
                    Thread.currentThread().getName(),
                    newPrice
            );

            price = newPrice;
        }
        finally
        {
            lock.writeLock().unlock();
        }
    }

    public double readPrice() {
        lock.readLock().lock();

        try {
            System.out.printf(
                    "%s read price: %.2f%n",
                    Thread.currentThread().getName(),
                    price
            );

            return price;
        } finally {
            lock.readLock().unlock();
        }
    }
}
```

### Key Takeaways

- **Separate Read and Write Access:** Readers use `readLock()`, while writers use `writeLock()`.
- **Multiple Readers:** Multiple threads can read simultaneously when no writer owns the write lock.
- **Exclusive Writers:** A write lock blocks other readers and writers.
- **Thread Safety:** The locks prevent data races involving the shared price field.
- **Use Case Fit:** This pattern is useful for read-heavy systems with less frequent updates.
- **Safe Resource Handling:** The `finally` blocks guarantee that acquired locks are released.

#### Reference to the Next Section

- [Semaphores](../9.locks-and-synchronization-mechanism/Semaphores.md)