## Dining Philosophers Problem

The Dining Philosophers Problem is a classic concurrency problem that illustrates how deadlock can occur when multiple threads (or processes) compete for limited shared resources.

- [Dining Philosophers Image](../10.deadlocks-and-prevention-techniques/images/B.Dining_Philosophers_Image.png)

### The Scenario

Imagine five philosophers sitting around a circular dining table. Between each pair of philosophers lies a single fork, meaning there are five forks in total. Philosophers follow a routine:

1. Think for some time.
2. Get hungry.
3. Pick up the two forks (left and right).
4. Eat.
5. Put down the forks and go back to thinking.

Each philosopher needs both forks (the one on their left and right) to eat.

### The Problem

The problem arises if every philosopher picks up their left fork at the same time - they'll all be waiting for the right fork, which is held by their neighbor. Since none of them is willing to put down the left fork they already picked up, they all wait indefinitely.

This results in a deadlock, where:

- Every philosopher holds one fork.
- Everyone waits for another fork that never becomes available.
- No one eats.
- The program freezes.

### How It Demonstrates Deadlock

The dining philosophers scenario fulfills all four Coffman conditions:

- **Mutual Exclusion:** A fork can be used by only one philosopher at a time.
- **Hold and Wait:** Each philosopher holds one fork and waits for the other.
- **No Preemption:** Forks can't be forcibly taken from a neighbor.
- **Circular Wait:** Each philosopher waits for a fork held by the philosopher to their right, forming a cycle.

This elegant but simple setup clearly shows how deadlocks can occur when multiple entities compete for limited shared resources in an uncoordinated way.