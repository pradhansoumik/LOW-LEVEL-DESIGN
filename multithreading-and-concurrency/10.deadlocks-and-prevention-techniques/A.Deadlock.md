# Deadlock

A deadlock is a situation that arises in multithreaded or concurrent applications when two or more threads are permanently blocked, each waiting for the other to release a resource. In this state, none of the threads can proceed, and the system essentially freezes in that part of execution. Deadlocks are one of the most notorious problems in concurrent programming, often difficult to detect and debug.

## Definition

A deadlock is a situation in multithreaded applications where two or more threads are blocked forever, each waiting for the other to release the lock.

## Real-Life Analogy: Train Deadlock

- [Train Deadlock Image](../10.deadlocks-and-prevention-techniques/images/A.Train_Deadlock_Image.png)

Imagine four trains arriving at a four-way crossing from different directions - A, B, C, and D. Each train blocks the path of the next, forming a perfect cycle where no train can move unless another backs off. But since every train is waiting for another to move first, nothing progresses. This is exactly what happens in a deadlock: a circular wait with no resolution.

## Example Code: Bank Transfers

Let's now look at a practical coding example where such a deadlock scenario can happen, especially in operations like bank transfers where multiple locks are acquired in different orders.

```java
// ──────────────────────────────────────────────────────────────
// A simple mutable account object guarded by its intrinsic lock
// ──────────────────────────────────────────────────────────────
class BankAccount {

    // Name helps us identify the account in logs
    private final String name;

    // Shared mutable state that needs protection
    private int balance;

    // Constructor – sets initial state
    public BankAccount(String name, int balance) {
        this.name = name;
        this.balance = balance;
    }

    // Read-only helper used only for logging
    public String getName() {
        return name;
    }

    // Deposit is a critical section – guard with the object’s lock
    public synchronized void deposit(int amount) {
        balance += amount;
    }

    public synchronized void withdraw(int amount) {
        balance -= amount;
    }

    public int getBalance() {
        return balance;
    }
}

class TransferTask implements Runnable {
    private final BankAccount from;
    private final BankAccount to;
    private final int amount;

    public TransferTask(BankAccount from, BankAccount to, int amount) {
        this.from = from;
        this.to = to;
        this.amount = amount;
    }

    @Override
    public void run() {
        // First lock: 'from' account
        synchronized (from) {
            System.out.println(Thread.currentThread().getName() +
                               " locked " + from.getName());

            // Artificial delay widens timing window
            try {
                Thread.sleep(100);
            } catch (InterruptedException ignored) {
            }

            // Second lock: 'to' account - may block if another thread owns it
            synchronized (to) {
                System.out.println(Thread.currentThread().getName() +
                                   " locked " + to.getName());
                from.withdraw(amount);
                to.deposit(amount);
                System.out.println("Transferred " + amount + " from " +
                                   from.getName() + " to " + to.getName());
            }
        }
    }
}

class DeadlockDemoMain {
    public static void main(String[] args) throws Exception {
        BankAccount accountA = new BankAccount("Account-A", 1000);
        BankAccount accountB = new BankAccount("Account-B", 1000);

        // T1 transfers A to B
        Thread t1 = new Thread(
                new TransferTask(accountA, accountB, 100),
                "T1"
        );

        // T2 transfers B to A (reverse order - causes deadlock)
        Thread t2 = new Thread(
                new TransferTask(accountB, accountA, 200),
                "T2"
        );

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        // This line is never reached - deadlock occurred
        System.out.println("Both threads finished execution.");
    }
}
```

## Deadlock Indicator

Note that when you try to run the code, the final statement `System.out.println("Both threads finished execution.");` is never reached.

If the program pauses indefinitely right before this line, it confirms that both threads are stuck - each holding one lock and waiting for the other. This "missing" completion message is a quick signal that a deadlock has occurred.

## Understanding: Why this was a Deadlock?

- T1 starts first and locks Account-A, then goes to sleep for 100ms.
- T2 starts during this sleep period and locks Account-B.
- After 100ms, T1 wakes up and tries to lock Account-B, but T2 is still holding it - T1 is blocked.
- T2 then tries to lock Account-A, which is still held by T1 - T2 is also blocked.
- Now both threads are waiting for each other to release a lock they'll never get - this is a classic deadlock.

## Four Necessary Conditions for Deadlocks

For a deadlock to occur, four specific conditions must hold simultaneously. If even one of them is broken, the system can avoid deadlock. These four conditions are known as Coffman Conditions, and here's how they apply to our train analogy:

### 1. Mutual Exclusion

- Only one thread can hold a particular resource at a time.
- **Example:** Each train occupies a unique portion of the track that others cannot use at the same time.

### 2. Hold and Wait

- A thread holds one resource and waits to acquire another.
- **Example:** Train 1 holds track A and waits for track B, while Train 2 holds track B and waits for track C, and so on.

### 3. No Preemption

- A resource cannot be forcibly taken away, and it must be released voluntarily.
- **Example:** No train is pushed back or removed from its current track segment - even if others are waiting.

### 4. Circular Wait

- There exists a closed loop where each thread is waiting for a resource held by the next in the chain.
- **Example:** A to B to C to D back to A - each train waits for the next segment occupied by the other, forming a perfect cycle.

### Key Insight

To prevent deadlocks, we must break at least one of these four conditions. This principle forms the foundation of all deadlock prevention techniques.

But before we dive into those techniques, let's first understand a classical concurrency problem known as the Dining Philosophers.

- [Dining Philosophers Problem](../10.deadlocks-and-prevention-techniques/B.Dining_Philosophers_Problem.md)