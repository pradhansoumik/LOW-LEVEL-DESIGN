# Atomic Variables

Java provides a set of classes under the `java.util.concurrent.atomic` package, designed to handle common types like integers and booleans in a thread-safe, high-performance way - without using locks.

**Real-Life Analogy: Social Media Likes**

Think of a "Like" counter on a popular Instagram post. Millions of users can tap the Like button at the same time. The system needs to safely update the like count without missing any, and it must do this without slowing everyone down with locks.

Atomic variables work the same way - offering safe, fast updates even under heavy traffic.

### Common Atomic Classes

- `AtomicInteger`: for atomic operations on integers
- `AtomicBoolean`: for managing flags safely

There are also `AtomicLong`, `AtomicReference`, etc., for more advanced use cases.

### How Atomic Variables Work

All atomic classes use a technique called **Compare-And-Swap (CAS)** at the hardware level. This is what makes them lock-free and highly performant.

## CAS Concept

CAS stands for Compare-And-Swap. It is a low-level CPU/hardware instruction that checks if a memory location holds an expected value, and if so, swaps it with a new value - all in one atomic step. Here's how it works in simple terms:

> “If the current value is what I expect it to be, update it with a new value. Otherwise, try again.”

This way, threads don't block each other - they simply keep retrying until they succeed, avoiding race conditions without using locks.

#### Example: Using AtomicInteger and compareAndSet

```java
import java.util.concurrent.atomic.AtomicInteger;

class PurchaseAtomicCounter {

    // A thread-safe integer backed by hardware-level CAS
    private final AtomicInteger likes = new AtomicInteger(0);

    // Atomically add 1 to the like counter
    public void incrementLikes() {
        int prev, next;
        do {

            // Step 1 – read the current value.
            //          (May be outdated if another thread wins the race.)
            prev = likes.get();

            // Step 2 – compute the desired next value.
            next = prev + 1;

            // Step 3 – attempt to swap:
            /*          “If current value is still ‘prev’, set it to ‘next’.”
             *          Returns true on success, false if another thread
             *          already changed the value (retry needed).
             */
        } while (!likes.compareAndSet(prev, next));
    }

    // Read-only accessor
    public int getCount() {
        return likes.get();
    }
}
```

### Why AtomicInteger?

- Holds a single `int` that can be updated without locks.
- Internally uses the CPU’s Compare-And-Swap (CAS) instruction, giving high throughput under moderate contention.

### What is compareAndSet(old, new)?

- Compare the variable’s current value to `old`.
- If equal, swap in `new` atomically and return `true`.
- If not, do nothing and return `false` (someone else changed it first).

## How the Loop Works

The table below assumes both threads (U1 and U2) are trying to increment the same atomic counter simultaneously. The operations are broken down step by step to show how `compareAndSet()` ensures safe updates using Compare-And-Swap (CAS) internally.

| Iteration Step   | Thread U1 Value Flow | Thread U2 Value Flow | Outcome |
|------------------|---|---|---|
| `prev = get()`   | reads 10 | reads 10 | both see same start |
| `next = prev + 1` | computes 11 | computes 11 | both want 11 |
| `compareAndSet()` | U1 succeeds (10 → 11) | U2 fails (value now 11) | U1 wins |
| `Retry loop`       | exits | retries with new `prev=11`, `next=12` | eventually U2 sets 12 |

#### Compare-And-Set vs Compare-And-Swap

They refer to the same underlying concept, but in different contexts:

| Term | Meaning |
|---|---|
| Compare-And-Swap (CAS) | A low-level CPU/hardware instruction that checks if a memory location holds an expected value, and if so, swaps it with a new value - all in one atomic step. |
| Compare-And-Set | A Java-level method (like `AtomicInteger.compareAndSet()`) that uses the hardware CAS under the hood to implement safe, lock-free updates. |

### Pros

- High performance: No locking or blocking
- Simple API: Methods like `get()`, `set()`, `incrementAndGet()`, `compareAndSet()`

### Cons

- May fail under high contention (many threads retrying at once)
- Only works well for single variables (not ideal for compound or group updates)

---

## Synchronized vs Volatile vs Atomic Variables

Different concurrency tools serve different purposes. Here’s a quick comparison of synchronized, volatile, and AtomicInteger to understand when and why each one should be used.

| Feature | synchronized | volatile | AtomicInteger |
|---|---|---|---|
| Guarantees Atomicity | ✅ | ❌ | ✅ |
| Guarantees Visibility | ✅ | ✅ | ✅ |
| Blocking | ✅ | ❌ | ❌ |
| Performance | Lower | High | High |
| Use Case | Complex operations | One writer, many readers | Simple counters or flags |