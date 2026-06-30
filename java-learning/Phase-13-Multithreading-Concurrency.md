# Phase 13: Multithreading & Concurrency — Threads, Synchronization & the Java Memory Model

---

## Why This Phase Matters

Multithreading is where Java separates junior developers from senior developers more
sharply than any other topic. It is difficult because:

- Bugs are **non-deterministic** — they appear randomly, disappear when you add logging,
  and are impossible to reproduce consistently
- Errors are **silent** — your program produces wrong answers without any exception
- The root causes are **invisible** — they live in CPU caches, memory reordering, and
  nanosecond timing gaps between threads

Understanding multithreading requires understanding not just Java syntax but:
- How the **CPU and memory hierarchy** affects thread behavior
- What the **Java Memory Model (JMM)** guarantees and what it leaves undefined
- Why `volatile`, `synchronized`, and `atomic` classes exist and what problem each solves
- How to design code that is **correct under concurrent access** — not just fast

Every Java backend application uses multiple threads — web frameworks, database connection
pools, async processing, scheduled tasks. Writing concurrent code correctly is not optional
for a production Java developer.

---

## 1. Goal of This Phase

By the end of Phase 13, you will be able to:

- Create and start threads using all available mechanisms
- Describe the complete thread lifecycle and all state transitions
- Use `synchronized` correctly and explain what the JVM does internally
- Explain the Java Memory Model — visibility, happens-before, and data races
- Use `volatile` correctly and know its limitations
- Use `wait()`, `notify()`, `notifyAll()` for inter-thread communication
- Use `ExecutorService`, `Future`, and `CompletableFuture`
- Identify and prevent deadlocks, race conditions, and livelocks
- Use `java.util.concurrent` classes — `Lock`, `Semaphore`, `CountDownLatch`, `AtomicInteger`

---

## 2. What Is a Thread?

A **thread** is the smallest unit of execution within a process. A Java process can have
multiple threads running concurrently, all sharing the same heap memory but each with
its own call stack.

```
JVM Process
┌──────────────────────────────────────────────────────────────┐
│  Shared Memory (Heap + Method Area)                          │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  Objects, static fields, class definitions           │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│  Thread 1              Thread 2              Thread 3        │
│  ┌───────────┐         ┌───────────┐         ┌───────────┐  │
│  │ Stack     │         │ Stack     │         │ Stack     │  │
│  │ PC reg    │         │ PC reg    │         │ PC reg    │  │
│  │ Local vars│         │ Local vars│         │ Local vars│  │
│  └───────────┘         └───────────┘         └───────────┘  │
└──────────────────────────────────────────────────────────────┘
```

**Key insight:** Threads share heap memory — this is what makes multithreading both
powerful (shared data, coordination) and dangerous (race conditions, visibility issues).

---

## 3. Creating Threads — Four Ways

### Way 1: Extend Thread

```java
public class MyThread extends Thread {
    private String taskName;

    public MyThread(String taskName) {
        this.taskName = taskName;
    }

    @Override
    public void run() {
        System.out.println(taskName + " running on " + getName());
    }
}

MyThread t = new MyThread("DataProcessor");
t.start();   // DO NOT call run() directly — that runs on the current thread!
```

**`start()` vs `run()`:**
- `start()` creates a new OS-level thread and calls `run()` on it
- `run()` called directly executes on the calling thread — no new thread is created
- This is a classic, common mistake

### Way 2: Implement Runnable (Preferred for Task Definition)

```java
public class PrintTask implements Runnable {
    private String message;

    public PrintTask(String message) {
        this.message = message;
    }

    @Override
    public void run() {
        System.out.println(message + " from " + Thread.currentThread().getName());
    }
}

Thread t = new Thread(new PrintTask("Hello"));
t.start();

// With lambda (most common modern style)
Thread t2 = new Thread(() -> System.out.println("Lambda task"));
t2.start();
```

**Why prefer `Runnable` over extending `Thread`?**
- Java has single inheritance — extending `Thread` wastes your one inheritance slot
- Separates the task (what to do) from the execution mechanism (how to run it)
- `Runnable` instances can be submitted to `ExecutorService` — not just bare `Thread`

### Way 3: Implement Callable — Tasks That Return Results

`Runnable.run()` returns `void`. `Callable<V>.call()` returns a value and can throw
a checked exception:

```java
public class ComputeTask implements Callable<Integer> {
    private int[] data;

    public ComputeTask(int[] data) {
        this.data = data;
    }

    @Override
    public Integer call() throws Exception {
        int sum = 0;
        for (int n : data) sum += n;
        return sum;
    }
}

ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(new ComputeTask(new int[]{1,2,3,4,5}));

Integer result = future.get();   // blocks until result is ready
System.out.println("Sum: " + result);  // 15
executor.shutdown();
```

### Way 4: ExecutorService (Modern, Production Style)

Never create raw `Thread` objects in production code — use an executor:

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

for (int i = 0; i < 10; i++) {
    final int taskId = i;
    executor.submit(() -> {
        System.out.println("Task " + taskId + " on " + Thread.currentThread().getName());
    });
}

executor.shutdown();           // stop accepting new tasks
executor.awaitTermination(10, TimeUnit.SECONDS);  // wait for all tasks to finish
```

---

## 4. Thread Lifecycle — All Six States

```java
public enum Thread.State {
    NEW,           // thread created, start() not yet called
    RUNNABLE,      // executing OR ready to execute (waiting for CPU)
    BLOCKED,       // waiting to acquire a monitor lock (synchronized block)
    WAITING,       // waiting indefinitely (wait(), join(), park())
    TIMED_WAITING, // waiting for specified time (sleep(), wait(ms), join(ms))
    TERMINATED     // run() completed or exception thrown
}
```

### State Transition Diagram

```
         start()
NEW ──────────────→ RUNNABLE ←──────────────────────────────┐
                       │                                     │
              ┌────────┴───────┐                             │
              │                │                             │
          scheduler        synchronized                 lock acquired /
           picks up         block (lock                 notify / timeout /
                            not available)              interrupt
              │                │                             │
              ▼                ▼                             │
           [running]        BLOCKED ─────────────────────────┘
              │
         wait() / join()       sleep(ms) / wait(ms)
              │                        │
              ▼                        ▼
          WAITING              TIMED_WAITING
              │                        │
         notify() /               timeout /
         notifyAll() /            interrupt
         join completes
              │
              └──────────────→ RUNNABLE
              │
          run() ends
              │
              ▼
          TERMINATED
```

### Key Thread Methods

```java
Thread t = new Thread(() -> { /* task */ });

t.start();                    // begin execution in new thread
t.join();                     // current thread waits for t to finish
t.join(1000);                 // wait at most 1000ms
t.interrupt();                // request thread to stop (cooperative)
t.isAlive();                  // is thread still running?
t.getState();                 // returns Thread.State enum
t.setName("WorkerThread-1");  // name for debugging/profiling
t.setDaemon(true);            // daemon thread — JVM exits when only daemons remain

Thread.sleep(500);            // pause current thread 500ms — throws InterruptedException
Thread.currentThread();       // reference to the currently executing thread
Thread.yield();               // hint to scheduler to give up CPU (rarely useful)
```

### Interruption — The Cooperative Stop Mechanism

Java has no safe way to forcibly kill a thread. Instead, one thread requests another
to stop via `interrupt()`, and the target thread must cooperate by checking the flag:

```java
public class WorkerThread extends Thread {
    @Override
    public void run() {
        while (!isInterrupted()) {        // check interrupt flag each iteration
            try {
                processNextItem();
                Thread.sleep(100);        // sleep clears interrupt flag and throws InterruptedException
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();  // RESTORE the interrupt flag!
                break;                               // then stop
            }
        }
        System.out.println("Thread stopped cleanly");
    }
}

WorkerThread worker = new WorkerThread();
worker.start();
Thread.sleep(2000);
worker.interrupt();   // request stop
```

**Why restore the interrupt flag?** `InterruptedException` clears the interrupt flag
when thrown. By calling `Thread.currentThread().interrupt()` in the catch block, you
restore the flag so calling code higher up can detect the interruption.

---

## 5. The Visibility Problem — Why Threads Can't Just Share Variables

This is the most important — and least understood — multithreading concept.

### CPU Caches and the Visibility Problem

Modern CPUs have multiple levels of cache (L1, L2, L3) that are much faster than main
memory. When a thread writes to a variable, the write may go to the CPU cache first and
not be flushed to main memory immediately. Another thread on a different CPU core
may read a stale value from its own cache.

```
Thread 1 (CPU Core 1)          Thread 2 (CPU Core 2)
   L1 Cache                        L1 Cache
┌────────────────┐              ┌────────────────┐
│  running = true│              │  running = false│  ← stale! not yet visible
└────────────────┘              └────────────────┘
         │                               │
         └──────────────┐ ┌─────────────┘
                        ▼ ▼
                   Main Memory
                ┌────────────────┐
                │ running = true │  ← Thread 1 wrote here, but Thread 2 hasn't seen it
                └────────────────┘
```

### The Classic Visibility Bug

```java
public class VisibilityBug {
    private static boolean running = true;   // shared variable

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            int count = 0;
            while (running) {   // Thread 2 may NEVER see running = false!
                count++;
            }
            System.out.println("Stopped. Count = " + count);
        });

        worker.start();
        Thread.sleep(1000);
        running = false;   // Thread 1 writes false
        System.out.println("Set running = false");
        worker.join();     // may wait FOREVER — worker never sees the update
    }
}
```

This program may run forever on some JVM/hardware combinations because the worker thread
is allowed to cache `running` in a register and never re-read it from memory.

---

## 6. The Java Memory Model (JMM) — Visibility and Happens-Before

The **Java Memory Model** is the specification that defines when one thread's writes
are guaranteed to be visible to another thread.

The JMM does NOT guarantee that writes are immediately visible to all threads.
It only guarantees visibility when a **happens-before** relationship exists.

### Happens-Before Rules

A happens-before relationship means: if operation A happens-before operation B, then
everything A wrote is visible to B.

Established by:

| Rule                          | Happens-Before Guarantee                                    |
|-------------------------------|-------------------------------------------------------------|
| Program order                 | Each action in a thread happens-before every subsequent action in that thread |
| Monitor lock                  | Unlock of a lock happens-before every subsequent lock of that same lock |
| `volatile` write              | Write to a volatile happens-before every subsequent read of that variable |
| Thread start                  | `Thread.start()` happens-before any action in the started thread |
| Thread join                   | All actions in a thread happen-before `Thread.join()` returns |
| Object construction           | Constructor completion happens-before `finalize()` start    |

**Without a happens-before relationship, the JVM and CPU are free to reorder operations,
cache values, and make different threads see different values of the same variable.**

---

## 7. `volatile` — Visibility Guarantee

`volatile` solves the visibility problem. A `volatile` variable:
1. Is always read from and written to **main memory** — never cached in CPU register
2. Establishes a happens-before relationship between the write and subsequent reads

```java
public class VolatileFix {
    private static volatile boolean running = true;   // volatile!

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            int count = 0;
            while (running) {   // GUARANTEED to re-read from main memory each time
                count++;
            }
            System.out.println("Stopped. Count = " + count);
        });

        worker.start();
        Thread.sleep(1000);
        running = false;   // write is immediately flushed to main memory
        worker.join();     // worker will now stop
    }
}
```

### What `volatile` Does NOT Guarantee

`volatile` guarantees **visibility** but NOT **atomicity**:

```java
private volatile int counter = 0;

// Thread 1 and Thread 2 both execute:
counter++;   // THIS IS NOT THREAD-SAFE even with volatile!
```

`counter++` is not atomic — it is three operations:
1. Read `counter` from memory
2. Increment the value
3. Write back to memory

Two threads can read the same value (say, 5), both increment to 6, and both write back 6.
The result is 6 instead of 7 — a **lost update** (race condition).

**Use `volatile` only when:**
- Only one thread writes, multiple threads read
- The write is a simple assignment (not a read-modify-write)
- Example: a flag set by one thread, checked by others

---

## 8. Race Conditions — The Core Concurrency Bug

A **race condition** occurs when the correctness of a program depends on the relative
timing of thread operations.

```java
public class Counter {
    private int count = 0;   // shared mutable state

    public void increment() {
        count++;   // read-modify-write — NOT atomic!
    }

    public int getCount() {
        return count;
    }
}

Counter counter = new Counter();
Thread t1 = new Thread(() -> { for (int i = 0; i < 10000; i++) counter.increment(); });
Thread t2 = new Thread(() -> { for (int i = 0; i < 10000; i++) counter.increment(); });

t1.start();
t2.start();
t1.join();
t2.join();

System.out.println(counter.getCount());  // expected 20000, actual: random number < 20000
```

**Why?** `count++` compiled to bytecode is:
```
getfield  counter (read count from object)
iconst_1
iadd      (add 1)
putfield  counter (write back)
```

Between `getfield` and `putfield`, another thread can execute the same sequence.
Both read the same value, both write the same incremented value — one increment is lost.

---

## 9. `synchronized` — Mutual Exclusion

`synchronized` ensures that only one thread at a time executes a synchronized block or
method. It uses an **intrinsic lock (monitor)** — every Java object has one.

### Synchronized Method

```java
public class SafeCounter {
    private int count = 0;

    public synchronized void increment() {   // acquires lock on 'this'
        count++;   // only one thread at a time — no race condition
    }

    public synchronized int getCount() {     // acquires lock on 'this'
        return count;
    }
}
```

When `synchronized` is on an instance method, the lock is on the **object instance** (`this`).

### Synchronized Block — More Fine-Grained Control

```java
public class BankAccount {
    private double balance;
    private final Object lock = new Object();   // explicit lock object

    public void deposit(double amount) {
        synchronized (lock) {    // acquires lock on 'lock' object
            balance += amount;
        }   // lock released here
    }

    public void withdraw(double amount) {
        synchronized (lock) {
            if (balance >= amount) {
                balance -= amount;
            }
        }
    }
}
```

Prefer synchronized blocks over methods for:
- Locking on a dedicated private lock object (prevents external code from locking on `this`)
- Smaller critical sections (only lock what needs protecting — better throughput)

### Synchronized Static Method

```java
public class StaticCounter {
    private static int count = 0;

    public static synchronized void increment() {
        count++;   // lock is on StaticCounter.class object, not an instance
    }
}
```

Static synchronized methods lock on the **Class object**, not on any instance.

### What the JVM Does Internally

When a thread hits a `synchronized` block:
1. JVM attempts to acquire the **monitor** of the lock object
2. If monitor is available → thread acquires it, enters the block
3. If monitor is held by another thread → current thread enters **BLOCKED** state
4. When the owning thread exits the block → monitor is released → blocked thread wakes up

Each monitor has:
- An owner (the thread that holds it, or null)
- An entry count (for reentrant locks)
- A wait set (threads in `WAITING` state for this monitor)

### Reentrancy

Java's intrinsic locks are **reentrant** — a thread that already holds a lock can
acquire it again without blocking itself:

```java
public class ReentrantExample {
    public synchronized void outer() {
        System.out.println("outer");
        inner();   // safe — this thread already holds the lock on 'this'
    }

    public synchronized void inner() {
        System.out.println("inner");   // re-acquires same lock — no deadlock
    }
}
```

---

## 10. wait(), notify(), notifyAll() — Inter-Thread Communication

These are methods on `Object` used for the classic **producer-consumer** pattern.
They must be called from within a `synchronized` block on the same lock object.

### The Producer-Consumer Pattern

```java
public class SharedBuffer {
    private final Queue<Integer> buffer = new LinkedList<>();
    private final int MAX_SIZE = 5;

    // Called by producer thread
    public synchronized void produce(int item) throws InterruptedException {
        while (buffer.size() == MAX_SIZE) {
            System.out.println("Buffer full — producer waiting");
            wait();   // releases the lock and waits — MUST be in loop, not if!
        }
        buffer.offer(item);
        System.out.println("Produced: " + item + " | Buffer: " + buffer);
        notifyAll();   // wake up all waiting threads (both producers and consumers)
    }

    // Called by consumer thread
    public synchronized int consume() throws InterruptedException {
        while (buffer.isEmpty()) {
            System.out.println("Buffer empty — consumer waiting");
            wait();   // releases the lock and waits
        }
        int item = buffer.poll();
        System.out.println("Consumed: " + item + " | Buffer: " + buffer);
        notifyAll();   // wake up all waiting threads
        return item;
    }
}
```

### The wait() Mechanics

When `wait()` is called:
1. Thread **releases** the monitor lock
2. Thread enters the monitor's **wait set** (state: WAITING)
3. When `notify()` or `notifyAll()` is called → thread moves from wait set to entry set
4. Thread must re-acquire the lock before `wait()` returns
5. Thread re-checks the condition in the `while` loop

### Why `while` Not `if`?

**Spurious wakeups:** The JVM is allowed to wake up a `wait()`ing thread without
a `notify()` call — this is called a spurious wakeup. The JVM spec permits this for
performance reasons (it's rare but possible). Using `while` re-checks the condition
after every wakeup, handling spurious wakeups correctly.

```java
// WRONG — if allows spurious wakeup to proceed with wrong state
if (buffer.isEmpty()) {
    wait();
}
// after wakeup, buffer might STILL be empty due to spurious wakeup or another consumer

// CORRECT — while re-checks condition after every wakeup
while (buffer.isEmpty()) {
    wait();
}
```

### notify() vs notifyAll()

- `notify()` — wakes up **one** arbitrary waiting thread. Risk: wrong thread is woken
  (e.g., a producer wakes another producer instead of a consumer).
- `notifyAll()` — wakes up **all** waiting threads. They all compete for the lock;
  only one wins; others go back to waiting. Safer, slightly less efficient.

**General rule:** Use `notifyAll()` unless you have proven that `notify()` is safe.

---

## 11. Deadlock — Threads Waiting for Each Other Forever

A **deadlock** occurs when two or more threads are each waiting for a lock held by
the other — creating a circular dependency that never resolves.

### Classic Deadlock Example

```java
Object lockA = new Object();
Object lockB = new Object();

Thread t1 = new Thread(() -> {
    synchronized (lockA) {
        System.out.println("T1: acquired lockA");
        try { Thread.sleep(100); } catch (InterruptedException e) {}

        synchronized (lockB) {   // waiting for lockB — held by T2
            System.out.println("T1: acquired lockB");
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lockB) {
        System.out.println("T2: acquired lockB");
        try { Thread.sleep(100); } catch (InterruptedException e) {}

        synchronized (lockA) {   // waiting for lockA — held by T1
            System.out.println("T2: acquired lockA");
        }
    }
});

t1.start();
t2.start();
// T1 holds lockA, waits for lockB
// T2 holds lockB, waits for lockA
// Both wait forever — DEADLOCK
```

### Deadlock Conditions (All Four Must Be Present)

1. **Mutual exclusion** — resources cannot be shared
2. **Hold and wait** — threads hold locks while waiting for more
3. **No preemption** — locks cannot be forcibly taken
4. **Circular wait** — circular chain of threads each waiting for the next

### Deadlock Prevention Strategies

**Strategy 1: Consistent lock ordering** — always acquire locks in the same order:

```java
// Both threads acquire in order: lockA first, then lockB
// No circular dependency possible
Thread t1 = new Thread(() -> {
    synchronized (lockA) { synchronized (lockB) { /* work */ } }
});
Thread t2 = new Thread(() -> {
    synchronized (lockA) { synchronized (lockB) { /* work */ } }
});
```

**Strategy 2: Try-lock with timeout** — using `ReentrantLock.tryLock()`:

```java
ReentrantLock lockA = new ReentrantLock();
ReentrantLock lockB = new ReentrantLock();

boolean gotBoth = false;
while (!gotBoth) {
    if (lockA.tryLock(50, TimeUnit.MILLISECONDS)) {
        try {
            if (lockB.tryLock(50, TimeUnit.MILLISECONDS)) {
                try {
                    gotBoth = true;
                    // do work
                } finally {
                    lockB.unlock();
                }
            }
        } finally {
            lockA.unlock();
        }
    }
    if (!gotBoth) Thread.sleep(10);   // back off before retrying
}
```

**Strategy 3: Minimize lock scope** — hold locks for as short a time as possible.

---

## 12. `java.util.concurrent` — The Modern Concurrency Toolkit

Low-level `synchronized`, `wait()`, `notify()` are error-prone. The `java.util.concurrent`
package provides higher-level, well-tested concurrency utilities.

### ReentrantLock — Flexible Locking

```java
import java.util.concurrent.locks.ReentrantLock;

public class SafeCounter {
    private int count = 0;
    private final ReentrantLock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();   // MUST be in finally — always release!
        }
    }

    public void tryIncrement() {
        if (lock.tryLock()) {      // non-blocking attempt
            try {
                count++;
            } finally {
                lock.unlock();
            }
        } else {
            System.out.println("Could not acquire lock — skipping");
        }
    }
}
```

**`ReentrantLock` advantages over `synchronized`:**
- `tryLock()` — non-blocking attempt (prevents deadlock)
- `tryLock(timeout)` — wait with timeout
- `lockInterruptibly()` — can be interrupted while waiting
- `isHeldByCurrentThread()` — introspection
- `ReentrantReadWriteLock` — separate read and write locks

### ReadWriteLock — Maximize Read Throughput

When reads are frequent and writes are rare, a `ReadWriteLock` allows multiple
simultaneous readers but exclusive writers:

```java
ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();
ReentrantReadWriteLock.ReadLock  readLock  = rwLock.readLock();
ReentrantReadWriteLock.WriteLock writeLock = rwLock.writeLock();

// Multiple threads can read simultaneously
readLock.lock();
try {
    return cache.get(key);   // concurrent reads allowed
} finally {
    readLock.unlock();
}

// Only one thread can write, and only when no readers hold lock
writeLock.lock();
try {
    cache.put(key, value);   // exclusive access
} finally {
    writeLock.unlock();
}
```

### Atomic Classes — Lock-Free Thread Safety

For simple numeric operations, atomic classes use **Compare-And-Swap (CAS)** CPU
instructions — no locking, no blocking, very fast:

```java
import java.util.concurrent.atomic.*;

AtomicInteger counter = new AtomicInteger(0);

counter.incrementAndGet();   // atomic ++ — returns new value
counter.getAndIncrement();   // atomic ++ — returns old value
counter.addAndGet(5);        // atomic += 5 — returns new value
counter.compareAndSet(10, 20); // if current==10, set to 20, return true/false
counter.get();               // read current value

// Other atomic types
AtomicLong    aLong    = new AtomicLong(0L);
AtomicBoolean aBool    = new AtomicBoolean(false);
AtomicReference<Employee> aRef = new AtomicReference<>(new Employee("Alice"));
```

**How CAS works internally:**
```
compareAndSet(expectedValue, newValue):
  if (currentValue == expectedValue) {
      currentValue = newValue;
      return true;
  } else {
      return false;   // another thread changed it — caller retries
  }
```

This is implemented as a single atomic CPU instruction — no thread can see a partial state.

### Semaphore — Controlling Resource Access Count

```java
// Allow at most 3 threads to access a resource simultaneously
Semaphore semaphore = new Semaphore(3);

public void accessResource() throws InterruptedException {
    semaphore.acquire();   // blocks if no permits available
    try {
        // access the limited resource (e.g., database connection)
        performWork();
    } finally {
        semaphore.release();  // release permit for another thread
    }
}
```

**Use cases:** Connection pool limits, rate limiting, controlling parallelism.

### CountDownLatch — Wait for Multiple Events

```java
// Wait for 3 services to start before proceeding
CountDownLatch latch = new CountDownLatch(3);

// Each service calls countDown() when ready
Thread serviceA = new Thread(() -> {
    startServiceA();
    latch.countDown();   // signal: service A is ready
});

Thread serviceB = new Thread(() -> {
    startServiceB();
    latch.countDown();   // signal: service B is ready
});

Thread serviceC = new Thread(() -> {
    startServiceC();
    latch.countDown();   // signal: service C is ready
});

serviceA.start(); serviceB.start(); serviceC.start();

latch.await();   // blocks until count reaches 0
System.out.println("All services ready — starting application");
```

**CountDownLatch is single-use** — cannot be reset. Use `CyclicBarrier` for reusable barriers.

### CyclicBarrier — Sync Points for Repeated Phases

```java
// 4 threads must all reach a checkpoint before any can proceed to next phase
CyclicBarrier barrier = new CyclicBarrier(4, () ->
    System.out.println("All threads reached checkpoint — advancing to next phase"));

Runnable worker = () -> {
    doPhaseOne();
    try {
        barrier.await();   // wait for all 4 threads to arrive
    } catch (Exception e) { Thread.currentThread().interrupt(); }
    doPhaseTwo();         // all threads start phase 2 simultaneously
};
```

---

## 13. ExecutorService — Thread Pool Management

Creating raw threads for every task is expensive. Thread pools reuse threads across tasks.

```
Without pool:                    With thread pool (size=4):
Task 1 → create thread → run    Pool: [T1, T2, T3, T4] (already created)
Task 2 → create thread → run    Task 1 → T1 picks it up
Task 3 → create thread → run    Task 2 → T2 picks it up
...                              Task 5 → queued until a thread is free
```

### Creating Executors

```java
// Fixed pool — exactly N threads, queue excess tasks
ExecutorService fixed = Executors.newFixedThreadPool(4);

// Cached pool — grows as needed, reuses idle threads, shrinks after 60s idle
// Good for short-lived tasks; BAD for long tasks (unlimited threads)
ExecutorService cached = Executors.newCachedThreadPool();

// Single thread — one thread, FIFO queue
// Good for sequential background processing
ExecutorService single = Executors.newSingleThreadExecutor();

// Scheduled pool — supports delayed/periodic execution
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(2);
scheduled.scheduleAtFixedRate(() -> checkHealth(), 0, 30, TimeUnit.SECONDS);
```

### Submitting Tasks

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

// submit Runnable — returns Future<?> (result is null)
Future<?> f1 = executor.submit(() -> System.out.println("Running"));

// submit Callable — returns Future<T>
Future<Integer> f2 = executor.submit(() -> computeExpensive());

// get() blocks until result available
Integer result = f2.get();             // blocks indefinitely
Integer result2 = f2.get(5, TimeUnit.SECONDS);  // blocks at most 5 seconds, then TimeoutException

f2.isDone();     // non-blocking check
f2.cancel(true); // attempt to cancel
```

### Proper Shutdown Sequence

```java
executor.shutdown();   // stop accepting new tasks

try {
    if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
        executor.shutdownNow();   // forcibly cancel running tasks
        if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
            System.err.println("Pool did not terminate");
        }
    }
} catch (InterruptedException e) {
    executor.shutdownNow();
    Thread.currentThread().interrupt();
}
```

---

## 14. CompletableFuture — Asynchronous, Non-Blocking Programming

`CompletableFuture<T>` (Java 8+) represents a computation that will complete in the
future. Unlike `Future`, it supports:
- Non-blocking chained transformations
- Combining multiple futures
- Exception handling in the pipeline

```java
// Basic async computation
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // runs on ForkJoinPool.commonPool() by default
    return fetchUserFromDatabase(userId);
});

// Chain transformations (non-blocking)
CompletableFuture<String> pipeline = CompletableFuture
    .supplyAsync(() -> fetchUser(userId))            // async: fetch user
    .thenApply(user -> enrichWithProfile(user))      // sync transform: add profile
    .thenApply(user -> user.getName().toUpperCase())  // sync transform: uppercase name
    .thenApply(name -> "Welcome, " + name);           // sync transform: format

// Async chain — each step runs on a thread pool
CompletableFuture<Order> orderPipeline = CompletableFuture
    .supplyAsync(() -> fetchUser(userId))
    .thenApplyAsync(user -> fetchOrders(user))        // async on pool
    .thenApplyAsync(orders -> validateOrders(orders));

// Consuming the result (no return value)
future.thenAccept(result -> System.out.println("Result: " + result));

// Running after completion (no input, no return)
future.thenRun(() -> System.out.println("Pipeline complete"));
```

### Combining Multiple Futures

```java
CompletableFuture<String> userFuture  = CompletableFuture.supplyAsync(() -> fetchUser(id));
CompletableFuture<String> orderFuture = CompletableFuture.supplyAsync(() -> fetchOrders(id));

// thenCombine — combine two independent futures when BOTH complete
CompletableFuture<String> combined = userFuture.thenCombine(orderFuture,
    (user, orders) -> "User: " + user + ", Orders: " + orders);

// allOf — wait for ALL futures to complete
CompletableFuture<Void> all = CompletableFuture.allOf(userFuture, orderFuture);
all.thenRun(() -> System.out.println("All done"));

// anyOf — complete when ANY future completes
CompletableFuture<Object> any = CompletableFuture.anyOf(userFuture, orderFuture);
```

### Exception Handling

```java
CompletableFuture<String> safe = CompletableFuture
    .supplyAsync(() -> fetchUser(userId))
    .exceptionally(ex -> {
        log.error("Failed to fetch user", ex);
        return "default-user";   // fallback value
    });

// handle — processes both success and failure
CompletableFuture<String> handled = CompletableFuture
    .supplyAsync(() -> fetchUser(userId))
    .handle((result, ex) -> {
        if (ex != null) return "Error: " + ex.getMessage();
        return result.toUpperCase();
    });
```

---

## 15. Concurrent Collections

Thread-safe collections from `java.util.concurrent`:

### ConcurrentHashMap

The thread-safe alternative to `HashMap`. Does NOT synchronize the entire map —
uses **segment-level locking** (Java 7) / **CAS + bucket-level sync** (Java 8+):

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.put("key", 1);
map.get("key");
map.computeIfAbsent("key2", k -> computeExpensive(k));

// Atomic read-modify-write operations
map.merge("key", 1, Integer::sum);    // increment count atomically
map.compute("key", (k, v) -> v == null ? 1 : v + 1);
```

**Key difference from `Hashtable`:** `Hashtable` locks the entire table for every
operation. `ConcurrentHashMap` allows concurrent reads and concurrent writes to
different segments — much higher throughput.

### CopyOnWriteArrayList

Writes create a new copy of the entire array. Reads need no locking:

```java
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
list.add("A");
list.add("B");

// Iteration is safe — reads a snapshot, never throws ConcurrentModificationException
for (String s : list) {
    list.add("C");   // modifies the list — but iteration sees the original snapshot
}
```

**Use when:** Reads are very frequent, writes are rare (event listener lists, observer lists).
**Avoid when:** Writes are frequent — copying entire array on every write is expensive.

---

## 16. Common Concurrency Problems Summary

| Problem        | Description                                         | Prevention                                      |
|----------------|-----------------------------------------------------|-------------------------------------------------|
| Race condition | Incorrect result due to unsynchronized shared access| Synchronize all access to shared mutable state  |
| Deadlock       | Circular lock waiting — threads stuck forever       | Consistent lock ordering, try-lock with timeout |
| Livelock       | Threads active but making no progress               | Add randomization/backoff to retry logic        |
| Starvation     | Thread never gets CPU time                          | Fair locks (`new ReentrantLock(true)`)          |
| Visibility bug | Thread reads stale cached value                     | `volatile`, `synchronized`, or `atomic` classes |
| Lost update    | Two threads read same value, both write back        | Synchronization or CAS-based atomic operation   |

---

## 17. Common Mistakes Beginners Make

| Mistake                                     | Problem                                              | Fix                                                  |
|---------------------------------------------|------------------------------------------------------|------------------------------------------------------|
| Calling `run()` instead of `start()`        | No new thread created — runs on calling thread       | Always call `start()`                                |
| Unsynchronized access to shared state       | Race condition — unpredictable results               | Use `synchronized`, `atomic`, or `volatile`          |
| `volatile` for read-modify-write operations | Not atomic — race condition still possible           | Use `AtomicInteger` or `synchronized`                |
| Using `if` instead of `while` with `wait()` | Spurious wakeup resumes thread with wrong state      | Always use `while` loop around `wait()`              |
| Not releasing lock in finally               | Lock held forever if exception occurs                | Always `lock.unlock()` in `finally` block            |
| Calling `notify()` before `wait()`          | Notification lost — waiting thread sleeps forever    | Ensure state is checked before `wait()`              |
| Not shutting down ExecutorService           | Thread pool threads prevent JVM from exiting         | Always call `shutdown()` in finally or try-with-resources |
| Synchronizing on non-final field            | Field reassignment changes the lock object           | Use `private final Object lock = new Object()`       |

---

## 18. Best Practices

1. **Prefer immutability.** Immutable objects need no synchronization. Design objects
   to be immutable wherever possible — `final` fields, no setters.

2. **Use `java.util.concurrent` over `synchronized`/`wait`/`notify`** for new code.
   Higher-level abstractions are safer and more expressive.

3. **Minimize shared mutable state.** The less you share, the fewer synchronization points.
   Use local variables and method parameters instead of shared fields wherever possible.

4. **Keep synchronized blocks small.** Only protect the exact code that accesses shared
   state. Long critical sections hurt throughput.

5. **Never synchronize on publicly accessible objects** (like `this` or class literals
   that callers can also lock on). Use a private final lock object.

6. **Prefer `ConcurrentHashMap` over `Collections.synchronizedMap(HashMap)`.** The
   synchronized wrapper locks the entire map for every operation. `ConcurrentHashMap`
   allows far more concurrency.

7. **Always shut down `ExecutorService` in a `finally` block** to prevent thread leaks.

---

## 19. Real-World Use Cases

- **Thread pools** → Every web server handles each HTTP request on a thread from a pool
- **`volatile` flag** → Graceful shutdown signal to worker threads
- **`ConcurrentHashMap`** → Application-level caches, session storage
- **`AtomicLong`** → Request counters, metrics collection without locking
- **`CompletableFuture`** → Async microservice calls, parallel API aggregation
- **`CountDownLatch`** → Integration test setup — wait for services to start
- **`Semaphore`** → Rate limiting, connection pool size enforcement
- **`ReentrantReadWriteLock`** → In-memory caches with frequent reads, rare writes

---

## 20. Common Interview Questions

**Q1: What is the difference between a process and a thread?**
> A process is an independent program with its own memory space. A thread is a unit of
> execution within a process. Multiple threads in the same process share heap memory and
> other resources, but each has its own call stack and program counter. Threads are lighter
> to create than processes and enable concurrent execution within a program.

**Q2: What is a race condition?**
> A race condition occurs when the correctness of a program depends on the relative timing
> of thread operations on shared mutable state. When two threads perform a non-atomic
> read-modify-write (like `counter++`) concurrently, they may both read the same value,
> compute the same result, and write back — losing one of the updates.

**Q3: What is the Java Memory Model?**
> The JMM defines when writes by one thread become visible to other threads. It defines
> happens-before relationships — rules that guarantee visibility. Without a happens-before
> relationship, the JVM is free to cache values in CPU registers, reorder instructions,
> and make different threads see different values. `volatile`, `synchronized`, and
> `Thread.start()`/`join()` all establish happens-before relationships.

**Q4: What is the difference between `volatile` and `synchronized`?**
> `volatile` guarantees visibility (writes are immediately visible to all threads) but
> does NOT guarantee atomicity (compound operations like `++` are still unsafe).
> `synchronized` guarantees both visibility AND atomicity — only one thread executes
> the synchronized block at a time, and on exit, all writes are flushed to main memory.

**Q5: What is a deadlock and how do you prevent it?**
> A deadlock is a situation where two or more threads are each waiting for a lock held
> by another, creating a circular dependency. Prevention: always acquire multiple locks in
> a consistent global order; use `tryLock()` with timeout; minimize nested locking.

---

## 21. Tricky Interview Questions

**Q: What is the output of this program (run multiple times)?**
```java
int[] count = {0};
Thread t1 = new Thread(() -> { for (int i = 0; i < 10000; i++) count[0]++; });
Thread t2 = new Thread(() -> { for (int i = 0; i < 10000; i++) count[0]++; });
t1.start(); t2.start();
t1.join(); t2.join();
System.out.println(count[0]);
```
> Non-deterministic — some value between 10000 and 20000. `count[0]++` is not atomic.
> Multiple increments are lost due to race conditions. Expected 20000 but actual varies.

**Q: Is `++` on a `volatile int` thread-safe?**
> No. `volatile` only guarantees visibility — that each read sees the latest write.
> `++` is three operations: read, add, write. Two threads can both read the same value
> before either writes back. Use `AtomicInteger.incrementAndGet()` instead.

**Q: Can two threads hold the same `synchronized` lock simultaneously?**
> No. A synchronized lock (monitor) can only be held by one thread at a time.
> Exception: the same thread can re-acquire a lock it already holds (reentrancy).

**Q: What happens if you call `Thread.sleep()` inside a `synchronized` block?**
> The thread sleeps but **retains the lock**. Other threads that need the lock are
> blocked for the entire sleep duration. This is a common performance anti-pattern —
> never sleep inside a synchronized block. Use `wait()` if you want to release
> the lock while waiting.

**Q: What is the difference between `notify()` and `notifyAll()`?**
> `notify()` wakes one arbitrary thread from the monitor's wait set — which thread is
> implementation-dependent. `notifyAll()` wakes all waiting threads — they all compete
> for the lock, one wins, others re-enter waiting. Use `notifyAll()` by default for
> safety; use `notify()` only when exactly one thread is waiting or you've proven all
> waiting threads are equivalent.

---

## 22. Small Coding Exercises

1. Create a `BankAccount` class with `deposit()` and `withdraw()` methods that are
   thread-safe. Run 10 threads concurrently — each depositing 1000 — and verify the
   final balance is exactly 10,000. First show the race condition, then fix it.

2. Implement a **thread-safe singleton** using double-checked locking:
   ```java
   public class Singleton {
       private static volatile Singleton instance;
       public static Singleton getInstance() { /* double-checked lock */ }
   }
   ```
   Explain why `volatile` is required even with `synchronized`.

3. Implement a **bounded blocking queue** using `wait()` and `notifyAll()`:
   - `put(T item)` — blocks if full
   - `take()` — blocks if empty
   - Maximum capacity passed in constructor

4. Use `CompletableFuture` to:
   - Fetch a user asynchronously (simulate with `Thread.sleep` + return)
   - Fetch that user's orders asynchronously
   - Combine both results into a summary string
   - Handle the case where fetching fails (return a fallback)

5. Demonstrate a deadlock:
   - Create two threads and two locks
   - Thread 1 acquires lockA, then lockB
   - Thread 2 acquires lockB, then lockA
   - Run and observe the deadlock
   - Fix it using consistent lock ordering

6. Use `ExecutorService` with a fixed pool of 3 threads to process a list of 10 tasks,
   where each task prints its ID and sleeps for 500ms. Use `invokeAll()` to wait for
   all tasks to complete and print total time taken.

7. Write a **producer-consumer** using `BlockingQueue`:
   ```java
   BlockingQueue<Integer> queue = new LinkedBlockingQueue<>(5);
   // Producer: put numbers 1-20 with 50ms delay
   // Consumer: take and print with 100ms delay
   // No explicit synchronization needed — BlockingQueue handles it
   ```

---

## 23. Summary and Revision Points

| Concept                         | Key Point                                                                          |
|---------------------------------|------------------------------------------------------------------------------------|
| Thread vs Process               | Threads share heap; each has own stack and PC                                      |
| `start()` vs `run()`            | `start()` creates new OS thread; `run()` executes on current thread                |
| Thread states                   | NEW → RUNNABLE → BLOCKED/WAITING/TIMED_WAITING → TERMINATED                       |
| Visibility problem              | CPU caches can hold stale values; threads may not see each other's writes          |
| Java Memory Model               | Defines visibility via happens-before; no guarantee without it                     |
| `volatile`                      | Guarantees visibility, NOT atomicity; use for simple flags, not counters            |
| Race condition                  | Non-atomic read-modify-write on shared state by multiple threads                   |
| `synchronized`                  | Guarantees mutual exclusion AND visibility; lock on object monitor                 |
| Reentrancy                      | A thread can re-acquire its own lock — no self-deadlock                            |
| `wait()` / `notify()`           | Must be in synchronized block; `wait()` releases lock; use `while` not `if`       |
| `notifyAll()` vs `notify()`     | `notifyAll()` is safer; `notify()` only when exactly one type of waiter            |
| Deadlock conditions             | Mutual exclusion + hold-and-wait + no preemption + circular wait                   |
| Deadlock prevention             | Consistent lock ordering; try-lock with timeout; minimize nested locking           |
| `AtomicInteger`                 | Lock-free thread safety via CAS CPU instruction                                    |
| `ReentrantLock`                 | Flexible locking with tryLock, timeout, interruptible wait                         |
| `ExecutorService`               | Thread pool; submit Runnable/Callable; always shutdown                             |
| `CompletableFuture`             | Non-blocking async pipeline; thenApply, thenCombine, exceptionally                |
| `ConcurrentHashMap`             | Fine-grained locking; far better throughput than `Hashtable`                       |
| `CountDownLatch`                | Wait for N events — single-use                                                     |
| `CyclicBarrier`                 | N threads sync at a point — reusable                                               |
| `Semaphore`                     | Control number of concurrent resource accesses                                     |

---

## What's Coming in Phase 14

Phase 14 covers **JVM Architecture, Class Loading & Garbage Collection** — the deepest
internals of the Java platform:
- JVM runtime data areas — detailed layout of Heap, Stack, Method Area, PC registers
- Class loading — Bootstrap, Extension, Application loaders + custom class loaders
- Class loading lifecycle — Loading, Linking (Verify + Prepare + Resolve), Initialization
- Garbage Collection — Mark-and-Sweep, Generational GC, Eden/Survivor/Old Gen
- GC algorithms — Serial, Parallel, CMS, G1, ZGC, Shenandoah
- JVM tuning flags — `-Xms`, `-Xmx`, `-XX:+UseG1GC`, `-XX:NewRatio`
- JIT compilation — C1, C2 compilers, inlining, escape analysis

**Before moving to Phase 14:**
Complete the 7 exercises in Section 22. Exercise 1 (race condition then fix) and
Exercise 3 (bounded blocking queue) are the most important for demonstrating real
concurrency understanding. Share your answers when ready.
