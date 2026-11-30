# Introduction

In a multithreaded environment, ensuring that shared resources are accessed safely is critical. But not every synchronization mechanism is designed to handle real-world constraints effectively. When it comes to designing scalable and responsive systems, certain limitations begin to surface.

## Problem Statement

Let's consider a real-world scenario from BookMyShow. Suppose a user begins booking a movie ticket, and this booking operation runs inside a thread. However, midway through the booking process, the user goes idle - maybe they switch tabs or walk away from the screen.

If the operation continues while holding a monitor acquired using Java's `synchronized` keyword, other threads trying to access the same seat must wait until the owning thread leaves the synchronized section. If the critical section contains long-running or idle work, this can become a serious bottleneck.

In a real application, a lock should normally protect only the short operation that checks and updates the shared seat state. It should not be held while waiting for user input, network calls, or payment processing.

### Why Not Just Rely on synchronized?

- **No timeout support:** A thread cannot specify how long it is willing to wait to enter a synchronized block.
- **No non-blocking acquisition:** There is no monitor equivalent of `tryLock()`.
- **Not interruptible:** A thread waiting to enter a synchronized block cannot be interrupted.
- **No fairness guarantee:** Some threads may wait longer than others.

The `synchronized` keyword remains suitable for many short and straightforward critical sections. When an application needs timed, interruptible, non-blocking, or optionally fair lock acquisition, `ReentrantLock` provides more control.

Before we explore it, we first need to understand the difference between a Lock and a Mutex.

**Reference to the subsections:**
- [Lock vs Mutex](../9.locks-and-synchronization-mechanism/Lock_Vs_Mutex.md)
- [ReentrantLock](../9.locks-and-synchronization-mechanism/ReentrantLock.md)