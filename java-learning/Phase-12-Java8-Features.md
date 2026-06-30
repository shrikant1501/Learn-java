# Phase 12: Java 8 Features — Lambdas, Streams, Functional Interfaces & More

---

## Why This Phase Matters

Java 8 (released March 2014) was the most significant upgrade in Java's history.
It did not just add features — it fundamentally changed how Java is written.

Before Java 8, processing a list of employees to find the highest-paid in a department
required 15 lines of verbose, imperative code with loops, if-statements, and temporary
variables. After Java 8, it is one readable line.

But most developers use Java 8 features as syntax shortcuts without understanding:

- What a lambda expression **actually is** — and what the JVM creates when it sees one
- What `@FunctionalInterface` means and why the entire feature depends on it
- How the Streams API achieves **lazy evaluation** — and why it matters for performance
- When streams are **slower** than loops and when they are faster
- Why `Optional` exists and how most people use it wrong
- How `default` methods in interfaces solved a real backwards-compatibility crisis

This phase will build your understanding from first principles so you can use
Java 8 features confidently, explain them in interviews, and write production code
that is both expressive and performant.

---

## 1. Goal of This Phase

By the end of Phase 12, you will be able to:

- Write lambda expressions and explain what the JVM does with them
- Identify and use all core functional interfaces
- Use all four types of method references
- Build stream pipelines with intermediate and terminal operations
- Explain lazy evaluation and short-circuiting in streams
- Use `Optional` correctly and avoid its common misuse
- Use `default` and `static` methods in interfaces
- Work with the new Date/Time API (`java.time`)

---

## 2. The Problem Java 8 Solved

### Before Java 8 — Verbose and Imperative

```java
// Find all employees in Engineering with salary > 80000, sorted by name
List<Employee> result = new ArrayList<>();
for (Employee e : employees) {
    if ("Engineering".equals(e.getDepartment()) && e.getSalary() > 80000) {
        result.add(e);
    }
}
Collections.sort(result, new Comparator<Employee>() {
    @Override
    public int compare(Employee a, Employee b) {
        return a.getName().compareTo(b.getName());
    }
});
```

This code describes **how** to do something (loop, check, add, sort) rather than
**what** you want (filter by department and salary, then sort by name).

### After Java 8 — Declarative and Expressive

```java
List<Employee> result = employees.stream()
    .filter(e -> "Engineering".equals(e.getDepartment()))
    .filter(e -> e.getSalary() > 80000)
    .sorted(Comparator.comparing(Employee::getName))
    .collect(Collectors.toList());
```

This reads like a description of the goal, not a recipe of steps. It is shorter,
clearer, and easier to modify. This shift from **imperative** to **declarative** style
is the core value of Java 8.

---

## 3. Lambda Expressions — Functions as Values

A lambda expression is a **concise way to represent an anonymous function** — a block
of code that can be passed around and executed later.

### Syntax

```
(parameters) -> expression
(parameters) -> { statements; }
```

```java
// No parameters
() -> System.out.println("Hello")

// One parameter (parentheses optional for single param)
name -> System.out.println("Hello, " + name)
(String name) -> System.out.println("Hello, " + name)  // explicit type

// Multiple parameters
(a, b) -> a + b
(int a, int b) -> a + b  // explicit types

// Multi-line body
(a, b) -> {
    int sum = a + b;
    return sum;
}

// Single expression — return is implicit
(a, b) -> a + b    // equivalent to: (a, b) -> { return a + b; }
```

### What the JVM Actually Does With a Lambda

This is what interviewers want when they ask about lambda internals.

The JVM uses a mechanism called **invokedynamic** (introduced in Java 7, leveraged by
Java 8 for lambdas). Here is what happens:

1. The compiler sees a lambda expression
2. It generates an `invokedynamic` bytecode instruction (not a class file!)
3. At **first runtime call**, the JVM's bootstrap method (`LambdaMetafactory`) generates
   the implementation class dynamically and caches it
4. Subsequent calls use the cached implementation — fast

**Critically:** Lambdas that capture **no external state** (stateless lambdas) are
allocated **once** — the JVM can reuse the same instance. Lambdas that capture
local variables may create a new object per call.

```java
// Stateless lambda — JVM can reuse single instance
Runnable r = () -> System.out.println("Hello");

// Capturing lambda — may create new instance per call (captures 'prefix')
String prefix = "Hello";
Consumer<String> greeter = name -> System.out.println(prefix + ", " + name);
```

### Variable Capture Rules

A lambda can capture:
- **Static fields** — always fine
- **Instance fields** — always fine (captures `this` implicitly)
- **Local variables** — only if they are **effectively final** (never reassigned)

```java
String greeting = "Hello";      // effectively final — never reassigned
Consumer<String> c = name -> System.out.println(greeting + ", " + name);  // OK

greeting = "Hi";  // makes greeting NOT effectively final
Consumer<String> c2 = name -> System.out.println(greeting + ", " + name); // COMPILE ERROR
```

**Why must captured local variables be effectively final?**
Local variables live on the **Stack**. Lambdas may outlive the stack frame they were
created in (e.g., passed to another thread). The JVM copies the value into the lambda
at creation time. If the variable could change, the copy would become stale —
leading to inconsistency. Enforcing effectively final prevents this.

---

## 4. Functional Interfaces — The Type System for Lambdas

A **functional interface** is an interface with exactly **one abstract method**.
Lambdas work by implementing the single abstract method of a functional interface.

```java
@FunctionalInterface
public interface Greeting {
    void greet(String name);   // single abstract method
    // default and static methods allowed
}

Greeting g = name -> System.out.println("Hello, " + name);
g.greet("Alice");   // Hello, Alice
```

The `@FunctionalInterface` annotation is optional but recommended — it tells the
compiler to verify there is exactly one abstract method and provides documentation intent.

### Why Exactly One Abstract Method?

A lambda expression is an implementation of exactly one method. If the interface had
two abstract methods, the compiler couldn't know which method the lambda is implementing.

### The Core Functional Interfaces — `java.util.function`

Java 8 ships with 43 functional interfaces. You must deeply know these 6 categories:

#### Predicate\<T> — Test a condition, return boolean

```java
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}
```

```java
Predicate<String> isLong    = s -> s.length() > 5;
Predicate<Integer> isEven   = n -> n % 2 == 0;
Predicate<Employee> isHighPaid = e -> e.getSalary() > 100_000;

isLong.test("Hello World");   // true
isEven.test(4);               // true

// Composing predicates
Predicate<Integer> isPositive = n -> n > 0;
Predicate<Integer> isEvenAndPositive = isEven.and(isPositive);
Predicate<Integer> isEvenOrNegative  = isEven.or(isPositive.negate());

isEvenAndPositive.test(4);    // true
isEvenAndPositive.test(-4);   // false (not positive)
```

**Default methods on Predicate:**
- `and(Predicate p)` — logical AND of two predicates
- `or(Predicate p)` — logical OR
- `negate()` — logical NOT
- `Predicate.not(p)` — static negation (Java 11+)

#### Function\<T, R> — Transform T into R

```java
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);
}
```

```java
Function<String, Integer> length    = s -> s.length();
Function<String, String>  upperCase = String::toUpperCase;
Function<Employee, String> getName  = Employee::getName;

length.apply("Hello");    // 5
upperCase.apply("hello"); // "HELLO"

// Composing functions
Function<String, Integer> lengthOfUpper = upperCase.andThen(length);
lengthOfUpper.apply("hello");   // 5 — first toUpperCase, then length

Function<String, Integer> lengthFirst = length.compose(upperCase);
// same result: compose applies the argument function FIRST
```

**Variants:**
- `BiFunction<T, U, R>` — takes two inputs, returns one output
- `UnaryOperator<T>` — `Function<T, T>` — input and output same type
- `BinaryOperator<T>` — `BiFunction<T, T, T>` — two same inputs, same output

```java
UnaryOperator<String>  trim    = String::trim;
BinaryOperator<Integer> add    = (a, b) -> a + b;
BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);

trim.apply("  hello  ");      // "hello"
add.apply(3, 5);              // 8
repeat.apply("ha", 3);        // "hahaha"
```

#### Consumer\<T> — Consume T, return nothing

```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}
```

```java
Consumer<String>   print  = System.out::println;
Consumer<Employee> save   = employeeRepo::save;
Consumer<List<?>>  clear  = List::clear;

print.accept("Hello");   // prints Hello

// Chaining consumers (andThen)
Consumer<Employee> logAndSave = save.andThen(e ->
    System.out.println("Saved: " + e.getName()));

// BiConsumer<T, U>
BiConsumer<String, Integer> printPair = (k, v) -> System.out.println(k + "=" + v);
printPair.accept("count", 42);   // count=42
```

#### Supplier\<T> — Supply a T, take nothing

```java
@FunctionalInterface
public interface Supplier<T> {
    T get();
}
```

```java
Supplier<String>   greeting   = () -> "Hello World";
Supplier<Employee> newEmployee = Employee::new;
Supplier<List<String>> newList = ArrayList::new;

String s  = greeting.get();     // "Hello World"
Employee e = newEmployee.get(); // calls Employee()
```

**Real-world use:** Lazy initialization — compute only when needed:
```java
// The supplier is only called if the value is actually needed
Employee emp = Optional.ofNullable(findEmployee(id))
    .orElseGet(() -> createDefaultEmployee());  // supplier called lazily
```

#### Runnable — Take nothing, return nothing

Not in `java.util.function` but predates Java 8 and fits the pattern:

```java
Runnable task = () -> System.out.println("Task running");
new Thread(task).start();
```

#### Primitive Specializations — Avoiding Autoboxing

To avoid boxing overhead, Java 8 provides primitive-specialized variants:

```java
IntPredicate    isEven  = n -> n % 2 == 0;    // int, not Integer
IntFunction<String> toStr = Integer::toString; // int → String
IntUnaryOperator square = n -> n * n;          // int → int
IntBinaryOperator sum   = (a, b) -> a + b;     // int, int → int
IntSupplier     rand    = () -> 42;
IntConsumer     printer = System.out::println;

ToIntFunction<String> strLen = String::length; // T → int
```

Use these whenever you're working with primitive `int`, `long`, or `double` in functional
pipelines — they are significantly faster than their boxed equivalents.

---

## 5. Method References — Four Types

Method references are a shorthand for lambdas that do nothing but call an existing method.
They make code more readable and avoid trivial wrapper lambdas.

### Type 1: Static Method Reference

```
Class::staticMethod
```

```java
// Lambda version
Function<String, Integer> parseInt = s -> Integer.parseInt(s);

// Method reference version (cleaner)
Function<String, Integer> parseInt = Integer::parseInt;

// More examples
Predicate<String> isEmpty = s -> s.isEmpty();
Predicate<String> isEmpty = String::isEmpty;  // instance method on the parameter

Consumer<String> print = s -> System.out.println(s);
Consumer<String> print = System.out::println;  // static field's instance method
```

### Type 2: Instance Method Reference on a Specific Instance

```
instance::instanceMethod
```

```java
String prefix = "Hello, ";
// Lambda: s -> prefix.concat(s)
// Method reference:
Function<String, String> greet = prefix::concat;
greet.apply("Alice");   // "Hello, Alice"

// Very common: System.out is a specific PrintStream instance
Consumer<String> print = System.out::println;
```

### Type 3: Instance Method Reference on an Arbitrary Instance

```
Class::instanceMethod   (the parameter IS the receiver)
```

```java
// Lambda: s -> s.toUpperCase()
// Method reference:
Function<String, String> upper = String::toUpperCase;
upper.apply("hello");   // "HELLO"

// Lambda: e -> e.getName()
// Method reference:
Function<Employee, String> getName = Employee::getName;

// Lambda: (s1, s2) -> s1.compareTo(s2)
// Method reference:
Comparator<String> cmp = String::compareTo;
```

**Key distinction from Type 2:** The class name is used, and the first parameter to the
lambda becomes the object the method is called on.

### Type 4: Constructor Reference

```
Class::new
```

```java
// Lambda: () -> new Employee()
Supplier<Employee> create = Employee::new;

// Lambda: name -> new Employee(name)
Function<String, Employee> createByName = Employee::new;

// Lambda: (name, age) -> new Employee(name, age)
BiFunction<String, Integer, Employee> createFull = Employee::new;

// Array constructor reference
Function<Integer, int[]> arrayFactory = int[]::new;
int[] arr = arrayFactory.apply(10);   // new int[10]
```

### Choosing Lambda vs Method Reference

```
Lambda is clearer when:
  - There is logic beyond a simple call: s -> s.trim().toUpperCase()
  - The method name is not intuitive in context

Method reference is clearer when:
  - Lambda does nothing but call one method: s -> s.isEmpty()
  - The method name documents intent: Employee::getSalary
```

---

## 6. Streams API — Processing Data Declaratively

A `Stream<T>` represents a **sequence of elements** that supports aggregate operations.
It is NOT a data structure — it does not store data. It processes data from a source
(collection, array, I/O, generator) through a pipeline of operations.

### The Three Parts of a Stream Pipeline

```
SOURCE → INTERMEDIATE OPERATIONS → TERMINAL OPERATION
  │               │                       │
  │    (lazy — not executed yet)    (triggers execution)
  ▼               ▼                       ▼
collection    filter, map, sorted,     collect, forEach,
              flatMap, distinct,       reduce, count,
              limit, skip, peek        findFirst, anyMatch
```

### Creating Streams

```java
// From a Collection
List<String> names = List.of("Alice", "Bob", "Charlie");
Stream<String> stream = names.stream();

// From an array
String[] arr = {"A", "B", "C"};
Stream<String> s = Arrays.stream(arr);

// Static factory
Stream<String> s2 = Stream.of("X", "Y", "Z");

// Infinite streams
Stream<Integer> naturals = Stream.iterate(1, n -> n + 1);   // 1, 2, 3, 4, ...
Stream<Double>  randoms  = Stream.generate(Math::random);    // random doubles

// Primitive streams
IntStream     range = IntStream.range(1, 11);         // 1 to 10
IntStream     range2 = IntStream.rangeClosed(1, 10);  // 1 to 10 inclusive
LongStream    longs  = LongStream.range(0, 1_000_000L);
DoubleStream  dbls   = DoubleStream.of(1.1, 2.2, 3.3);
```

---

## 7. Intermediate Operations — Lazy Transformations

Intermediate operations return a new `Stream` and are **lazy** — they are not executed
until a terminal operation is called. They build up a pipeline description.

### filter — Keep Elements Matching a Predicate

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

List<Integer> evens = numbers.stream()
    .filter(n -> n % 2 == 0)      // keep only even numbers
    .collect(Collectors.toList()); // [2, 4, 6, 8, 10]
```

**Time complexity:** O(n) — every element is checked.

### map — Transform Each Element

```java
List<String> names = List.of("alice", "bob", "charlie");

List<String> upper = names.stream()
    .map(String::toUpperCase)          // transform each element
    .collect(Collectors.toList());     // [ALICE, BOB, CHARLIE]

// map to a different type
List<Integer> lengths = names.stream()
    .map(String::length)               // String → Integer
    .collect(Collectors.toList());     // [5, 3, 7]
```

### flatMap — Flatten Nested Structures

`map` produces `Stream<Stream<T>>` for a function that returns a Stream.
`flatMap` flattens it to `Stream<T>`:

```java
List<List<Integer>> nested = List.of(
    List.of(1, 2, 3),
    List.of(4, 5),
    List.of(6, 7, 8, 9)
);

List<Integer> flat = nested.stream()
    .flatMap(Collection::stream)        // flatten inner lists
    .collect(Collectors.toList());      // [1, 2, 3, 4, 5, 6, 7, 8, 9]

// Classic example: split sentences into words
List<String> sentences = List.of("Hello World", "Java Streams");
List<String> words = sentences.stream()
    .flatMap(s -> Arrays.stream(s.split(" ")))
    .collect(Collectors.toList());      // [Hello, World, Java, Streams]
```

### sorted — Sort Elements

```java
List<String> names = List.of("Charlie", "Alice", "Bob");

List<String> sorted = names.stream()
    .sorted()                          // natural order (Comparable)
    .collect(Collectors.toList());     // [Alice, Bob, Charlie]

List<Employee> byNameDesc = employees.stream()
    .sorted(Comparator.comparing(Employee::getName).reversed())
    .collect(Collectors.toList());
```

**Note:** `sorted()` requires the entire stream to be buffered in memory before
any element can be emitted — it is a **stateful** intermediate operation.

### distinct — Remove Duplicates

```java
List<Integer> nums = List.of(1, 2, 2, 3, 3, 3, 4);

List<Integer> unique = nums.stream()
    .distinct()                        // uses equals() and hashCode()
    .collect(Collectors.toList());     // [1, 2, 3, 4]
```

### limit and skip — Pagination

```java
List<Integer> nums = IntStream.rangeClosed(1, 100)
    .boxed()
    .collect(Collectors.toList());

// Page 2: skip first 10, take next 10
List<Integer> page2 = nums.stream()
    .skip(10)    // skip first 10
    .limit(10)   // take next 10
    .collect(Collectors.toList()); // [11, 12, ..., 20]
```

### peek — Debug Without Consuming

```java
List<String> result = names.stream()
    .filter(s -> s.length() > 3)
    .peek(s -> System.out.println("After filter: " + s))  // debug — see what passes
    .map(String::toUpperCase)
    .peek(s -> System.out.println("After map: " + s))
    .collect(Collectors.toList());
```

`peek` is an intermediate operation that performs an action on each element without
consuming the stream. **Use only for debugging** — do not use for side effects in production.

---

## 8. Terminal Operations — Triggering Execution

Terminal operations consume the stream and produce a result or side effect.
**A stream can only be consumed once** — calling any terminal operation exhausts it.

### collect — Gather Results

The most versatile terminal operation. Uses `Collector` to accumulate elements:

```java
// To List
List<String> list = stream.collect(Collectors.toList());
// Java 16+:
List<String> list = stream.toList();  // unmodifiable list

// To Set
Set<String> set = stream.collect(Collectors.toSet());

// To specific collection
LinkedList<String> linked = stream.collect(Collectors.toCollection(LinkedList::new));

// Joining strings
String joined = Stream.of("A", "B", "C")
    .collect(Collectors.joining(", ", "[", "]"));  // "[A, B, C]"

// Grouping by a classifier
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));

// Counting per group
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ));

// Average per group
Map<String, Double> avgSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ));

// Partitioning (binary grouping by predicate)
Map<Boolean, List<Employee>> highLowPaid = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getSalary() > 80_000));
// {true=[high paid employees], false=[low paid employees]}

// toMap
Map<String, Double> nameSalaryMap = employees.stream()
    .collect(Collectors.toMap(
        Employee::getName,
        Employee::getSalary,
        (existing, replacement) -> existing  // merge function if duplicate keys
    ));
```

### forEach — Consume Each Element

```java
employees.stream()
    .filter(e -> e.getSalary() > 80_000)
    .forEach(e -> System.out.println(e.getName()));
```

`forEach` is a terminal operation — it processes each element but returns nothing.
Do NOT use `forEach` to build results — use `collect` instead.

### reduce — Combine Elements Into a Single Value

```java
// Sum using reduce
int sum = IntStream.rangeClosed(1, 10)
    .reduce(0, (acc, n) -> acc + n);  // 55
// identity=0, accumulator=add

// Equivalent:
int sum = IntStream.rangeClosed(1, 10).sum();   // cleaner for numeric streams

// String concatenation via reduce
String joined = Stream.of("A", "B", "C")
    .reduce("", (acc, s) -> acc + s);  // "ABC"

// Finding max
Optional<Integer> max = Stream.of(3, 1, 4, 1, 5, 9, 2)
    .reduce(Integer::max);   // Optional[9]
```

### count, sum, min, max, average

```java
long count = employees.stream()
    .filter(e -> "Engineering".equals(e.getDepartment()))
    .count();

OptionalDouble avgSalary = employees.stream()
    .mapToDouble(Employee::getSalary)
    .average();

OptionalInt max = IntStream.of(3, 1, 4, 1, 5, 9)
    .max();

// Summary statistics — all in one pass
IntSummaryStatistics stats = IntStream.of(1, 2, 3, 4, 5).summaryStatistics();
stats.getMin();    // 1
stats.getMax();    // 5
stats.getSum();    // 15
stats.getAverage();// 3.0
stats.getCount();  // 5
```

### Matching — Short-Circuit Terminal Operations

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

boolean anyEven   = numbers.stream().anyMatch(n -> n % 2 == 0);   // true — stops at 2
boolean allPositive = numbers.stream().allMatch(n -> n > 0);       // true — checks all
boolean noneNull  = numbers.stream().noneMatch(Objects::isNull);   // true

// findFirst — returns first matching element
Optional<Employee> firstHighPaid = employees.stream()
    .filter(e -> e.getSalary() > 100_000)
    .findFirst();    // Optional.empty() if none found

// findAny — better for parallel streams (no ordering guarantee)
Optional<Employee> anyHighPaid = employees.parallelStream()
    .filter(e -> e.getSalary() > 100_000)
    .findAny();
```

---

## 9. Lazy Evaluation — Why Streams Are Efficient

This is the most important streams concept to understand deeply.

**Intermediate operations are not executed when they are defined.**
They are only executed when a **terminal operation** is called — and even then, only
as much as necessary.

### The Execution Model

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "David", "Eve");

Optional<String> first = names.stream()
    .filter(s -> {
        System.out.println("filter: " + s);
        return s.length() > 3;
    })
    .map(s -> {
        System.out.println("map: " + s);
        return s.toUpperCase();
    })
    .findFirst();    // terminal operation — triggers execution
```

Output:
```
filter: Alice     ← "Alice" passes filter (length 5)
map: Alice        ← immediately mapped
                  ← findFirst() found its answer — STOPS HERE
                  ← "Bob", "Charlie", "David", "Eve" never processed!
```

Without lazy evaluation, a non-lazy approach would:
1. Filter all 5 names → new list of [Alice, Charlie, David]
2. Map all 3 → new list of [ALICE, CHARLIE, DAVID]
3. Return first → ALICE

With lazy evaluation:
1. Process Alice through filter → passes → process through map → findFirst has its answer → **stop**

Only 1 element was fully processed instead of all 5 followed by building intermediate lists.

### Short-Circuit Operations

`findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`, `limit` are **short-circuit**
operations — they can terminate the pipeline early without processing all elements.

```java
// With a list of 1 million elements, this processes at most 1 element:
Optional<Employee> first = employees.stream()
    .filter(e -> e.getSalary() > 200_000)
    .findFirst();   // stops as soon as one match is found
```

### Vertical vs Horizontal Processing

A common misconception: streams process all elements through step 1, then all through step 2.

**Reality — vertical (element-by-element) processing:**

```
Element: Alice   → filter → map → findFirst (found!) → STOP
Element: Bob     → (never processed)
```

Each element travels through the entire pipeline before the next element starts.
This enables short-circuiting and avoids creating intermediate collections.

---

## 10. Parallel Streams — Use With Care

```java
// Sequential
list.stream().filter(...).collect(...)

// Parallel — splits work across multiple threads using ForkJoinPool
list.parallelStream().filter(...).collect(...)
```

**When parallel streams help:** CPU-bound operations on large datasets (thousands+).

**When parallel streams hurt:**
- Small collections (overhead of thread coordination > benefit)
- I/O-bound operations (threads block on I/O, not CPU)
- Operations with shared mutable state (race conditions)
- Operations where order matters and you haven't accounted for it

```java
// WRONG — race condition with parallel streams and shared mutable state
List<Integer> result = new ArrayList<>();
IntStream.rangeClosed(1, 1000)
    .parallel()
    .forEach(n -> result.add(n));  // ArrayList is not thread-safe! Data corruption!

// CORRECT — use collect() which is thread-safe in parallel context
List<Integer> result = IntStream.rangeClosed(1, 1000)
    .parallel()
    .boxed()
    .collect(Collectors.toList());  // Collectors handle merging safely
```

---

## 11. Optional — Null-Safe Value Containers

`Optional<T>` is a container that either holds a value or is empty. It is designed to
make null handling explicit and prevent `NullPointerException` through the API contract.

### Creating Optional

```java
Optional<String> present = Optional.of("Hello");          // must not be null — NPE if null
Optional<String> nullable = Optional.ofNullable(getValue()); // null-safe — empty if null
Optional<String> empty    = Optional.empty();              // explicitly empty
```

### Consuming Optional

```java
Optional<Employee> emp = findEmployee(id);

// isPresent / isEmpty
if (emp.isPresent()) {
    System.out.println(emp.get());   // .get() throws NoSuchElementException if empty
}

// ifPresent — execute only if value exists
emp.ifPresent(e -> System.out.println(e.getName()));

// ifPresentOrElse (Java 9+)
emp.ifPresentOrElse(
    e  -> System.out.println("Found: " + e.getName()),
    () -> System.out.println("Not found")
);

// orElse — provide default value (always evaluated!)
Employee result = emp.orElse(new Employee("Default"));

// orElseGet — provide default via Supplier (lazy — only called if empty)
Employee result = emp.orElseGet(() -> createDefaultEmployee());

// orElseThrow — throw if empty
Employee result = emp.orElseThrow(() -> new UserNotFoundException(id));

// map — transform if present
Optional<String> name = emp.map(Employee::getName);

// flatMap — when the mapper returns Optional
Optional<String> dept = emp.flatMap(e -> Optional.ofNullable(e.getDepartment()));

// filter — return empty if predicate fails
Optional<Employee> highPaid = emp.filter(e -> e.getSalary() > 80_000);
```

### Optional Anti-Patterns

```java
// ANTI-PATTERN 1 — use isPresent() + get() instead of ifPresent/map
if (emp.isPresent()) {
    String name = emp.get().getName();  // verbose — defeats the purpose
}
// BETTER:
String name = emp.map(Employee::getName).orElse("Unknown");

// ANTI-PATTERN 2 — Optional as a field (Optional is not Serializable)
class Person {
    private Optional<String> middleName;  // WRONG — don't use as field
}
// BETTER: use String with null, handle via Optional only in method return

// ANTI-PATTERN 3 — Optional.get() without check
Employee e = emp.get();   // throws NoSuchElementException if empty — no better than NPE

// ANTI-PATTERN 4 — Optional for collections (empty collection is better than Optional<List>)
Optional<List<Employee>> emps = findAll();  // WRONG
List<Employee> emps = findAll();            // CORRECT — return empty list, never null

// ANTI-PATTERN 5 — Optional as method parameter
void process(Optional<Employee> emp) { }  // WRONG — caller should check
void process(Employee emp)           { }  // CORRECT — or two overloads
```

### The One True Use of Optional

> **Optional is designed to be the return type of methods that might not return a value.**
> It documents in the API that absence is a valid outcome, forcing callers to handle it.

```java
// Method signature makes the contract explicit — may or may not find an employee
public Optional<Employee> findById(long id) {
    Employee e = database.query(id);
    return Optional.ofNullable(e);
}
```

---

## 12. Default Methods in Interfaces

Java 8 added `default` methods to interfaces — concrete methods with a body.

### Why Were Default Methods Added?

A real backwards-compatibility crisis: the Collections Framework needed to add methods
like `stream()`, `forEach()`, `sort()` to `List` and `Collection`. But adding new abstract
methods to existing interfaces would have broken every existing implementation of those
interfaces in the world.

The solution: `default` methods — new methods with a default implementation that
existing implementations automatically inherit. No existing code breaks.

```java
public interface Collection<E> extends Iterable<E> {
    // ... existing abstract methods ...

    // Added in Java 8 — existing implementations inherit this default
    default Stream<E> stream() {
        return StreamSupport.stream(spliterator(), false);
    }

    default void forEach(Consumer<? super E> action) {
        for (E e : this) {
            action.accept(e);
        }
    }
}
```

### Writing Default Methods

```java
public interface Validator<T> {
    boolean validate(T value);   // abstract

    // Default: validate and throw if invalid
    default T validateAndGet(T value) {
        if (!validate(value)) {
            throw new IllegalArgumentException("Validation failed for: " + value);
        }
        return value;
    }

    // Default: compose two validators (both must pass)
    default Validator<T> and(Validator<T> other) {
        return value -> this.validate(value) && other.validate(value);
    }

    // Static factory method
    static <T> Validator<T> notNull() {
        return value -> value != null;
    }
}
```

### The Diamond Problem Resolution

What if a class implements two interfaces that have `default` methods with the same name?

```java
interface A {
    default void greet() { System.out.println("Hello from A"); }
}
interface B {
    default void greet() { System.out.println("Hello from B"); }
}

class C implements A, B {
    @Override
    public void greet() {         // MUST override — compiler forces disambiguation
        A.super.greet();          // explicitly choose A's version
        // or:
        B.super.greet();          // or B's version
        // or your own implementation
    }
}
```

The compiler forces you to resolve the ambiguity explicitly — no silent surprises.

---

## 13. The Date and Time API — `java.time`

Before Java 8, date/time was a mess: `java.util.Date` was mutable and poorly designed,
`Calendar` was verbose and confusing, and neither was thread-safe.

Java 8 introduced `java.time` — immutable, thread-safe, and clearly designed.

### Core Classes

```java
// Date only (no time, no timezone)
LocalDate today    = LocalDate.now();             // 2024-03-15
LocalDate birthday = LocalDate.of(1995, 8, 20);  // 1995-08-20
LocalDate tomorrow = today.plusDays(1);           // immutable — returns new object
LocalDate lastYear = today.minusYears(1);

today.getDayOfWeek();    // FRIDAY
today.getMonth();        // MARCH
today.getDayOfMonth();   // 15
today.isLeapYear();      // false

// Time only (no date, no timezone)
LocalTime now       = LocalTime.now();           // 14:30:45.123456789
LocalTime meeting   = LocalTime.of(14, 30);      // 14:30
LocalTime later     = meeting.plusHours(2);      // 16:30
meeting.isBefore(LocalTime.NOON);                // false

// Date + Time (no timezone)
LocalDateTime dt = LocalDateTime.now();
LocalDateTime dt2 = LocalDateTime.of(2024, 3, 15, 14, 30);
LocalDateTime dt3 = LocalDate.now().atTime(LocalTime.now());

// With timezone
ZonedDateTime zdt = ZonedDateTime.now();
ZonedDateTime nycTime = ZonedDateTime.now(ZoneId.of("America/New_York"));
ZonedDateTime istTime = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));

// Machine timestamp (nanoseconds since epoch)
Instant now2 = Instant.now();   // for logging, event ordering
```

### Duration and Period

```java
// Duration — time-based (hours, minutes, seconds, nanos)
Duration d = Duration.between(LocalTime.of(9, 0), LocalTime.of(17, 30));
d.toHours();    // 8
d.toMinutes();  // 510

// Period — date-based (years, months, days)
Period p = Period.between(LocalDate.of(1995, 8, 20), LocalDate.now());
p.getYears();   // age in years
```

### Formatting and Parsing

```java
LocalDate date = LocalDate.of(2024, 3, 15);

// Formatting
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String formatted = date.format(fmt);   // "15/03/2024"

// Parsing
LocalDate parsed = LocalDate.parse("15/03/2024", fmt);

// ISO standard (no formatter needed)
LocalDate iso = LocalDate.parse("2024-03-15");   // ISO-8601
```

### Why is `java.time` Better?

| Issue               | `java.util.Date` / `Calendar` | `java.time`             |
|---------------------|-------------------------------|-------------------------|
| Mutability          | Mutable — thread-unsafe       | Immutable — thread-safe |
| Month numbering     | 0-based (January = 0!)        | 1-based (January = 1)   |
| Clarity             | Date holds time too — confusing| Separate Date/Time/DateTime |
| Timezone handling   | `Calendar` with TimeZone      | `ZonedDateTime` cleanly |
| Arithmetic          | Error-prone manual milliseconds| `plus()`, `minus()` methods |

---

## 14. Putting It All Together — A Complete Example

```java
// Given a list of employees, produce a report:
// Department → Top 3 earners (name and salary) → sorted by salary descending

Map<String, List<String>> report = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.toList(),
            list -> list.stream()
                .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
                .limit(3)
                .map(e -> e.getName() + ": $" + e.getSalary())
                .collect(Collectors.toList())
        )
    ));

report.forEach((dept, top3) -> {
    System.out.println("Department: " + dept);
    top3.forEach(entry -> System.out.println("  " + entry));
});
```

---

## 15. Common Mistakes Beginners Make

| Mistake                                       | Problem                                          | Fix                                                |
|-----------------------------------------------|--------------------------------------------------|----------------------------------------------------|
| Reusing a stream after terminal operation     | `IllegalStateException: stream already operated` | Streams are single-use — create a new one          |
| Expecting intermediate ops to run immediately | They are lazy — nothing runs until terminal op   | Understand the pipeline model                      |
| Mutating shared state in parallel streams     | Race conditions, data corruption                 | Use stateless operations or thread-safe collectors |
| `Optional.get()` without checking             | `NoSuchElementException`                         | Use `orElse`, `orElseGet`, `orElseThrow`           |
| Using Optional as method parameter            | Awkward API — caller has to wrap values          | Use method overloading or nullable parameters      |
| `forEach` for collecting results              | Can't collect — forEach returns void             | Use `collect()` with appropriate Collector         |
| Forgetting `orElse` evaluates eagerly         | Default object created even when not needed      | Use `orElseGet(Supplier)` for expensive defaults   |
| Modifying captured local variable in lambda  | Compile error — must be effectively final         | Use an array `int[] count = {0}` as workaround     |

---

## 16. Best Practices

1. **Keep stream pipelines readable** — break into multiple lines, one operation per line.
   A pipeline that doesn't fit on screen is doing too much.

2. **Prefer method references over trivial lambdas** — `String::toUpperCase` is clearer
   than `s -> s.toUpperCase()`.

3. **Use primitive streams** (`IntStream`, `LongStream`, `DoubleStream`) when working with
   numeric data — avoids boxing/unboxing overhead.

4. **Use `orElseGet()` over `orElse()`** when the default value is expensive to create.
   `orElse` always evaluates the expression; `orElseGet` is lazy.

5. **Don't overuse parallel streams.** Profile first. Parallel streams have overhead —
   they only help for CPU-bound work on large datasets.

6. **Use `Collectors.toUnmodifiableList()` or `stream.toList()` (Java 16+)** when the
   result should not be modified.

7. **Avoid side effects in stream operations** (`filter`, `map`, `sorted`) — they should
   be pure functions. Side effects in intermediate operations are undefined in parallel contexts.

---

## 17. Real-World Use Cases

- **Lambda + Comparator** → REST API response sorting by any field
- **Streams + groupingBy** → Analytics dashboards, report generation
- **Streams + flatMap** → Flattening nested data from APIs (JSON arrays of arrays)
- **Optional** → Service layer `findById` methods, repository return types
- **Default methods** → Backwards-compatible API evolution, mixin interfaces
- **Predicate composition** → Building search filters dynamically from request parameters
- **java.time** → Every date/time operation in modern Java applications
- **Parallel streams** → Batch processing jobs, data transformation pipelines

---

## 18. Common Interview Questions

**Q1: What is a functional interface? Give examples.**
> An interface with exactly one abstract method. The `@FunctionalInterface` annotation
> documents this intent. Examples: `Runnable` (no args, no return), `Callable<T>` (no args,
> returns T), `Predicate<T>` (test), `Function<T,R>` (transform), `Consumer<T>` (consume),
> `Supplier<T>` (produce), `Comparator<T>` (compare).

**Q2: What is the difference between `map` and `flatMap` in streams?**
> `map` applies a function to each element, producing one output per input — the result
> is `Stream<R>`. `flatMap` applies a function that returns a `Stream` for each element,
> then flattens all resulting streams into a single `Stream<R>`. Use `flatMap` when each
> element expands into multiple elements (e.g., splitting sentences into words, expanding
> nested collections).

**Q3: What is lazy evaluation in streams?**
> Intermediate operations (`filter`, `map`, etc.) are lazy — they are not executed when
> defined. They build a pipeline description. Execution only begins when a terminal
> operation is called. The JVM processes elements vertically (one element through the
> full pipeline) rather than horizontally, enabling short-circuiting and avoiding
> unnecessary work.

**Q4: What is the difference between `orElse()` and `orElseGet()`?**
> Both provide a default value when the `Optional` is empty. `orElse(value)` always
> evaluates the argument — even if the Optional has a value. `orElseGet(supplier)` is
> lazy — the `Supplier` is only called when the Optional is actually empty. Use
> `orElseGet` when computing the default is expensive (e.g., a database call).

**Q5: Can you modify a local variable captured by a lambda?**
> No. Local variables captured by a lambda must be effectively final — never reassigned
> after the lambda captures them. This is because local variables live on the stack and
> lambdas may outlive the stack frame. The JVM copies the value into the lambda at
> creation time; allowing modification would cause stale copy issues.

---

## 19. Tricky Interview Questions

**Q: What is the output?**
```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4, 5));
nums.stream()
    .filter(n -> n % 2 == 0)
    .forEach(nums::remove);
```
> `ConcurrentModificationException`. The stream iterates over `nums` while `forEach`
> removes from it. Use `nums.removeIf(n -> n % 2 == 0)` instead.

**Q: What is the difference between `findFirst()` and `findAny()`?**
> Both return an `Optional` of any matching element. `findFirst()` returns the first
> element in encounter order — deterministic for sequential streams. `findAny()` returns
> any element — may be faster for parallel streams since it takes the first match found
> by any thread without coordination. For sequential streams, `findAny()` also returns
> the first element in practice.

**Q: How many objects does this lambda capture?**
```java
String prefix = "Hello";
int count = 0;
Consumer<String> c = s -> System.out.println(prefix + s + count);
```
> Two: `prefix` (a reference to the String object) and `count` (an `int` value — copied
> by value since primitives are effectively inlined into the lambda's closure).

**Q: What is the output?**
```java
Optional<String> opt = Optional.of("Hello");
String result = opt
    .map(s -> s + " World")
    .filter(s -> s.length() > 20)
    .orElse("Too short");
System.out.println(result);
```
> `"Too short"`. `"Hello World"` has length 11, which fails the `> 20` filter.
> The filter returns `Optional.empty()`, so `orElse("Too short")` provides the default.

---

## 20. Small Coding Exercises

1. Given `List<String> words`, write a stream pipeline that:
   - Removes strings shorter than 4 characters
   - Converts remaining to uppercase
   - Removes duplicates
   - Sorts alphabetically
   - Joins them with `" | "` separator

2. Given `List<Employee>`:
   - Group by department
   - Within each department, find the average salary
   - Return only departments where average salary > 70,000
   - Sort by average salary descending

3. Use `flatMap` to count the total number of words across a `List<String>` sentences.

4. Implement a method using `Optional`:
   ```java
   Optional<String> getManagerName(Employee emp) {
       // emp may have no manager (null)
       // manager may have no name (null)
       // return Optional of manager's uppercase name, or Optional.empty()
   }
   ```

5. Write a stream that generates the first 10 Fibonacci numbers using `Stream.iterate`.

6. Demonstrate the difference between `orElse` and `orElseGet` with a method that
   prints a message when the default is evaluated. Show that `orElse` always prints,
   `orElseGet` only prints when Optional is empty.

7. Given `Map<String, List<Integer>> scores` (student → list of test scores):
   - Find each student's average score
   - Filter students with average >= 75
   - Return sorted by average descending
   - Return as `Map<String, Double>`

---

## 21. Summary and Revision Points

| Concept                       | Key Point                                                                          |
|-------------------------------|------------------------------------------------------------------------------------|
| Lambda expression             | Anonymous function; implements a functional interface's single abstract method     |
| invokedynamic                 | JVM mechanism for lambdas; generates implementation at first call, caches it       |
| Effectively final capture     | Local variables captured by lambdas must never be reassigned — stack lifetime issue|
| Functional interface          | Exactly one abstract method; `@FunctionalInterface` verifies this                  |
| Predicate\<T>                 | `test(T)` → boolean; composable with `and()`, `or()`, `negate()`                  |
| Function\<T,R>                | `apply(T)` → R; composable with `andThen()`, `compose()`                          |
| Consumer\<T>                  | `accept(T)` → void; chainable with `andThen()`                                    |
| Supplier\<T>                  | `get()` → T; used for lazy initialization                                         |
| Method reference types        | Static, instance-on-specific, instance-on-arbitrary, constructor                  |
| Stream pipeline               | Source → intermediate ops (lazy) → terminal op (triggers execution)                |
| Lazy evaluation               | Intermediate ops build pipeline; execute per-element vertically when terminal runs |
| Short-circuiting              | findFirst, anyMatch, limit stop early — process minimum elements needed            |
| flatMap                       | Maps each element to a stream, then flattens — use for nested/multi-value results  |
| groupingBy                    | Collects into Map\<K, List\<T>>; combine with counting(), averaging(), etc.        |
| Optional purpose              | Return type for methods with absent value; makes null-handling explicit in API     |
| orElse vs orElseGet           | orElse always evaluates; orElseGet is lazy — prefer for expensive defaults         |
| Default method purpose        | Backwards-compatible API evolution; diamond problem resolved via explicit override |
| java.time                     | Immutable, thread-safe; LocalDate/Time/DateTime/ZonedDateTime; 1-based months      |
| Parallel stream caution       | Only for CPU-bound large datasets; avoid shared mutable state                      |

---

## What's Coming in Phase 13

Phase 13 covers **Multithreading and Concurrency** — the most complex and most rewarding
topic in Core Java:
- Thread creation — `Thread` class vs `Runnable` vs `Callable`
- Thread lifecycle — NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED
- Synchronization — `synchronized` keyword, intrinsic locks, monitor model
- The Java Memory Model — visibility, happens-before, `volatile`
- `wait()`, `notify()`, `notifyAll()` — the classic inter-thread communication
- The `java.util.concurrent` package — `ExecutorService`, `Future`, `CompletableFuture`
- Lock-free data structures — `AtomicInteger`, `ConcurrentHashMap`
- Common concurrency bugs — race conditions, deadlocks, livelocks, starvation

**Before moving to Phase 13:**
Complete the 7 exercises in Section 20. Exercise 2 (groupBy + filter + sort) and
Exercise 7 (map transformation pipeline) are the most comprehensive stream exercises.
Share your answers when ready.
