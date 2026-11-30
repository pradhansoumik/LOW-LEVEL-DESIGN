# Lock vs Mutex

| Lock | Mutex |
|---|---|
| A general synchronization mechanism used to control access to a shared resource. | A specific type of lock used to achieve mutual exclusion, allowing only one thread to access a resource at a time. |
| A lock may or may not enforce ownership depending on its implementation. In Java, both `synchronized` and `ReentrantLock` are ownership-bound. | A mutex follows ownership semantics, meaning only the thread that acquired it may release it. |
| In Java, a monitor acquired using `synchronized` is automatically released when the owning thread exits the synchronized block or method. | In Java, `ReentrantLock` behaves like a mutex because only the owning thread can call `unlock()` successfully. |
| Locks are a broader concept and can include monitors, reentrant locks, read-write locks, spin locks, and other synchronization mechanisms. | A mutex focuses on exclusive ownership: one thread enters the critical section while other threads wait. |
| **Real-life analogy:** A general access-control system, like a door lock used to protect a room. | **Real-life analogy:** A key-based room where only the person who took the key is allowed to return it. |