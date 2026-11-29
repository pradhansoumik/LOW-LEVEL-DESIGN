## Synchronized Keyword

### Why We Need It

We just saw how two threads can clash over the same data. To stop that clash, Java offers the synchronized keyword - a built-in way to let only one thread touch a critical section at a time.

### How it Fixes Race Condition

When a thread enters a synchronized region, it grabs a monitor lock tied to an object (or the class itself).

- If the lock is available: the thread enters and safely runs the code inside.
- If the lock is already held by another thread: the thread waits (is blocked) until the lock is released.

This way, only one thread at a time can execute the synchronized part, which avoids conflicts and ensures thread safety.

Let us now understand the two common forms of using the synchronized keyword.

### 1. Synchronized Method

```java
class SafeCounter {
    private int count = 0;

    // Entire method is protected by the instance’s monitor lock
    public synchronized void increment() {
        count++;          // atomic under the lock
    }

    public synchronized int getCount() {
        return count;
    }
}
```

- The method implicitly locks on `this` (the current object).
- Only one thread can run `increment()` (or any other synchronized method of the same object) at a time.

### Drawback

Sometimes, using the synchronized keyword on an entire method can be too restrictive, especially when only a small part of the method actually deals with shared data.

In such cases, it’s better to use a synchronized block to limit locking to just the critical section, improving both performance and flexibility.

### 2. Synchronized Block

```java
class SafeCounter {
    private final Object lock = new Object();
    private int count = 0;

    public void increment() {
        // Lock only the code that truly needs protection
        synchronized (lock) {
            count++;
        }
    }

    public int getCount() {
        // No lock needed for simple read, or use block if strict consistency required
        return count;
    }
}
```

- You pick the exact section to lock, improving performance.
- To do this, you use a separate object (often named lock) just for synchronization. This object can be any normal Java object - commonly created once and reused inside the class to keep things organized and safe.

Using a synchronized block allows you to define exactly which part of the code should be protected, instead of locking the entire method.

This gives you the ability to place synchronization only around the shared resource, reducing unnecessary blocking and making your code more efficient and maintainable in the long run.

---

## Monitor Locks

At the core of synchronization in Java lies the concept of Monitor Locks, which manage access by allowing only one thread to execute a synchronized section at any given time. Let’s take a closer look at how Monitor Locks work through the given key points.

### Key Points

- One lock per object (plus one per Class for static sync).
- Re-entrant: The same thread can enter the lock multiple times without deadlocking itself.
- Queueing: If a lock is taken, other threads wait (block) until it’s released.
- **Scope Matters:**
  - Synchronized instance method → lock on `this`.
  - Synchronized static method → lock on the `Class` object.
  - `synchronized (obj)` block → lock on `obj`.

### Drawback

Using monitor locks via synchronized removes data races, but over-locking can **slow your app** or **cause deadlocks** if locks are acquired in inconsistent order.

While monitor locks help manage exclusive access, they also introduce overhead by forcing threads to wait, especially when only visibility of changes - not atomicity - is needed.

In such cases, where synchronization might be too heavy, Java provides a lighter option: the volatile keyword.

