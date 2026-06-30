# Phase 14: JVM Architecture, Class Loading & Garbage Collection

---

## Why This Phase Matters

Most Java developers use the JVM every day without knowing what it actually does.
They write `new Employee()` without understanding:

- Where exactly in memory that object is placed
- What the JVM does the first time a class is used
- Why the same code gets faster the longer your application runs
- Why your application pauses sometimes — and what to do about it
- How to read and interpret GC logs when your production server slows down

This phase takes you inside the JVM — the engine that runs all Java code.
Understanding JVM internals gives you:
- The ability to diagnose and fix memory problems in production
- The knowledge to tune JVM settings for your application's behavior
- The vocabulary to have senior-level conversations about performance
- Deep answers to interview questions that most candidates answer superficially

---

## 1. Goal of This Phase

By the end of Phase 14, you will be able to:

- Describe all JVM runtime data areas and what lives in each
- Explain the class loading lifecycle — Loading, Linking, Initialization
- Describe the class loader hierarchy and delegation model
- Explain generational garbage collection and why generations exist
- Describe how G1GC, ZGC work at a conceptual level
- Read and interpret basic GC logs
- Apply JVM tuning flags for common scenarios
- Explain JIT compilation and its two-tier optimization model

---

## 2. JVM Runtime Data Areas — Where Everything Lives

The JVM organizes memory into distinct areas. Understanding each is fundamental.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         JVM Memory                                   │
│                                                                      │
│   ┌──────────────────────────────────────────────────────────────┐   │
│   │              Method Area  (Metaspace in Java 8+)             │   │
│   │  - Class definitions (bytecode, field/method metadata)       │   │
│   │  - Static variables                                          │   │
│   │  - Runtime constant pool (string literals, symbolic refs)    │   │
│   │  - Method bytecode                                           │   │
│   │  SHARED across all threads                                   │   │
│   └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│   ┌──────────────────────────────────────────────────────────────┐   │
│   │                        Heap                                  │   │
│   │  ┌──────────────────────────────┐  ┌───────────────────┐    │   │
│   │  │         Young Generation     │  │   Old Generation  │    │   │
│   │  │  ┌────────┐ ┌────┐ ┌────┐   │  │   (Tenured)       │    │   │
│   │  │  │  Eden  │ │ S0 │ │ S1 │   │  │   Long-lived      │    │   │
│   │  │  │ (new   │ │    │ │    │   │  │   objects         │    │   │
│   │  │  │objects)│ │    │ │    │   │  │                   │    │   │
│   │  │  └────────┘ └────┘ └────┘   │  └───────────────────┘    │   │
│   │  └──────────────────────────────┘                           │   │
│   │  SHARED across all threads — GC managed                     │   │
│   └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│   Per-Thread Areas (one set per thread):                             │
│   ┌──────────────┐  ┌────────────┐  ┌────────────────────────────┐  │
│   │  JVM Stack   │  │ PC Register│  │  Native Method Stack       │  │
│   │  (stack      │  │ (current   │  │  (for native C/C++ calls)  │  │
│   │  frames)     │  │ instruction│  │                            │  │
│   └──────────────┘  └────────────┘  └────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.1 Method Area / Metaspace

**What lives here:**
- The bytecode of every loaded class
- Class metadata: field names, types, access modifiers; method signatures
- Runtime constant pool: symbolic references (class names, method names, literals)
- Static variables (class variables)

**Before Java 8:** Called **PermGen** (Permanent Generation) — had a fixed size,
causing the dreaded `OutOfMemoryError: PermGen space` when many classes were loaded.

**Java 8+:** Replaced with **Metaspace** — uses native (OS-managed) memory instead of
the JVM heap. It auto-grows by default, eliminating PermGen OOM errors. You can cap it
with `-XX:MaxMetaspaceSize=256m`.

### 2.2 Heap

Where all objects live. Divided into generations (explained in Section 5).

Shared across all threads — this is what makes multithreading both possible and dangerous.

Key flags:
- `-Xms256m` — initial heap size (start with 256MB)
- `-Xmx1g` — maximum heap size (never exceed 1GB)

**Rule:** Set `-Xms` equal to `-Xmx` in production to avoid heap resizing pauses.

### 2.3 JVM Stack (per thread)

Holds stack frames. One frame is created for each method call and destroyed when
the method returns.

**Each stack frame contains:**
- **Local variable array** — method parameters + local variables
- **Operand stack** — working area for bytecode instructions (push/pop values)
- **Frame data** — reference to runtime constant pool, return address

```
Stack for Thread executing: main → methodA → methodB
┌─────────────────────────┐  ← top of stack (currently executing)
│  Frame: methodB()       │
│  locals: [x=3, y=7]     │
│  operand stack: [10]     │
├─────────────────────────┤
│  Frame: methodA()       │
│  locals: [result=?]     │
│  operand stack: []       │
├─────────────────────────┤
│  Frame: main()          │
│  locals: [args=[]]      │
│  operand stack: []       │
└─────────────────────────┘
```

Key flags:
- `-Xss512k` — stack size per thread (default typically 512KB–1MB)
- Too small → `StackOverflowError`; too large → wastes memory per thread

### 2.4 Program Counter (PC) Register (per thread)

Holds the address of the currently executing JVM bytecode instruction.
Updated on each instruction. Used by the execution engine to know what to run next.

### 2.5 Native Method Stack (per thread)

Supports execution of native methods (written in C/C++ and called via JNI).
Separate from the JVM stack because native code follows different calling conventions.

---

## 3. Class Loading — How Classes Enter the JVM

Before any code of a class can execute, the class must be loaded into the JVM.
This happens **lazily** — a class is loaded only when it is first needed.

### 3.1 The Class Loading Lifecycle — Five Steps

```
1. LOADING
   Read the .class file bytes from disk/jar/network
   Create a java.lang.Class object representing the class
         │
         ▼
2. VERIFICATION (part of Linking)
   Verify bytecode is structurally correct and safe
   Check: valid class format, legal opcodes, type safety, no stack overflows
   This is the JVM's security guard — prevents malicious bytecode from crashing JVM
         │
         ▼
3. PREPARATION (part of Linking)
   Allocate memory for static fields in Method Area
   Set all static fields to DEFAULT values (0, null, false)
   NOTE: your initializer (= 100) does NOT run yet
         │
         ▼
4. RESOLUTION (part of Linking)
   Replace symbolic references in the constant pool with direct references
   e.g., class name "java/lang/String" → actual pointer to String's Class object
         │
         ▼
5. INITIALIZATION
   Execute the class's static initializers in top-to-bottom order
   Run static blocks and assign static field initializers
   e.g., static int MAX = 100; → MAX finally gets 100 here
```

### 3.2 A Concrete Example

```java
public class Config {
    public static int MAX_CONNECTIONS = 10;   // ← set during INITIALIZATION, not PREPARATION

    static {
        System.out.println("Config loaded");   // ← runs during INITIALIZATION
        MAX_CONNECTIONS = validateAndGetMax();
    }
}
```

**During PREPARATION:** `MAX_CONNECTIONS` is set to `0` (default for int).
**During INITIALIZATION:** Static block runs, `MAX_CONNECTIONS` is set to `10`,
then the static block may override it.

**Triggering class initialization (the "active uses"):**
- Creating an instance: `new Config()`
- Accessing a static field: `Config.MAX_CONNECTIONS`
- Calling a static method: `Config.getMax()`
- The class is the main class passed to JVM on startup
- Reflection: `Class.forName("Config")`

Accessing a `static final` constant (a compile-time constant) does NOT trigger
class loading — the value is inlined by the compiler.

---

## 4. The Class Loader Hierarchy — Delegation Model

The JVM uses three built-in class loaders, organized as a parent-child hierarchy.

```
Bootstrap ClassLoader (built into JVM — no Java class)
       │  loads: java.lang.*, java.util.*, rt.jar, java.base module
       │  parent of:
       ▼
Extension ClassLoader (Java 8) / Platform ClassLoader (Java 9+)
       │  loads: javax.*, JNDI, extension libraries
       │  parent of:
       ▼
Application ClassLoader (System ClassLoader)
       │  loads: YOUR code from classpath, all your jars
       │  parent of (optionally):
       ▼
Custom ClassLoaders (optional — you can write your own)
       │  loads: classes from non-standard sources
       │  (network, encrypted jars, dynamic code generation)
```

### 4.1 The Parent Delegation Model

When asked to load a class, a class loader:
1. **Delegates to its parent first**
2. Parent tries to load the class (delegates to its parent, and so on)
3. If the parent can load it → that version is used
4. If no parent can load it → current loader tries
5. If no loader can load it → `ClassNotFoundException`

```
Request to load "com.myapp.Employee":

AppClassLoader  → delegates to → ExtClassLoader
ExtClassLoader  → delegates to → BootstrapCL
BootstrapCL     → "I don't have it" → back to ExtClassLoader
ExtClassLoader  → "I don't have it" → back to AppClassLoader
AppClassLoader  → finds it in classpath → loads it
```

**Why parent delegation?**
- **Security:** Core classes like `java.lang.String` are always loaded by Bootstrap.
  Nobody can replace `String` with a malicious version — Bootstrap always wins.
- **Consistency:** One class is only loaded once — prevents same class loaded twice
  by different loaders (which would be different types, causing `ClassCastException`).

### 4.2 Class Loader Identity

Two objects of the same class loaded by **different class loaders** are considered
**different types**. Casting between them throws `ClassCastException`.

```java
// Class loaded by AppClassLoader
Employee e1 = new Employee("Alice");

// Same .class file loaded by CustomClassLoader
Object e2 = customLoader.loadClass("Employee").getDeclaredConstructor().newInstance();

Employee e3 = (Employee) e2;   // ClassCastException! Different class loaders = different types
```

This matters for: OSGi, hot-reloading, application servers with multiple deployments.

### 4.3 Writing a Custom ClassLoader

```java
public class ByteArrayClassLoader extends ClassLoader {
    private final byte[] classBytes;
    private final String className;

    public ByteArrayClassLoader(byte[] classBytes, String className) {
        this.classBytes = classBytes;
        this.className  = className;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        if (name.equals(className)) {
            // defineClass converts raw bytes into a Class object
            return defineClass(name, classBytes, 0, classBytes.length);
        }
        return super.findClass(name);
    }
}
```

**Use cases:** OSGi plugins, hot class reloading in dev servers (Spring DevTools),
loading encrypted class files, generating classes at runtime (Javassist, ByteBuddy).

---

## 5. Garbage Collection — Automatic Memory Management

The JVM automatically reclaims memory occupied by objects that are no longer reachable.
This is **Garbage Collection (GC)**.

### 5.1 Object Reachability — What Makes an Object Eligible for GC

An object is eligible for GC when it is **not reachable** from any **GC root**.

**GC roots are:**
- Local variables and parameters of all active stack frames
- Static fields of loaded classes
- References from JNI (native code)
- Active threads themselves

```
GC Root: main() local variables
      │
      └──→ List object (reachable)
                │
                ├──→ Employee "Alice" (reachable — referenced by List)
                └──→ Employee "Bob"  (reachable — referenced by List)

No path from any GC root:
      Employee "Charlie" ← UNREACHABLE → eligible for GC
```

**Circular references do NOT prevent GC:**
```java
class Node { Node next; }
Node a = new Node();
Node b = new Node();
a.next = b;
b.next = a;   // circular reference
a = null;
b = null;     // both now unreachable — both eligible for GC
              // Java's GC traces from roots, NOT reference counts
```

Unlike reference-counting GC (Python, Swift), Java's GC correctly handles cycles.

### 5.2 Why Generational GC? The Weak Generational Hypothesis

Empirical observation across many programs:

> **Most objects die young** — they are created, used briefly, and discarded.
> A small minority of objects survive a long time.

```
Object Lifetime Distribution:
│
│ ████
│ ████
│ ████ ██
│ ████ ██
│ ████ ██ ██          ████
│ ████ ██ ██ ██ ██ ██ ████ ██
└─────────────────────────────────→ Time alive
  Very                              Very
  short                             long
```

**Implication:** Instead of collecting the entire heap every time, collect only the
young generation frequently (cheap) and the old generation rarely (expensive).

### 5.3 Heap Generations — The Layout

```
Young Generation (typically 1/3 of heap):
┌────────────────────────────────────────────────────────┐
│                                                         │
│  ┌──────────────────────┐  ┌────────────┐ ┌──────────┐ │
│  │        Eden          │  │ Survivor 0 │ │Survivor 1│ │
│  │  All new objects     │  │  (S0/From) │ │ (S1/To)  │ │
│  │  allocated here      │  │            │ │          │ │
│  └──────────────────────┘  └────────────┘ └──────────┘ │
│  ~80% of young gen          ~10%            ~10%        │
└────────────────────────────────────────────────────────┘

Old Generation / Tenured Space (typically 2/3 of heap):
┌────────────────────────────────────────────────────────┐
│                                                         │
│  Long-lived objects promoted from Young Generation      │
│  Collected less frequently (Major/Full GC)              │
│                                                         │
└────────────────────────────────────────────────────────┘
```

### 5.4 Minor GC — Young Generation Collection (Frequent, Fast)

```
STEP 1: Eden fills up → Minor GC triggered

STEP 2: GC traces from roots through Eden + Survivor (From)
        Live objects marked. Dead objects (unreachable) identified.

STEP 3: Copying collection
        Live objects copied to Survivor (To) space
        Dead objects in Eden and Survivor (From) are reclaimed

STEP 4: Swap roles
        Old "To" becomes new "From"
        Old "From" (now empty) becomes new "To"

STEP 5: Age tracking
        Each surviving object's age counter incremented
        When age reaches threshold (default: 15) → promoted to Old Gen

STEP 6: Large objects bypass Young Gen entirely
        Allocated directly in Old Gen (configurable with -XX:PretenureSizeThreshold)
```

**Why copy collection?**
- No fragmentation — live objects are compacted into a clean contiguous area
- Fast — only live objects are touched (if most objects die, very little copying)
- No marking overhead on dead objects

### 5.5 Major GC / Full GC — Old Generation Collection (Infrequent, Slow)

When the Old Generation fills up, a **Major GC** runs. This is much more expensive
because it must collect a larger space with more live objects.

A **Full GC** collects both Young AND Old Generation simultaneously.

**Stop-The-World (STW) pauses:** During certain GC phases, all application threads are
paused. This is why you see request latency spikes during GC — the application literally
stops for the GC to safely examine memory.

---

## 6. GC Algorithms — How Modern JVMs Collect Garbage

### 6.1 Serial GC (`-XX:+UseSerialGC`)

- Single-threaded collection — one CPU does all GC work
- Stop-The-World for all GC phases
- Simple, no overhead for thread coordination
- **Use when:** Single-CPU machines, small heaps (<100MB), batch jobs where pauses are acceptable

### 6.2 Parallel GC (`-XX:+UseParallelGC`) — Default in Java 8

- Multiple threads do GC work in parallel
- Still Stop-The-World — but STW pause is shorter because multiple CPUs work simultaneously
- Optimizes for **throughput** — maximizes total application work done
- **Use when:** Batch processing, offline computation where throughput matters more than latency

```
STW Pause (Parallel GC with 4 GC threads):
App threads: ━━━━━━━━[PAUSED]━━━━━━━━━━━━
GC Thread 1:         ████████
GC Thread 2:         ████████
GC Thread 3:         ████████
GC Thread 4:         ████████
                     Faster pause — 4 threads working simultaneously
```

### 6.3 CMS — Concurrent Mark Sweep (`-XX:+UseConcMarkSweepGC`) — Deprecated Java 9+

Attempts to do most GC work **concurrently** with application threads (no STW):

```
Phases:
1. Initial Mark    (STW — very short)  — mark GC roots only
2. Concurrent Mark (concurrent)        — trace all reachable objects with app running
3. Remark          (STW — short)       — fix marks changed during concurrent phase
4. Concurrent Sweep(concurrent)        — reclaim dead objects with app running
```

**Problem:** Does not compact memory. Old Gen becomes fragmented over time.
Eventually causes promotion failure → Fall back to Full STW GC.

### 6.4 G1GC — Garbage First (`-XX:+UseG1GC`) — Default Java 9–21+

G1 is the default GC in modern Java. It takes a fundamentally different approach:
instead of fixed Eden/Survivor/Old regions, it divides the heap into **equal-sized
regions** (typically 1–32MB each) and dynamically assigns them as Eden, Survivor, or Old.

```
G1 Heap — N regions (e.g., 2048 regions of 2MB each for a 4GB heap):

┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
│E │E │S │O │O │H │E │S │O │E │O │O │  E=Eden, S=Survivor,
├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤  O=Old, H=Humongous
│O │O │E │E │O │O │E │S │E │O │E │O │  (large objects)
├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤
│H │H │O │O │E │O │O │E │O │S │O │E │  Regions are dynamically
└──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘  reassigned as needed
```

**G1 Key Innovation — Predicted Pause Time:**
```java
-XX:MaxGCPauseMillis=200   // target: keep pauses under 200ms
```
G1 collects the regions with the most garbage first (hence "Garbage First") to meet
the pause time goal. It doesn't collect everything — just enough.

**G1 Collection Phases:**
1. **Young-only GC:** Evacuates Eden regions to Survivor/Old — concurrent and STW
2. **Concurrent Marking:** Finds all live objects concurrently
3. **Mixed GC:** Collects selected Old regions with most garbage + all Young regions
4. **Full GC (last resort):** Single-threaded, STW — avoid this

**G1 is best for:** Most production applications. It balances throughput and latency.

### 6.5 ZGC (`-XX:+UseZGC`) — Ultra-Low Latency (Java 11+, Production-ready Java 15+)

ZGC performs almost all work concurrently. Maximum STW pause: a few milliseconds
**regardless of heap size** (even 1TB heaps).

**How it achieves this:** Uses **colored pointers** — metadata bits in the object
reference itself — to track GC state. Uses **load barriers** — tiny code injected by
the JIT at every object read — to do concurrent relocation.

```
ZGC pause times: < 1ms–10ms regardless of heap size
G1GC pause times: 10ms–200ms depending on heap size
ParallelGC pauses: 100ms–seconds depending on heap size
```

**Use when:** Applications requiring sub-millisecond latency — trading systems,
real-time systems, large-memory applications.

### 6.6 Shenandoah (`-XX:+UseShenandoahGC`) — (Java 12+, RedHat contribution)

Similar goal to ZGC — concurrent collection with very low pauses. Also performs
concurrent compaction (ZGC does too since Java 16). Both are excellent choices for
low-latency requirements.

### GC Algorithm Comparison

| GC          | Default  | Pause Type     | Pause Length | Throughput | Best For               |
|-------------|----------|----------------|--------------|------------|------------------------|
| SerialGC    | No       | Full STW       | Long         | Low        | Small apps, single CPU |
| ParallelGC  | Java 8   | Full STW       | Medium       | High       | Batch, throughput-first|
| CMS         | No (dep) | Mostly conc.   | Short        | Medium     | Deprecated             |
| G1GC        | Java 9+  | Mostly STW     | Configurable | Good       | Most production apps   |
| ZGC         | No       | Near-zero STW  | <10ms        | Good       | Low-latency, large heap|
| Shenandoah  | No       | Near-zero STW  | <10ms        | Good       | Low-latency            |

---

## 7. GC Tuning Flags — The Most Important Ones

```bash
# Heap sizing
-Xms512m                     # initial heap size
-Xmx2g                       # maximum heap size
-XX:NewRatio=2               # Old/Young ratio (2 = Old is 2x Young = 2/3 Old, 1/3 Young)
-XX:NewSize=512m             # explicit Young Gen size
-XX:SurvivorRatio=8          # Eden/Survivor ratio (8 = Eden is 8x Survivor = 80% Eden)

# GC selection
-XX:+UseG1GC                 # use G1 (default Java 9+)
-XX:+UseZGC                  # use ZGC
-XX:+UseParallelGC           # use Parallel GC

# G1-specific
-XX:MaxGCPauseMillis=200     # target max pause (G1 tries to meet this)
-XX:G1HeapRegionSize=4m      # size of each G1 region

# Metaspace
-XX:MetaspaceSize=128m       # initial metaspace size
-XX:MaxMetaspaceSize=256m    # cap metaspace growth

# GC logging (Java 9+)
-Xlog:gc*:file=gc.log:time,uptime,level,tags
# Java 8:
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:gc.log

# Thread stack
-Xss512k                     # stack size per thread

# Debugging
-XX:+HeapDumpOnOutOfMemoryError       # dump heap on OOM
-XX:HeapDumpPath=/tmp/heap.hprof      # where to write dump
```

---

## 8. Reading GC Logs — Understanding What's Happening

Enable GC logging in Java 9+:
```
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Sample G1GC log output:
```
[2.456s][info][gc] GC(3) Pause Young (Normal) (G1 Evacuation Pause)
         Eden regions: 24→0(24)      ← all Eden regions collected
         Survivor regions: 2→2(3)    ← 2 survivor regions remain
         Old regions: 4→4            ← Old Gen unchanged
         Humongous regions: 0→0
         Metaspace: 8192K(8448K)→8192K(8448K)
         25M→4M(256M)                ← heap before→after(total)
         6.234ms                     ← pause duration
```

**What to look for:**
- **Pause duration:** Should stay within your SLA. Spikes indicate GC pressure.
- **Heap before→after:** Large difference = good (much garbage collected). Small = problem.
- **Frequency:** Minor GC every few seconds is normal. Frequent Full GC = memory pressure.
- **Old Gen growth:** If Old Gen keeps growing between Full GCs → memory leak.

---

## 9. JIT Compilation — Making Java Fast

The JVM starts by **interpreting** bytecode (slow but immediate). The **JIT compiler**
monitors running code and compiles hot methods to native machine code (fast).

### The Two-Tier JIT in HotSpot

Java's HotSpot JVM uses two JIT compilers:

```
Execution stages for a method:

Level 0: Interpreter
  - Execute bytecode directly
  - Profile which methods are called most
  - Fast startup, slow execution

Level 1–3: C1 Compiler (Client Compiler)
  - Quick compilation with limited optimization
  - Produces decent native code fast
  - Used for methods called 1,500+ times

Level 4: C2 Compiler (Server Compiler)
  - Aggressive optimization — inlining, escape analysis, loop unrolling
  - Slow to compile but produces fastest native code
  - Used for methods called 10,000+ times (configurable)
```

### Key JIT Optimizations

**Inlining:** Replace a method call with the body of the called method. Eliminates
method call overhead and opens up further optimizations:

```java
// Original:
int result = Math.abs(x);

// After inlining (conceptually):
int result = x < 0 ? -x : x;   // no method call at all
```

**Escape Analysis:** Determine if an object "escapes" the current method (is stored in
a field, returned, passed to another thread). If not, the JVM can:
- **Stack allocation:** Allocate the object on the stack instead of the heap (no GC needed)
- **Scalar replacement:** Replace the object with its individual fields (no allocation at all)

```java
// This Point object may never be heap-allocated after JIT optimization:
public int distance(int x1, int y1, int x2, int y2) {
    Point p = new Point(x2-x1, y2-y1);   // does not escape — may be stack allocated
    return (int) Math.sqrt(p.x*p.x + p.y*p.y);
}
```

**Loop Unrolling:** Replace a loop with repeated inline copies of the body to reduce
branch prediction overhead:
```java
// Original:
for (int i = 0; i < 4; i++) arr[i] *= 2;

// After unrolling:
arr[0] *= 2; arr[1] *= 2; arr[2] *= 2; arr[3] *= 2;
```

**Dead Code Elimination:** If a branch is never taken, the JIT removes it. This is why
benchmarks must use the result — a benchmark that produces unused output may be compiled
to do nothing!

### Why Java Gets Faster Over Time

Long-running Java applications (like servers) keep getting faster because:
1. The JIT identifies more and more hot spots
2. Inlining and optimization improve over time
3. The JIT can re-optimize based on live profiling data (deoptimize and recompile if behavior changes)

This is why Java servers have a **warmup period** — the first few minutes of traffic
while JIT compilation ramps up.

---

## 10. Memory Leaks in Java — They Do Happen

Java has GC, but memory leaks are still possible. They occur when objects are kept
**reachable** (via live references) but are no longer needed.

### Common Memory Leak Patterns

**Pattern 1: Growing static collections**
```java
public class Cache {
    private static final Map<String, Object> CACHE = new HashMap<>();

    public static void add(String key, Object value) {
        CACHE.put(key, value);   // objects added, never removed → infinite growth
    }
}
```
Fix: Use `LinkedHashMap` with eviction, `WeakHashMap`, or a proper cache library (Caffeine, Guava).

**Pattern 2: Listeners not deregistered**
```java
eventBus.register(this);    // registers listener
// object is never unregistered
// eventBus holds a reference → this object can never be GC'd
```
Fix: Always deregister listeners. Use weak references for listeners.

**Pattern 3: ThreadLocal not cleaned up**
```java
ThreadLocal<BigObject> local = new ThreadLocal<>();
local.set(new BigObject());   // stored in thread
// If thread is pooled (ExecutorService), BigObject survives forever
```
Fix: Always call `local.remove()` in a `finally` block.

**Pattern 4: Inner class holding outer class reference**
```java
class Outer {
    class Inner {   // non-static inner class implicitly holds reference to Outer
        void doWork() { /* ... */ }
    }
}
// If Inner object lives longer than Outer, Outer cannot be GC'd
```
Fix: Make inner class `static` if it doesn't need the outer reference.

---

## 11. Common Mistakes and Misconceptions

| Misconception                             | Reality                                                        |
|-------------------------------------------|----------------------------------------------------------------|
| "GC prevents all memory leaks"            | Memory leaks still happen when live references accumulate      |
| "Calling System.gc() runs GC immediately" | It is only a hint — JVM may ignore it                         |
| "Finalize() is reliable cleanup"          | Deprecated in Java 9; timing is non-deterministic; never rely on it |
| "PermGen = Metaspace"                     | PermGen (Java 7-) used JVM heap; Metaspace (Java 8+) uses native memory |
| "Small heap = faster GC"                  | Too small heap → frequent GC → more pauses, less throughput   |
| "Java 8 = current default GC is G1"      | Java 8 default is ParallelGC; G1 became default in Java 9     |
| "All GC pauses are equal"                 | Minor GC: milliseconds; Full GC: hundreds of milliseconds/seconds |

---

## 12. Best Practices

1. **Set `-Xms` equal to `-Xmx`** in production to avoid heap resizing pauses and
   to give the OS a stable memory footprint.

2. **Always enable GC logging** in production (`-Xlog:gc*`). When a problem happens,
   you want the data. Adding logging after the fact is too late.

3. **Enable heap dump on OOM:** `-XX:+HeapDumpOnOutOfMemoryError`. A heap dump lets
   you use tools like Eclipse MAT or VisualVM to find what's consuming memory.

4. **Profile before optimizing.** Don't tune GC settings blindly. Use JVisualVM,
   Java Flight Recorder, or GCeasy.io to understand actual GC behavior first.

5. **Avoid excessive object creation** in hot paths — especially in tight loops.
   Prefer reusing objects, using primitives, and using StringBuilder over String `+`.

6. **Make objects short-lived or long-lived** — not medium-lived. Objects that survive
   a few Minor GCs but aren't truly long-lived clog the Survivor space and cause premature
   promotion to Old Gen, increasing Full GC frequency.

7. **Use `WeakReference` or `SoftReference`** for caches:
   - `WeakReference<T>` — collected whenever GC runs
   - `SoftReference<T>` — collected only when JVM is low on memory

---

## 13. Real-World Use Cases

- **Metaspace tuning** → Apps with dynamic class generation (Groovy, reflection-heavy
  frameworks) need explicit `-XX:MaxMetaspaceSize` to prevent runaway memory growth
- **G1GC tuning** → Spring Boot apps with `-XX:MaxGCPauseMillis=100` for latency-sensitive APIs
- **ZGC** → Financial trading systems, real-time bidding where >10ms pause is unacceptable
- **Custom ClassLoader** → OSGi containers, hot-reload in dev mode, loading plugins at runtime
- **GC log analysis** → Diagnosing why a production server slows down every ~30 minutes
- **Heap dump analysis** → Finding memory leaks in long-running services
- **Escape analysis** → Why some high-performance code avoids object creation (allocates on stack)

---

## 14. Common Interview Questions

**Q1: What are the JVM runtime data areas?**
> Method Area (Metaspace in Java 8+) — class definitions and static variables, shared.
> Heap — all object instances, shared, GC-managed.
> JVM Stack — one per thread, holds stack frames with local variables and operand stack.
> PC Register — one per thread, current instruction address.
> Native Method Stack — one per thread, for native C/C++ calls via JNI.

**Q2: Explain the class loading lifecycle.**
> Five steps: Loading (read .class bytes, create Class object), Verification (bytecode
> safety check), Preparation (allocate static fields, set defaults), Resolution (replace
> symbolic references with direct references), Initialization (run static initializers,
> assign static field values).

**Q3: What is the parent delegation model in class loading?**
> When a class loader is asked to load a class, it first delegates to its parent.
> The parent delegates to its parent. Only if no parent can load the class does the
> current loader try. Bootstrap loads core Java classes, Extension loads JDK extensions,
> Application loads classpath classes. This ensures core classes are always trusted versions.

**Q4: What is generational garbage collection and why does it exist?**
> Generational GC divides the heap into Young and Old generations. New objects are
> allocated in the Young generation (Eden space). Because most objects die young
> (the weak generational hypothesis), collecting only the Young generation (Minor GC)
> is fast and reclaims most garbage. Long-lived objects are promoted to Old generation
> and collected less frequently (Major GC).

**Q5: What is the difference between Minor GC, Major GC, and Full GC?**
> Minor GC collects only the Young Generation — fast, frequent, milliseconds.
> Major GC collects the Old Generation — slower, less frequent.
> Full GC collects the entire heap (Young + Old + Metaspace) — most expensive,
> causes the longest Stop-The-World pause. Full GC is often a sign of memory pressure.

---

## 15. Tricky Interview Questions

**Q: Can an object be garbage collected while one of its methods is executing?**
> No. While a method is executing on an object, the thread's stack holds a reference
> to the object (the implicit `this` parameter). Since GC roots include all active stack
> frames, the object is reachable and cannot be collected.

**Q: What is the difference between `WeakReference` and `SoftReference`?**
> `WeakReference<T>` — the referenced object is collected on the next GC cycle when
> no strong references exist. Suitable for canonicalization mappings, listener registries.
> `SoftReference<T>` — the JVM guarantees to clear it before throwing `OutOfMemoryError`.
> Suitable for memory-sensitive caches — data is kept as long as memory allows.

**Q: Why did Java replace PermGen with Metaspace?**
> PermGen was a fixed-size area inside the JVM heap. With heavy use of dynamic class
> generation (reflection, proxies, JRebel, Groovy), it filled up and caused
> `OutOfMemoryError: PermGen space`. Metaspace uses native OS memory, auto-grows by
> default, and only throws OOM if the entire OS runs out of memory.

**Q: What happens if the Survivor space is too small?**
> Objects that survive a Minor GC but don't fit in Survivor are **prematurely promoted**
> to Old Generation (premature promotion / early tenuring). The Old Gen fills up faster,
> triggering Major/Full GC more often. Symptom: frequent Full GCs despite available heap.
> Fix: increase Young Gen size (`-XX:NewSize`) or decrease `SurvivorRatio`.

**Q: Explain the stop-the-world pause. Why can't GC always run concurrently?**
> During some GC phases, the JVM must pause all application threads to get a consistent
> snapshot of object references. If application threads run while GC traces references,
> they could modify the reference graph (create new objects, null out references) making
> it impossible for GC to accurately determine what is live. Modern GCs (G1, ZGC) minimize
> STW to only brief initial-mark and remark phases, doing most tracing concurrently.

---

## 16. Small Coding Exercises

1. Write code that demonstrates the class initialization order:
   - Class `A` has a static block printing "A static block" and a static field `X = computeX()`
   - Class `B extends A` has a static block printing "B static block"
   - Print which messages appear and in what order when `new B()` is created

2. Demonstrate a memory leak via a static collection:
   - Create a class with a `static List<byte[]>` (acts as a cache)
   - Add 1MB arrays in a loop without any eviction
   - Observe `OutOfMemoryError`
   - Fix it: change to a bounded cache (limit to 10 entries, remove oldest when full)

3. Write a simple custom `ClassLoader` that loads a class from a byte array:
   - Create a `HelloWorld.class` bytes array (or load from file)
   - Implement `findClass()` to define it
   - Use reflection to instantiate and call a method on it

4. Write code that forces promotion from Young to Old Generation:
   - Create many short-lived objects to trigger Minor GCs
   - Create a few objects that are held in a list (preventing collection)
   - Use `-Xlog:gc*` and observe promotion in GC logs

5. Demonstrate `WeakReference`:
   ```java
   WeakReference<byte[]> weakRef = new WeakReference<>(new byte[1024 * 1024]);
   System.out.println("Before GC: " + weakRef.get());   // not null
   System.gc();
   System.out.println("After GC:  " + weakRef.get());   // may be null
   ```
   Run multiple times and explain the non-determinism.

6. Write a benchmark to observe JIT warmup:
   - Method: compute sum of 1 million integers
   - Run in a loop 100 times, recording time for each iteration
   - Print times — observe how execution time decreases as JIT optimizes

---

## 17. Summary and Revision Points

| Concept                       | Key Point                                                                            |
|-------------------------------|--------------------------------------------------------------------------------------|
| Method Area / Metaspace       | Class definitions, static vars, constant pool — shared; native memory in Java 8+    |
| Heap                          | All objects; Young + Old Gen; GC managed; shared across threads                     |
| JVM Stack                     | One per thread; stack frames (locals, operand stack, return addr)                   |
| PC Register                   | One per thread; current bytecode instruction address                                 |
| Class loading lifecycle       | Loading → Verification → Preparation → Resolution → Initialization                  |
| Preparation vs Initialization | Preparation: default values. Initialization: your code (static blocks + assignments) |
| Parent delegation model       | Delegate to parent first — security + consistency                                    |
| GC roots                      | Active stack frames, static fields, JNI refs — starting points for reachability trace|
| Weak generational hypothesis  | Most objects die young — basis for generational GC design                            |
| Eden space                    | All new objects allocated here; collected frequently (Minor GC)                      |
| Survivor spaces               | Live objects from Eden copied here; aged until promotion threshold                   |
| Old Generation                | Long-lived objects; collected by Major/Full GC                                       |
| Minor GC                      | Young Gen only; fast (milliseconds); copying collection; no fragmentation            |
| Full GC                       | Entire heap; slow (hundreds of ms); sign of memory pressure                          |
| G1GC                          | Default Java 9+; region-based; pause-time target; Garbage First strategy             |
| ZGC / Shenandoah              | Near-zero STW pauses; concurrent relocation; for latency-sensitive apps              |
| JIT C1 / C2                   | C1: fast compile, good code. C2: slow compile, best optimized code. Two-tier         |
| Inlining                      | Replace method call with body — reduces call overhead, enables further optimization  |
| Escape analysis               | Objects that don't escape may be stack-allocated — zero GC overhead                  |
| Memory leaks in Java          | Live references accumulating — static collections, unremoved listeners, ThreadLocal  |

---

## What's Coming in Phase 15

Phase 15 covers the final advanced topics:
- **Reflection** — inspecting and modifying class structure at runtime
- **Annotations** — built-in annotations, custom annotations, retention policies
- **Serialization** — `Serializable`, `serialVersionUID`, `transient`, Java vs JSON serialization
- **I/O and NIO** — `File`, `Path`, `Files`, byte streams, character streams, `NIO` channels and buffers
- **Design Patterns** — Singleton, Factory, Builder, Observer, Strategy, Proxy, Decorator
- **Best Practices** — SOLID principles, clean code, immutability, defensive programming

**Before moving to Phase 15:**
Complete the 6 exercises in Section 16. Exercise 6 (JIT warmup benchmark) is particularly
insightful — you will actually see the JVM getting faster in real time.
Share your answers when ready.
