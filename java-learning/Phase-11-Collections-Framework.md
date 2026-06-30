# Phase 11: Collections Framework — List, Set, Map, Queue & Iterators

---

## Why This Phase Matters

The Collections Framework is the most used API in all of Java. Every Java program of
any real complexity uses it. Arrays alone are not enough:

- What if you need a collection that grows dynamically?
- What if you need guaranteed uniqueness of elements?
- What if you need fast lookup by key?
- What if you need elements sorted automatically?

The Collections Framework answers all of these. But most developers use it without
understanding:

- **How `HashMap` works internally** — hash buckets, collisions, load factor, rehashing
- **Why `ArrayList` is fast for access but slow for insertion**
- **Why `LinkedList` is rarely the right choice** despite what textbooks say
- **How `TreeMap` maintains sorted order** — Red-Black tree internals
- **Why `HashSet` is backed by `HashMap`** and what that means
- **The `Comparable` vs `Comparator` contract** and when each applies

These internals appear constantly in interviews and explain real performance problems in
production code.

---

## 1. Goal of This Phase

By the end of Phase 11, you will be able to:

- Navigate the full `Collection` and `Map` hierarchy
- Choose the right implementation for a given use case
- Explain the internal mechanics of `ArrayList`, `HashMap`, `LinkedList`, `TreeMap`
- Implement `Comparable` and `Comparator` for custom ordering
- Use `Iterator` and `ListIterator` correctly
- Avoid `ConcurrentModificationException`
- Analyze time complexity for operations on each collection type

---

## 2. The Collection Hierarchy

```
java.lang.Iterable
      │
      └── java.util.Collection
                │
                ├── List (ordered, allows duplicates, index-based)
                │     ├── ArrayList
                │     ├── LinkedList
                │     ├── Vector (legacy, synchronized)
                │     └── Stack  (legacy, use Deque instead)
                │
                ├── Set  (no duplicates)
                │     ├── HashSet        (no order)
                │     ├── LinkedHashSet  (insertion order)
                │     └── TreeSet        (sorted order)
                │
                └── Queue (FIFO — first in, first out)
                      ├── LinkedList
                      ├── PriorityQueue  (natural/comparator order)
                      └── Deque  (double-ended queue)
                            ├── ArrayDeque  (preferred stack/queue)
                            └── LinkedList

java.util.Map  (key-value pairs — NOT a Collection)
      ├── HashMap           (no order)
      ├── LinkedHashMap     (insertion order)
      ├── TreeMap           (sorted by key)
      ├── Hashtable         (legacy, synchronized)
      └── ConcurrentHashMap (thread-safe, modern)
```

---

## 3. List — Ordered, Index-Based, Allows Duplicates

### ArrayList

The most commonly used collection in Java.

**Internal structure:** A dynamically resizing array (`Object[]`) internally.

```java
List<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Charlie");
names.add(1, "Dave");   // insert at index 1 — shifts elements right

System.out.println(names);         // [Alice, Dave, Bob, Charlie]
System.out.println(names.get(2));  // Bob
names.remove(0);                   // removes by index
names.remove("Bob");               // removes by value (first occurrence)
```

### How ArrayList Works Internally

```
Initial capacity: 10 (default)

After adding elements:
┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
│ A  │ B  │ C  │    │    │    │    │    │    │    │
└────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
  0    1    2    3    4    5    6    7    8    9
  size=3, capacity=10

When capacity is exceeded (11th element added):
→ New array created with capacity = old capacity × 1.5 (approx)
→ All existing elements copied to new array
→ Old array eligible for GC
```

### ArrayList Time Complexity

| Operation           | Time Complexity | Reason                                           |
|---------------------|-----------------|--------------------------------------------------|
| `get(index)`        | O(1)            | Direct array index access                        |
| `add(element)`      | O(1) amortized  | Append to end; occasional resize is O(n)         |
| `add(index, elem)`  | O(n)            | Shifts all elements after index to the right     |
| `remove(index)`     | O(n)            | Shifts all elements after index to the left      |
| `contains(elem)`    | O(n)            | Linear scan                                      |
| `size()`            | O(1)            | Stored as a field                                |

**Pre-sizing ArrayList when size is known:**
```java
List<String> list = new ArrayList<>(10000);   // avoids multiple resize operations
```

### LinkedList

A doubly-linked list — each node holds the element, a reference to the next node,
and a reference to the previous node.

```
null ← [Alice] ↔ [Bob] ↔ [Charlie] → null
          ↑                   ↑
         head                tail
```

```java
List<String> linked = new LinkedList<>();
linked.add("Alice");
linked.add("Bob");
linked.addFirst("Zara");   // O(1) — add to head
linked.addLast("Dave");    // O(1) — add to tail
```

### LinkedList Time Complexity

| Operation           | Time Complexity | Reason                                             |
|---------------------|-----------------|----------------------------------------------------|
| `get(index)`        | O(n)            | Must traverse from head or tail to index           |
| `add(first/last)`   | O(1)            | Direct head/tail pointer update                    |
| `add(index, elem)`  | O(n)            | Must find the node at index first (traverse)       |
| `remove(first/last)`| O(1)            | Direct head/tail pointer update                    |
| `contains(elem)`    | O(n)            | Linear scan                                        |

### ArrayList vs LinkedList — The Real Story

```
                    ArrayList       LinkedList
Random access:        O(1)            O(n)       ← ArrayList wins heavily
Add to end:           O(1)*           O(1)       ← Same
Add to middle:        O(n)            O(n)       ← Same (LinkedList must find position)
Memory overhead:      Low             High       ← Each node has 2 extra references
Cache performance:    Excellent       Poor       ← Array is contiguous in memory

* amortized
```

**The myth:** "Use LinkedList when you insert/delete in the middle frequently."
**The reality:** LinkedList's `get(index)` to find the position is O(n) anyway.
For most real workloads, `ArrayList` is faster due to CPU cache locality
(contiguous memory = fewer cache misses).

**Use `LinkedList` when:** You need efficient `addFirst()`/`removeFirst()` for queue/deque
operations. Even then, `ArrayDeque` is usually faster.

---

## 4. Set — No Duplicates

### HashSet

Backed internally by a `HashMap`. Each element is stored as a key in the backing map
with a dummy constant as the value.

```java
Set<String> set = new HashSet<>();
set.add("Apple");
set.add("Banana");
set.add("Apple");   // duplicate — silently ignored
System.out.println(set.size());  // 2
System.out.println(set.contains("Banana"));  // true — O(1)
```

**Time complexity:** add O(1), contains O(1), remove O(1) — all amortized.
**No order guaranteed** — iteration order is unpredictable.

**Critical requirement:** For objects stored in `HashSet`, `equals()` and `hashCode()`
MUST be correctly overridden (Phase 8 contract). Without it, duplicates are not detected.

### LinkedHashSet

Extends `HashSet` but maintains a doubly-linked list connecting elements in
**insertion order**.

```java
Set<String> linked = new LinkedHashSet<>();
linked.add("Banana");
linked.add("Apple");
linked.add("Cherry");
System.out.println(linked);   // [Banana, Apple, Cherry] — insertion order preserved
```

**Use when:** You need O(1) operations AND predictable iteration order.

### TreeSet

Uses a Red-Black tree internally. Elements are stored in **sorted (natural) order**.

```java
Set<Integer> tree = new TreeSet<>();
tree.add(5);
tree.add(2);
tree.add(8);
tree.add(1);
System.out.println(tree);   // [1, 2, 5, 8] — always sorted

// NavigableSet methods
System.out.println(tree.first());   // 1
System.out.println(tree.last());    // 8
System.out.println(tree.floor(6));  // 5 — largest element ≤ 6
System.out.println(tree.ceiling(6));// 8 — smallest element ≥ 6
```

**Time complexity:** add O(log n), contains O(log n), remove O(log n).

**Requirement:** Elements must either implement `Comparable` or a `Comparator` must be
provided. Custom objects need natural ordering defined.

---

## 5. HashMap — The Most Important Collection to Understand Internally

### How HashMap Works Internally

A `HashMap` stores key-value pairs. The internal structure is an **array of buckets**,
where each bucket is a linked list (or a Red-Black tree in Java 8+).

**Step-by-step `put(key, value)`:**

```
1. Compute key.hashCode()
2. Apply a mixing function: hash = (h = key.hashCode()) ^ (h >>> 16)
   (spreads bits to reduce collisions)
3. bucket index = hash & (capacity - 1)   (modulo by capacity)
4. Check if bucket is empty → store entry directly
   If not empty → check each entry's key with .equals()
   If found → update value
   If not found → add to bucket chain (collision)
```

```
HashMap internal structure (capacity = 16):

buckets:
┌────┐
│ 0  │ → null
├────┤
│ 1  │ → [key="Alice", value=30] → null
├────┤
│ 2  │ → [key="Bob", value=25] → [key="Charlie", value=35] → null  ← collision!
├────┤
│ 3  │ → null
├────┤
│ .. │   ...
└────┘
```

### Collision Handling in Java 8+

When a bucket's chain exceeds **8 entries** (TREEIFY_THRESHOLD), the linked list is
converted to a **Red-Black tree** for that bucket. This changes worst-case lookup from
O(n) to O(log n) for that bucket.

```
Bucket < 8 entries:  linked list   → O(n) traversal
Bucket ≥ 8 entries:  Red-Black tree → O(log n) traversal
```

### Load Factor and Rehashing

- **Load factor** = size / capacity (default 0.75 = 75%)
- When load factor is exceeded, the HashMap **doubles its capacity** and **rehashes all entries**
- Rehashing is O(n) — expensive

```java
// Default: capacity=16, load factor=0.75
// Rehash triggers when size > 16 × 0.75 = 12 entries

// Pre-sizing to avoid rehashing when size is known
Map<String, Integer> map = new HashMap<>(expectedSize * 2);
```

### Why the Default Load Factor is 0.75

It is a compromise between space and time:
- Lower load factor (e.g., 0.5) → fewer collisions, faster lookups, but more memory wasted
- Higher load factor (e.g., 0.9) → more collisions, slower lookups, less memory wasted
- 0.75 is empirically the sweet spot for most workloads

### HashMap Key Requirements

For a key to work correctly in `HashMap`:
1. `hashCode()` must be implemented (same object = same hash, always)
2. `equals()` must be implemented (determines key equality)
3. The key must not change after being inserted — if a key's `hashCode()` changes,
   the entry becomes unretrievable (lost in a different bucket)

**This is why immutable objects make the best HashMap keys.** `String`, `Integer`,
and other immutable types are ideal because their hash codes never change.

### HashMap Operations

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob",   87);
scores.put("Alice", 98);   // updates existing key — previous value (95) is replaced

scores.get("Bob");          // 87
scores.get("Dave");         // null — key doesn't exist
scores.getOrDefault("Dave", 0);  // 0 — safe default instead of null

scores.containsKey("Alice");  // true
scores.containsValue(87);     // true

scores.putIfAbsent("Carol", 91);  // adds only if key not present

scores.remove("Bob");          // removes entry
scores.remove("Alice", 95);    // removes ONLY if value matches — returns false (value is 98)

// Iterating
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}

scores.forEach((key, value) -> System.out.println(key + " = " + value));
```

### HashMap Time Complexity

| Operation        | Average  | Worst Case | Reason                                    |
|------------------|----------|------------|-------------------------------------------|
| `put(k, v)`      | O(1)     | O(n)       | O(n) if all keys hash to same bucket      |
| `get(k)`         | O(1)     | O(n)       | Same — Java 8 improves worst to O(log n)  |
| `remove(k)`      | O(1)     | O(n)       | Same                                      |
| `containsKey(k)` | O(1)     | O(n)       | Same                                      |

### LinkedHashMap

Extends `HashMap` but maintains a doubly-linked list of entries in **insertion order**
(or access order for LRU cache implementation):

```java
Map<String, Integer> linked = new LinkedHashMap<>();
linked.put("Banana", 2);
linked.put("Apple",  1);
linked.put("Cherry", 3);

for (String key : linked.keySet()) {
    System.out.print(key + " ");  // Banana Apple Cherry — insertion order
}
```

**LRU Cache using LinkedHashMap:**
```java
// accessOrder=true → moves accessed entry to tail → head = least recently used
Map<String, Integer> lruCache = new LinkedHashMap<>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Integer> eldest) {
        return size() > 100;   // evict when cache exceeds 100 entries
    }
};
```

### TreeMap

Uses a **Red-Black tree**. Keys are maintained in **sorted order** by natural ordering
or a provided `Comparator`.

```java
Map<String, Integer> tree = new TreeMap<>();
tree.put("Banana", 2);
tree.put("Apple",  1);
tree.put("Cherry", 3);

System.out.println(tree);         // {Apple=1, Banana=2, Cherry=3} — sorted by key

tree.firstKey();                  // "Apple"
tree.lastKey();                   // "Cherry"
tree.headMap("Banana");           // {Apple=1} — keys less than "Banana"
tree.tailMap("Banana");           // {Banana=2, Cherry=3} — keys >= "Banana"
tree.subMap("Apple", "Cherry");   // {Apple=1, Banana=2} — exclusive end
```

**Time complexity:** All operations O(log n).

---

## 6. Queue and Deque

### Queue — FIFO

```java
Queue<String> queue = new LinkedList<>();
queue.offer("First");    // add to tail — preferred over add() (returns false on failure)
queue.offer("Second");
queue.offer("Third");

queue.peek();            // "First" — look at head without removing
queue.poll();            // "First" — remove and return head (returns null if empty)
queue.poll();            // "Second"
```

### PriorityQueue

Elements are dequeued in **priority order** (natural ordering or custom `Comparator`):

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(); // min-heap by default
pq.offer(5);
pq.offer(1);
pq.offer(3);

System.out.println(pq.poll()); // 1 — smallest first
System.out.println(pq.poll()); // 3
System.out.println(pq.poll()); // 5

// Max-heap — largest first
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
```

**Internal structure:** A binary heap (array-based). `poll()` always returns the minimum
(or maximum for max-heap). Time: `offer()` O(log n), `poll()` O(log n), `peek()` O(1).

### ArrayDeque — The Preferred Stack and Queue

A resizable array-based double-ended queue. Faster than `LinkedList` for both
stack and queue operations due to better cache locality:

```java
Deque<String> deque = new ArrayDeque<>();

// Use as Stack (LIFO)
deque.push("A");     // addFirst
deque.push("B");
deque.push("C");
deque.pop();         // "C" — removeFirst

// Use as Queue (FIFO)
deque.offer("X");    // addLast
deque.offer("Y");
deque.poll();        // "X" — removeFirst
```

**Rule:** Prefer `ArrayDeque` over `Stack` (legacy, synchronized) and over `LinkedList`
for queue/stack use cases.

---

## 7. Comparable vs Comparator — Custom Ordering

### Comparable — Natural Ordering (Built Into the Class)

`Comparable<T>` defines the **natural ordering** of a class. Implement it when objects
have an inherent "natural" sort order:

```java
public class Employee implements Comparable<Employee> {
    private String name;
    private double salary;

    @Override
    public int compareTo(Employee other) {
        // negative → this comes first
        // zero     → equal
        // positive → other comes first
        return Double.compare(this.salary, other.salary);  // sort by salary ascending
    }
}

List<Employee> employees = new ArrayList<>();
// ... add employees
Collections.sort(employees);   // uses compareTo — natural ordering (by salary)
```

**Contract:** The natural ordering should be consistent with `equals()`.
If `a.compareTo(b) == 0`, then `a.equals(b)` should ideally be `true`.

### Comparator — External Custom Ordering

`Comparator<T>` defines an **external ordering** without modifying the class.
Use when:
- You need multiple different orderings for the same class
- You cannot modify the class (third-party)
- You want a one-off ordering

```java
// Sort by name
Comparator<Employee> byName = Comparator.comparing(Employee::getName);

// Sort by salary descending
Comparator<Employee> bySalaryDesc = Comparator.comparingDouble(Employee::getSalary)
                                               .reversed();

// Sort by department, then by salary descending
Comparator<Employee> byDeptThenSalary =
    Comparator.comparing(Employee::getDepartment)
              .thenComparingDouble(Employee::getSalary)
              .reversed();

List<Employee> employees = new ArrayList<>();
employees.sort(byName);                           // sort in-place
List<Employee> sorted = employees.stream()
    .sorted(bySalaryDesc)
    .collect(Collectors.toList());               // sorted copy
```

### Comparable vs Comparator Summary

| Feature             | `Comparable`                          | `Comparator`                            |
|---------------------|---------------------------------------|-----------------------------------------|
| Package             | `java.lang`                           | `java.util`                             |
| Method              | `compareTo(T other)`                  | `compare(T o1, T o2)`                   |
| Defined in          | The class being compared              | Separate class or lambda                |
| Orderings           | One (natural)                         | Many (external)                         |
| Modifies class?     | Yes — class must implement it         | No — class untouched                    |
| Use with            | `Collections.sort()`, `TreeSet`/`TreeMap` (default) | `sort()`, `TreeSet(comparator)` |

---

## 8. Iterator — How Iteration Works Internally

Every collection that implements `Iterable` has an `iterator()` method that returns
an `Iterator`:

```java
public interface Iterator<E> {
    boolean hasNext();
    E next();
    void remove();   // optional — removes last element returned by next()
}
```

### The Enhanced for Loop and Iterator

```java
List<String> list = List.of("A", "B", "C");

// This:
for (String s : list) {
    System.out.println(s);
}

// Compiles to exactly this:
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

### ConcurrentModificationException — The Most Common Iterator Bug

You cannot structurally modify a collection (add/remove elements) while iterating
over it with an iterator:

```java
List<String> list = new ArrayList<>(List.of("A", "B", "C", "D"));

// WRONG — ConcurrentModificationException
for (String s : list) {
    if (s.equals("B")) {
        list.remove(s);   // modifies list during iteration!
    }
}

// CORRECT — use Iterator.remove()
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("B")) {
        it.remove();   // safe — removes via the iterator itself
    }
}

// CORRECT — Java 8+ removeIf (cleaner)
list.removeIf(s -> s.equals("B"));
```

**Why does this happen?** ArrayList maintains a `modCount` field that increments on
structural changes. The iterator records `expectedModCount` when created. On each call
to `next()`, it checks if `modCount == expectedModCount`. If not, it throws
`ConcurrentModificationException` — a fail-fast behavior.

---

## 9. Choosing the Right Collection — Decision Guide

```
Need key-value pairs?
  YES → Map
    Need sorted keys?     → TreeMap       O(log n) all ops
    Need insertion order? → LinkedHashMap  O(1) ops
    Need thread safety?   → ConcurrentHashMap
    Otherwise?            → HashMap        O(1) amortized

Need unique elements?
  YES → Set
    Need sorted order?    → TreeSet        O(log n)
    Need insertion order? → LinkedHashSet  O(1)
    Otherwise?            → HashSet        O(1) amortized

Need ordered sequence with duplicates?
  YES → List
    Need fast random access?  → ArrayList   O(1) get
    Need fast front ops only? → ArrayDeque  O(1) both ends
    Otherwise?                → ArrayList   (nearly always)

Need FIFO queue?           → ArrayDeque (or LinkedList)
Need priority ordering?    → PriorityQueue
Need stack (LIFO)?         → ArrayDeque (push/pop)
```

---

## 10. Performance Comparison Table

| Collection       | get     | add/put  | remove   | contains | Order           |
|------------------|---------|----------|----------|----------|-----------------|
| ArrayList        | O(1)    | O(1)*    | O(n)     | O(n)     | Insertion       |
| LinkedList       | O(n)    | O(1)**   | O(1)**   | O(n)     | Insertion       |
| HashSet          | —       | O(1)*    | O(1)*    | O(1)*    | None            |
| LinkedHashSet    | —       | O(1)*    | O(1)*    | O(1)*    | Insertion       |
| TreeSet          | —       | O(log n) | O(log n) | O(log n) | Sorted          |
| HashMap          | O(1)*   | O(1)*    | O(1)*    | O(1)*    | None            |
| LinkedHashMap    | O(1)*   | O(1)*    | O(1)*    | O(1)*    | Insertion       |
| TreeMap          | O(log n)| O(log n) | O(log n) | O(log n) | Sorted by key   |
| PriorityQueue    | O(1)*** | O(log n) | O(log n) | O(n)     | Priority        |
| ArrayDeque       | —       | O(1)*    | O(1)*    | O(n)     | Insertion       |

*amortized  **at head/tail  ***peek only

---

## 11. Common Mistakes Beginners Make

| Mistake                                     | Problem                                          | Fix                                             |
|---------------------------------------------|--------------------------------------------------|-------------------------------------------------|
| Modifying list during enhanced-for loop     | `ConcurrentModificationException`                | Use `Iterator.remove()` or `removeIf()`        |
| Not overriding `equals`/`hashCode` for Set keys | Duplicates not detected, gets fail silently  | Always override both for objects in HashSet/HashMap |
| Using mutable object as HashMap key         | Key becomes unfindable if hash changes           | Use immutable objects as keys                   |
| `LinkedList` for random access              | O(n) per access — very slow                      | Use `ArrayList` for random access               |
| Ignoring `getOrDefault()` / `putIfAbsent()` | Verbose null-check code                          | Use the built-in Map convenience methods        |
| Using `Stack` class                         | Legacy, synchronized, extends Vector             | Use `ArrayDeque` instead                        |
| `Collections.sort()` without Comparable     | `ClassCastException` at runtime                  | Implement `Comparable` or provide `Comparator`  |
| Using `==` to compare collection contents   | Compares references                              | Use `equals()` or `Objects.equals()`           |

---

## 12. Best Practices

1. **Default to `ArrayList` for lists** — it beats `LinkedList` for almost all real workloads.

2. **Default to `HashMap` for maps** — switch to `LinkedHashMap` for ordered iteration,
   `TreeMap` for sorted keys, `ConcurrentHashMap` for thread safety.

3. **Default to `HashSet` for sets** — switch to `TreeSet` only when sorted order is needed.

4. **Always use interface types on the left side:**
   ```java
   List<String>  list = new ArrayList<>();  // not ArrayList<String>
   Map<String, Integer> map = new HashMap<>();  // not HashMap<String, Integer>
   Set<String> set = new HashSet<>();
   ```

5. **Pre-size collections** when the expected size is known — avoids resize overhead:
   ```java
   new ArrayList<>(expectedSize);
   new HashMap<>(expectedSize * 2);  // account for load factor
   ```

6. **Use `Collections.unmodifiableList()` or `List.of()`** to return read-only views
   from APIs — prevents callers from modifying internal state.

7. **Use `computeIfAbsent()` for building maps of collections:**
   ```java
   Map<String, List<Employee>> byDept = new HashMap<>();
   byDept.computeIfAbsent(employee.getDept(), k -> new ArrayList<>())
         .add(employee);
   ```

---

## 13. Real-World Use Cases

- **`ArrayList`** → Holding query results, building response lists, rendering UI elements
- **`HashMap`** → Session storage, config properties, counting frequencies, caches
- **`LinkedHashMap`** → LRU caches, ordered JSON output, audit log maps
- **`TreeMap`** → Sorted configuration, schedule/timeline maps, range queries
- **`HashSet`** → Deduplication, visited-node tracking in graph traversal, permission sets
- **`TreeSet`** → Sorted unique values, leaderboards, event calendars
- **`PriorityQueue`** → Task scheduling, Dijkstra's algorithm, event-driven simulation
- **`ArrayDeque`** → BFS/DFS in graph algorithms, undo/redo history, request buffers
- **`Comparator`** → Flexible sorting in REST API responses, rankings, UI table sorting

---

## 14. Common Interview Questions

**Q1: What is the difference between `ArrayList` and `LinkedList`?**
> `ArrayList` is backed by an array — O(1) random access but O(n) insert/delete in the
> middle. `LinkedList` is a doubly-linked list — O(1) insert/delete at head/tail but O(n)
> random access. In practice, `ArrayList` is faster for most workloads due to CPU cache
> locality. `LinkedList` is preferred only for queue/deque operations at the ends.

**Q2: How does `HashMap` work internally?**
> A `HashMap` uses an array of buckets. For `put(k, v)`, it computes `k.hashCode()`,
> applies a mixing function, and finds the bucket index via `hash & (capacity - 1)`.
> If the bucket has existing entries, it checks equality with `equals()`. Collisions are
> handled with linked lists, converted to Red-Black trees at 8+ entries (Java 8+).
> When the load factor (default 0.75) is exceeded, it rehashes to double capacity.

**Q3: What is the difference between `HashMap`, `LinkedHashMap`, and `TreeMap`?**
> `HashMap` offers O(1) operations with no ordering. `LinkedHashMap` maintains insertion
> order with the same O(1) performance. `TreeMap` maintains sorted key order with O(log n)
> operations, backed by a Red-Black tree. Choose based on whether you need ordering and
> what kind.

**Q4: What is `ConcurrentModificationException` and how do you avoid it?**
> It is thrown when a collection is structurally modified while being iterated. The
> iterator records the collection's `modCount` and checks it on each `next()` call.
> Avoid it by using `Iterator.remove()` for removal during iteration, or `removeIf()`
> (Java 8+), or iterating over a copy, or using a concurrent collection like
> `CopyOnWriteArrayList`.

**Q5: What is the difference between `Comparable` and `Comparator`?**
> `Comparable` defines the natural ordering within the class itself (`compareTo()`).
> It is a single, intrinsic ordering. `Comparator` is an external ordering strategy —
> defined outside the class, allowing multiple different orderings. Use `Comparable` for
> the default "natural" sort; use `Comparator` for alternate or flexible orderings.

---

## 15. Tricky Interview Questions

**Q: Can a `HashMap` have `null` keys or values?**
> Yes. `HashMap` allows one `null` key (stored in bucket 0) and multiple `null` values.
> `Hashtable` and `ConcurrentHashMap` do NOT allow `null` keys or values — they throw
> `NullPointerException`. `TreeMap` does not allow `null` keys (cannot compare null).

**Q: What happens when two objects have the same `hashCode()` but are not `equal()`?**
> This is a hash collision. Both objects land in the same bucket. The bucket chain
> (linked list or tree) grows. Lookup still works correctly via `equals()` comparison
> within the bucket — it just takes longer. Performance degrades from O(1) to O(n) or
> O(log n) depending on bucket structure.

**Q: If you add a key to a `HashMap`, then modify the key object so its `hashCode()` changes,
what happens when you try to `get()` it?**
> `get()` computes the new hash, looks in a different bucket, finds nothing, and returns
> `null`. The entry is not deleted — it still exists in the old bucket. The entry is
> effectively lost — unreachable but occupying memory. This is why mutable objects make
> terrible `HashMap` keys.

**Q: What is the difference between `fail-fast` and `fail-safe` iterators?**
> Fail-fast iterators (used by `ArrayList`, `HashMap`, etc.) throw
> `ConcurrentModificationException` immediately if the collection is modified during
> iteration. Fail-safe iterators (used by `CopyOnWriteArrayList`, `ConcurrentHashMap`)
> work on a snapshot or concurrent-safe structure and never throw — but may not reflect
> latest modifications.

---

## 16. Small Coding Exercises

1. Given a `String`, count the frequency of each character using a `HashMap`.
   Then print the characters sorted by frequency (highest first) using a `Comparator`.

2. Given a list of strings with duplicates, return a new list with duplicates removed
   but **insertion order preserved**. What collection is ideal for this?

3. Implement a simple word-index: given a list of sentences, build a
   `Map<String, Set<Integer>>` where the key is a word and the value is the set of
   sentence indices (0-based) where the word appears.

4. Write a method that takes `List<Employee>` and groups them by department into a
   `Map<String, List<Employee>>` using `computeIfAbsent()`.

5. Demonstrate `ConcurrentModificationException`:
   - Write code that causes it
   - Fix it with `Iterator.remove()`
   - Fix it again with `removeIf()`

6. Create a `PriorityQueue<Task>` where `Task` has a `priority (int)` field.
   Higher priority tasks should be dequeued first. Use a custom `Comparator`.

7. Implement a `TopN<T>` class using a `PriorityQueue` that keeps only the top N
   largest elements seen so far (min-heap of size N):
   - `add(T element)` — adds element, evicts smallest if size > N
   - `getTop()` — returns the N elements as a sorted list

---

## 17. Summary and Revision Points

| Concept                        | Key Point                                                                          |
|--------------------------------|------------------------------------------------------------------------------------|
| ArrayList internals            | Resizable array; O(1) get; O(1) amortized add; O(n) insert/remove at index        |
| LinkedList vs ArrayList        | LinkedList rarely wins; ArrayList has better cache locality for most ops           |
| HashMap internals              | Array of buckets + chaining; Java 8 treeifies at 8 entries; 0.75 load factor      |
| HashMap key requirements       | `hashCode()` + `equals()` + immutability (hash must not change after insertion)    |
| LinkedHashMap                  | HashMap + doubly-linked list for insertion/access order                            |
| TreeMap                        | Red-Black tree; sorted keys; O(log n) all ops                                      |
| HashSet                        | Backed by HashMap; no duplicates; O(1) ops                                         |
| TreeSet                        | Red-Black tree; sorted; elements need Comparable or Comparator                     |
| ConcurrentModificationException| Modified collection during iteration; use Iterator.remove() or removeIf()         |
| Comparable                     | Natural ordering; implemented in the class; `compareTo()`                          |
| Comparator                     | External ordering; lambda-friendly; `compare()`, `thenComparing()`                 |
| Null in Map                    | HashMap: 1 null key, many null values. TreeMap: no null key. CHM: no nulls         |
| Fail-fast iterator             | Throws CME on concurrent modification — ArrayList, HashMap iterators               |
| Fail-safe iterator             | Works on snapshot — CopyOnWriteArrayList, ConcurrentHashMap                        |
| Default choices                | List→ArrayList, Map→HashMap, Set→HashSet, Stack/Queue→ArrayDeque                   |

---

## What's Coming in Phase 12

Phase 12 covers **Java 8 Features** — the biggest upgrade Java ever received:
- **Lambda expressions** — syntax, functional interfaces, variable capture
- **Functional interfaces** — `Predicate`, `Function`, `Consumer`, `Supplier`, `BiFunction`
- **Method references** — four types and when to use each
- **Streams API** — `filter`, `map`, `reduce`, `collect`, lazy evaluation internals
- **Optional** — null-safe value containers, proper usage and anti-patterns
- **Default methods** in interfaces — why they were added, diamond problem resolution
- **Date and Time API** (`java.time`) — `LocalDate`, `LocalDateTime`, `ZonedDateTime`

Java 8 transformed how Java is written. Modern Java codebases are unrecognizable
without understanding these features.

**Before moving to Phase 12:**
Complete the 7 exercises in Section 16. Exercise 1 (character frequency + sort) and
Exercise 7 (TopN with PriorityQueue) are the most comprehensive.
Share your answers when ready.
