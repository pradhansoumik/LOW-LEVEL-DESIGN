# volatile Keyword

The volatile keyword in Java is used to ensure visibility, not atomicity. It tells the JVM that a variable's value may be updated by multiple threads and that every read or write should go directly to and from main memory, rather than being cached in a thread’s local memory (CPU cache).

## What it Guarantees

### 1. Visibility

Any update made to a volatile variable by one thread becomes immediately visible to all other threads.

- **Without volatile:** One thread might keep reading an old value from its local cache.
- **With volatile:** All threads will always see the latest value in memory.

```java
class SharedData {
    volatile boolean flag = false;

    public void writer() {
        flag = true;
    }

    public void reader() {
        if (flag) {
            // guaranteed to see true if another thread wrote it
        }
    }
}
```

### 2. No Caching

A volatile variable is always read from and written to main memory. This ensures there’s no outdated copy sitting in a CPU register or thread-local cache.

### 3. Not Atomic

Even though volatile ensures visibility, it does not make operations atomic. For example, the following is not thread-safe even if `count` is declared as volatile:

```java
class Counter {
    volatile int count = 0;

    public void increment() {
        count++; // Still unsafe!
    }
}
```

This is because `count++` involves three steps (read, modify, write), and volatile cannot stop two threads from performing these steps simultaneously, leading to race conditions.

### When to Use volatile

volatile is best suited for scenarios where:

- One thread writes to a variable, and others only read it.
- There’s no need for atomic operations, just fresh visibility.

For example: flags, status checks, or configuration values that might change during runtime.

### Comparison Table: volatile vs synchronized

| Feature | volatile | synchronized |
|---|---|---|
| Visibility | Ensures latest value is visible | Ensures visibility |
| Atomicity | Not guaranteed | Guaranteed for synchronized blocks |
| Lock Overhead | No locking, low cost | Involves locking, more overhead |
| Use Case | Simple flags, config variables | Shared counters, critical sections |
| Blocking | Non-blocking | Can block other threads |


