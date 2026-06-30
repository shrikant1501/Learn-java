# Phase 8: static, final, Object Class, Wrapper Classes & Enums

---

## Why This Phase Matters

These topics look small individually but they are loaded with:
- The most common Java interview traps (`Integer == Integer`, autoboxing performance)
- Design decisions you will make every day (`static` vs instance, `final` fields)
- Foundational contracts every Java object must respect (`equals` + `hashCode`)
- A feature most developers underuse (`enum`) that eliminates entire categories of bugs

Understanding these deeply separates developers who write correct Java from developers
who write Java that *looks* correct but has subtle, hard-to-find bugs.

---

## 1. Goal of This Phase

By the end of Phase 8, you will be able to:

- Explain all uses of `static` — fields, methods, blocks, nested classes
- Explain all uses of `final` — variables, methods, classes, blank finals
- Implement `equals()`, `hashCode()`, and `toString()` correctly
- Explain the `equals`/`hashCode` contract and why breaking it is catastrophic
- Explain autoboxing/unboxing and the Integer cache trap
- Use enums correctly — with fields, methods, and in switch statements

---

## 2. The `static` Keyword — Deep Dive

`static` means *belongs to the class, not to any instance*. It is one of the most
important and most misused keywords in Java.

### Static Fields

One copy per class, shared across all instances, stored in the Method Area:

```java
public class Counter {
    private static int count = 0;   // ONE copy shared by all Counter objects
    private int id;

    public Counter() {
        count++;
        this.id = count;
    }

    public static int getCount() { return count; }
    public int getId()           { return id; }
}

Counter a = new Counter();  // count = 1, a.id = 1
Counter b = new Counter();  // count = 2, b.id = 2
Counter c = new Counter();  // count = 3, c.id = 3

System.out.println(Counter.getCount());  // 3
```

### Static Methods

- Belong to the class — called as `ClassName.method()`
- No `this` reference — cannot access instance fields or instance methods
- Can only directly access other static members

```java
public class MathUtils {
    private static final double PI = 3.14159265358979;

    public static double circleArea(double radius) {
        return PI * radius * radius;   // accesses static field — fine
    }

    public static double max(double a, double b) {
        return a > b ? a : b;
    }
}

double area = MathUtils.circleArea(5.0);  // no object needed
```

**When to make a method static:**
- It performs a computation that depends only on its parameters
- It is a utility/helper method with no dependency on object state
- `Math`, `Arrays`, `Collections`, `Objects` are all utility classes of static methods

### Static Blocks — Class Initialization

A static block runs **once** when the class is first loaded by the JVM — before any
objects are created or static methods are called:

```java
public class DatabaseConfig {
    private static final String URL;
    private static final int    PORT;

    // Static initializer block
    static {
        System.out.println("Loading database config...");
        URL  = "jdbc:mysql://localhost";
        PORT = 3306;
    }

    public static String getUrl()  { return URL; }
    public static int    getPort() { return PORT; }
}
```

**Use cases for static blocks:**
- Initializing static fields that require multi-line logic
- Loading native libraries (`System.loadLibrary("nativeLib")`)
- Registering JDBC drivers, loading configuration files

**Multiple static blocks execute in order of appearance**, top to bottom.

### Static Import

Allows using static members without the class name prefix:

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
import static java.util.Arrays.sort;

double circumference = 2 * PI * radius;   // instead of Math.PI
double root = sqrt(16);                    // instead of Math.sqrt(16)
```

**Use sparingly** — overuse makes code harder to read because the source of a name
becomes unclear.

### Why `main` Is Static

```java
public static void main(String[] args) { ... }
```

The JVM needs to call `main()` to start your program. At startup, **no objects have been
created yet**. The JVM has no instance to call an instance method on. By making `main`
static, the JVM can call it directly on the class without needing an object.

---

## 3. The `final` Keyword — Deep Dive

`final` means *cannot be changed after initial assignment*. It applies to variables,
methods, and classes.

### Final Variables

```java
// Final local variable — must be assigned exactly once
final int MAX = 100;
MAX = 200;   // COMPILE ERROR

// Final instance field — must be initialized in declaration OR constructor
public class Circle {
    private final double radius;   // blank final — not yet assigned

    public Circle(double radius) {
        this.radius = radius;   // assigned in constructor — valid
    }

    public void resize() {
        radius = 5.0;   // COMPILE ERROR — final field already assigned
    }
}
```

**Blank finals** (declared but not initialized inline) must be assigned in every constructor.
This is a powerful pattern — it enforces that the field is set during construction and
never changed.

### Final Reference Variables — The Common Trap

`final` on a reference variable means the **reference cannot be reassigned** — it does NOT
mean the object is immutable:

```java
final List<String> names = new ArrayList<>();
names = new ArrayList<>();   // COMPILE ERROR — cannot reassign final reference

names.add("Alice");          // PERFECTLY FINE — object itself is mutable!
names.add("Bob");
```

`final` only locks the pointer. The object it points to can still be modified.
To make the object itself immutable, you must design the class to be immutable (like `String`).

### Final Methods

Cannot be overridden by subclasses:

```java
public class Base {
    public final void criticalMethod() {
        // this implementation is guaranteed — no subclass can change it
    }
}

public class Child extends Base {
    @Override
    public void criticalMethod() {   // COMPILE ERROR — cannot override final method
    }
}
```

**Use cases:** Security-critical logic, template method steps that must not be changed,
performance (JVM can inline final methods since it knows no override exists).

### Final Classes

Cannot be subclassed:

```java
public final class String { ... }     // no one can extend String
public final class Integer { ... }    // no one can extend Integer
```

**Why `String` is final:** If `String` could be extended, malicious code could subclass it,
override methods like `equals()`, and break security checks throughout the JVM. Making it
`final` guarantees the behavior of String everywhere in the system.

### Effectively Final (Java 8+)

A variable that is never reassigned after initialization is **effectively final**, even
without the `final` keyword. Lambda expressions and anonymous classes can capture
effectively final local variables:

```java
int multiplier = 3;   // effectively final — never reassigned

List<Integer> numbers = List.of(1, 2, 3, 4, 5);
numbers.stream()
       .map(n -> n * multiplier)   // captures effectively final variable — OK
       .forEach(System.out::println);

multiplier = 5;   // would make it NOT effectively final → lambda above would fail to compile
```

---

## 4. The Object Class — Root of Everything

Every class in Java implicitly extends `java.lang.Object`. Every object you create is
an instance of `Object`. This is the single root of Java's class hierarchy.

```
java.lang.Object
      │
      ├── String
      ├── Integer
      ├── Animal
      │     └── Dog
      ├── ArrayList
      └── ... (every class ever written)
```

### Key Methods Every Java Object Inherits

| Method              | Default behavior                          | You should override when...            |
|---------------------|-------------------------------------------|----------------------------------------|
| `toString()`        | `ClassName@hexHashCode`                   | You want meaningful string output      |
| `equals(Object o)`  | Compares references (`==`)                | Logical equality should be by content  |
| `hashCode()`        | Based on memory address (JVM-internal)    | You override `equals()`               |
| `getClass()`        | Returns runtime Class object              | Rarely — use `instanceof` instead      |
| `clone()`           | Shallow copy (protected, needs Cloneable) | Deep copying (prefer copy constructor) |
| `finalize()`        | Called before GC (deprecated Java 9+)     | Don't use — use try-with-resources     |

---

## 5. `toString()` — Human-Readable Object Representation

The default `toString()` is useless for debugging:

```java
Employee emp = new Employee("Alice", 30, 75000.0);
System.out.println(emp);   // Employee@6d06d69c  — not helpful!
```

Override it to provide meaningful output:

```java
public class Employee {
    private String name;
    private int age;
    private double salary;

    @Override
    public String toString() {
        return "Employee{name='" + name + "', age=" + age + ", salary=" + salary + "}";
    }
}

System.out.println(emp);   // Employee{name='Alice', age=30, salary=75000.0}
```

`toString()` is called automatically by:
- `System.out.println(object)`
- String concatenation: `"Details: " + object`
- Debugger variable inspection
- Logging frameworks

---

## 6. `equals()` and `hashCode()` — The Most Important Contract in Java

### The Problem with Default `equals()`

```java
Employee e1 = new Employee("Alice", 30, 75000.0);
Employee e2 = new Employee("Alice", 30, 75000.0);

System.out.println(e1 == e2);        // false — different objects in memory
System.out.println(e1.equals(e2));   // false — default equals() uses ==
```

Two logically identical employees are considered unequal by default. This causes
catastrophic failures when objects are used in `HashMap`, `HashSet`, `ArrayList.contains()`.

### Overriding `equals()` Correctly

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;                      // same reference → definitely equal
    if (o == null) return false;                     // null is never equal
    if (getClass() != o.getClass()) return false;    // different types → not equal

    Employee other = (Employee) o;                   // safe to cast now
    return age == other.age
        && Double.compare(salary, other.salary) == 0
        && Objects.equals(name, other.name);         // null-safe comparison
}
```

### The `equals()` Contract (Must Satisfy ALL Five Properties)

| Property       | Meaning                                               |
|----------------|-------------------------------------------------------|
| Reflexive      | `x.equals(x)` is always `true`                        |
| Symmetric      | If `x.equals(y)` then `y.equals(x)`                  |
| Transitive     | If `x.equals(y)` and `y.equals(z)` then `x.equals(z)`|
| Consistent     | Multiple calls return same result if state unchanged  |
| Null-safe      | `x.equals(null)` is always `false`                    |

### `hashCode()` — The Critical Partner

**The contract:** If `a.equals(b)` is `true`, then `a.hashCode()` **MUST** equal `b.hashCode()`.

If you override `equals()` without overriding `hashCode()`, `HashMap` and `HashSet` break
completely — objects that are logically equal will be placed in different buckets and
`contains()` / `get()` will silently fail to find them.

```java
@Override
public int hashCode() {
    return Objects.hash(name, age, salary);   // uses all fields from equals()
}
```

### The Catastrophic Consequence of Breaking the Contract

```java
// equals() overridden, hashCode() NOT overridden
Map<Employee, String> map = new HashMap<>();
Employee e1 = new Employee("Alice", 30, 75000.0);
map.put(e1, "Engineering");

Employee e2 = new Employee("Alice", 30, 75000.0);   // logically same as e1
System.out.println(map.get(e2));   // null !! — different hashCode, different bucket
                                   // HashMap can't find it even though equals() says they match
```

### The Rule — Always Together

> **If you override `equals()`, you MUST override `hashCode()`. Always. Without exception.**

```
equals() says: "these two objects are logically the same"
hashCode() says: "put them in the same HashMap bucket so they can be found"

If equals() says same but hashCode() says different → HashMap can't find the object
```

---

## 7. Wrapper Classes — Primitives as Objects

Java has a wrapper class for each primitive type:

| Primitive | Wrapper Class |
|-----------|---------------|
| `byte`    | `Byte`        |
| `short`   | `Short`       |
| `int`     | `Integer`     |
| `long`    | `Long`        |
| `float`   | `Float`       |
| `double`  | `Double`      |
| `char`    | `Character`   |
| `boolean` | `Boolean`     |

### Why Wrapper Classes Exist

- Collections (`ArrayList`, `HashMap`) work with **objects only** — they cannot store `int`,
  only `Integer`
- Null representation: `Integer` can be `null`; `int` cannot
- Utility methods: `Integer.parseInt()`, `Integer.MAX_VALUE`, `Integer.toBinaryString()`
- Generics require object types: `List<Integer>` not `List<int>`

### Autoboxing and Unboxing (Java 5+)

The compiler automatically converts between primitives and their wrapper types:

```java
// Autoboxing — primitive → wrapper (compiler inserts Integer.valueOf())
Integer x = 42;           // compiler converts: Integer x = Integer.valueOf(42);

// Unboxing — wrapper → primitive (compiler inserts .intValue())
int y = x;                // compiler converts: int y = x.intValue();

// In collections
List<Integer> list = new ArrayList<>();
list.add(5);              // autoboxing: list.add(Integer.valueOf(5))
int val = list.get(0);    // unboxing:   int val = list.get(0).intValue()
```

### The Integer Cache — The Most Famous Interview Trap

The JVM caches `Integer` objects for values **-128 to 127** (configurable up to 127+).
Within this range, `Integer.valueOf(n)` always returns the **same cached object**.

```java
Integer a = 100;
Integer b = 100;
System.out.println(a == b);    // true  — same cached object (100 is in -128 to 127)

Integer c = 200;
Integer d = 200;
System.out.println(c == d);    // false — 200 is outside cache range, new objects created

System.out.println(c.equals(d)); // true  — always use equals() for Integer comparison
```

**Why does the cache exist?** Small integers (-128 to 127) are extremely common in programs.
Caching them avoids creating millions of short-lived objects for loop counters, indices, etc.

**The lesson:** Never use `==` to compare `Integer` objects. Always use `.equals()`.

### Autoboxing Performance Trap

```java
// SLOW — autoboxing inside loop creates thousands of Integer objects
Long total = 0L;
for (long i = 0; i < 1_000_000; i++) {
    total += i;   // unboxes total, adds i, reboxes result → new Long object every iteration
}

// FAST — use primitive throughout
long total = 0L;
for (long i = 0; i < 1_000_000; i++) {
    total += i;   // pure primitive arithmetic, no object creation
}
```

### Unboxing NullPointerException Trap

```java
Integer value = null;
int result = value + 10;   // NullPointerException! Cannot unbox null
```

Unboxing `null` throws `NullPointerException`. Always check for null before unboxing
or use primitive types where null is not needed.

### Useful Wrapper Methods

```java
// Parsing strings to primitives
int i   = Integer.parseInt("42");
double d = Double.parseDouble("3.14");
boolean b = Boolean.parseBoolean("true");

// Primitive to String
String s = Integer.toString(42);
String s2 = String.valueOf(42);

// Number system conversions
String bin = Integer.toBinaryString(255);   // "11111111"
String hex = Integer.toHexString(255);      // "ff"
String oct = Integer.toOctalString(255);    // "377"

// Min/Max constants
int max = Integer.MAX_VALUE;   // 2,147,483,647
int min = Integer.MIN_VALUE;   // -2,147,483,648

// Comparison
int cmp = Integer.compare(5, 10);   // negative — 5 < 10
```

---

## 8. Enums — Type-Safe Constants

An enum is a special class that represents a **fixed set of named constants**.

### The Problem Enums Solve

```java
// BAD — magic numbers, no type safety
int day = 8;   // 8 is not a valid day — no compile error, silent bug

// BAD — string constants, typo-prone
String day = "MONDAY";
if (day.equals("MONDY")) { ... }  // typo — no compile error, silent bug

// GOOD — enum, compile-time safety, no invalid values possible
Day day = Day.MONDAY;
```

### Declaring and Using Enums

```java
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

Day today = Day.WEDNESDAY;

System.out.println(today);          // WEDNESDAY
System.out.println(today.name());   // WEDNESDAY (string name of constant)
System.out.println(today.ordinal()); // 2 (zero-based position)

// In switch
switch (today) {
    case MONDAY:
    case TUESDAY:
    case WEDNESDAY:
    case THURSDAY:
    case FRIDAY:
        System.out.println("Weekday");
        break;
    case SATURDAY:
    case SUNDAY:
        System.out.println("Weekend");
        break;
}

// Modern switch expression
String type = switch (today) {
    case MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY -> "Weekday";
    case SATURDAY, SUNDAY -> "Weekend";
};
```

### What Enum Compiles To Internally

An enum is compiled by the Java compiler into a **regular `final` class** that extends
`java.lang.Enum`. Each constant becomes a `public static final` field of that class.

```java
// The compiler transforms this:
public enum Day { MONDAY, TUESDAY }

// Into approximately this:
public final class Day extends java.lang.Enum<Day> {
    public static final Day MONDAY  = new Day("MONDAY",  0);
    public static final Day TUESDAY = new Day("TUESDAY", 1);

    private Day(String name, int ordinal) { super(name, ordinal); }

    public static Day[] values() { ... }
    public static Day valueOf(String name) { ... }
}
```

### Enums with Fields and Methods

Enums are full classes — they can have constructors, fields, and methods:

```java
public enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    VENUS  (4.869e+24, 6.0518e6),
    EARTH  (5.976e+24, 6.37814e6),
    MARS   (6.421e+23, 3.3972e6);

    private final double mass;     // in kilograms
    private final double radius;   // in meters

    Planet(double mass, double radius) {   // enum constructor is implicitly private
        this.mass   = mass;
        this.radius = radius;
    }

    static final double G = 6.67300E-11;

    public double surfaceGravity() {
        return G * mass / (radius * radius);
    }

    public double surfaceWeight(double otherMass) {
        return otherMass * surfaceGravity();
    }
}

double earthWeight = 75.0;
double mass = earthWeight / Planet.EARTH.surfaceGravity();

for (Planet p : Planet.values()) {
    System.out.printf("Weight on %s is %6.2f%n", p, p.surfaceWeight(mass));
}
```

### Enums with Abstract Methods

Each constant can have its own implementation of an abstract method:

```java
public enum Operation {
    ADD {
        @Override
        public double apply(double x, double y) { return x + y; }
    },
    SUBTRACT {
        @Override
        public double apply(double x, double y) { return x - y; }
    },
    MULTIPLY {
        @Override
        public double apply(double x, double y) { return x * y; }
    };

    public abstract double apply(double x, double y);
}

System.out.println(Operation.ADD.apply(3, 4));       // 7.0
System.out.println(Operation.MULTIPLY.apply(3, 4));  // 12.0
```

### Key Enum Methods

```java
Day d = Day.WEDNESDAY;

d.name()          // "WEDNESDAY" — string name of constant
d.ordinal()       // 2 — zero-based position in declaration order
d.toString()      // "WEDNESDAY" — same as name() by default

Day.values()      // Day[] — all constants in declaration order
Day.valueOf("MONDAY")  // Day.MONDAY — parses string to enum constant
                       // throws IllegalArgumentException if not found
```

---

## 9. Common Mistakes Beginners Make

| Mistake                                   | Problem                                             | Fix                                                |
|-------------------------------------------|-----------------------------------------------------|----------------------------------------------------|
| `==` on Integer objects                   | Integer cache trap — works for -128..127, fails outside| Always use `.equals()` for Integer comparison   |
| Overriding `equals()` without `hashCode()`| HashMap/HashSet silently broken                     | Always override both together                      |
| `final` reference means immutable object  | Only the reference is locked, not the object        | Understand final locks pointer, not the object     |
| Autoboxing in tight loop                  | Creates thousands of objects, hurts performance     | Use primitives in performance-critical loops       |
| Unboxing null Integer                     | NullPointerException                                | Check for null or use primitive type               |
| Using ordinal() to store enum meaning     | Adding/reordering constants changes ordinals        | Assign explicit fields to enums instead            |
| Static method accessing instance member   | Compile error — no `this` in static context        | Make it instance method or pass instance as param  |
| Multiple static blocks order confusion    | Static blocks run top-to-bottom                     | Rely on declaration order if blocks depend on each other|

---

## 10. Best Practices

1. **Override `toString()` in every meaningful class.** It is the single best debugging
   improvement you can make. IDEs can generate it for you.

2. **Override `equals()` and `hashCode()` together, always.** Use `Objects.equals()` and
   `Objects.hash()` from `java.util.Objects` for null-safe, clean implementations.

3. **Use primitives over wrappers** for local variables and method parameters unless you
   specifically need `null` or object features.

4. **Use enums instead of int or String constants.** `private static final int STATUS_ACTIVE = 1`
   should be `enum Status { ACTIVE, INACTIVE, SUSPENDED }`. The compiler enforces validity.

5. **Never compare wrapper objects with `==`** — always `.equals()`.

6. **Use `final` liberally for fields** that should not change after construction.
   More `final` fields = easier to reason about, more thread-safe, better JVM optimization.

7. **Keep static state minimal.** Static fields are global state. Global state is hard to
   test, thread-unsafe, and creates hidden dependencies. Prefer instance state.

---

## 11. Real-World Use Cases

- **Static utility classes** → `Math`, `Arrays`, `Collections`, `Objects`, `Files`
- **Static factory methods** → `Integer.valueOf()`, `List.of()`, `Optional.of()`
- **Final fields** → Every field in an immutable class (Value Objects, DTOs)
- **`toString()`** → Logging, debugging, REST API response serialization
- **`equals()`+`hashCode()`** → Entity identity in JPA/Hibernate, HashMap keys, Set membership
- **Integer cache** → Why `Integer` is used as a key in connection pools, caches
- **Enums** → HTTP status codes, days of week, states in a state machine, configuration options
- **Static block** → Database driver registration (`Class.forName("com.mysql.Driver")`)

---

## 12. Common Interview Questions

**Q1: What is the Integer cache? What values does it cover?**
> The JVM caches `Integer` objects for values -128 to 127. `Integer.valueOf(n)` returns
> the same cached instance for values in this range. Outside this range, a new `Integer`
> object is created each time. This is why `==` on `Integer` may return `true` for small
> values but `false` for large values — always use `.equals()`.

**Q2: What is the contract between `equals()` and `hashCode()`?**
> If two objects are equal according to `equals()`, they MUST have the same `hashCode()`.
> The reverse is not required (different objects can have the same hash — called a collision).
> Breaking this contract causes silent failures in hash-based collections like `HashMap`
> and `HashSet`.

**Q3: What is autoboxing and what are its performance implications?**
> Autoboxing is automatic conversion from primitive to wrapper type (`int` → `Integer`).
> Unboxing is the reverse. Each autoboxing operation creates a new object (outside the
> Integer cache range). In tight loops, this can create millions of short-lived objects,
> increasing GC pressure and degrading performance.

**Q4: Can an enum have a constructor? Can it be public?**
> Yes, enums can have constructors. No, enum constructors cannot be `public` or `protected`
> — they are implicitly `private`. This prevents creating enum instances from outside
> the enum definition. The constants defined in the enum are the only instances.

**Q5: Why is `String` declared `final`?**
> To guarantee immutability and security. If `String` could be subclassed, malicious code
> could override `equals()`, `hashCode()`, or other methods and compromise the security
> of operations that rely on string integrity (like class loading, file paths, network addresses).

---

## 13. Tricky Interview Questions

**Q: What is the output?**
```java
Integer a = 127;
Integer b = 127;
Integer c = 128;
Integer d = 128;

System.out.println(a == b);
System.out.println(c == d);
```
> `true`, `false`. 127 is within the Integer cache range (-128 to 127), so `a` and `b`
> reference the same cached object. 128 is outside the range, so `c` and `d` are two
> distinct new objects.

**Q: What is the output?**
```java
public class Test {
    static int x = 10;
    static {
        x = 20;
        System.out.println("Static block 1: " + x);
    }
    static {
        x = 30;
        System.out.println("Static block 2: " + x);
    }
    public static void main(String[] args) {
        System.out.println("main: " + x);
    }
}
```
> `Static block 1: 20`, `Static block 2: 30`, `main: 30`.
> Static blocks run top-to-bottom when the class is loaded, before `main`.

**Q: Does this break any contract?**
```java
class Point {
    int x, y;
    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }
    // hashCode() NOT overridden
}

Set<Point> set = new HashSet<>();
set.add(new Point(1, 2));
System.out.println(set.contains(new Point(1, 2)));
```
> `false` — even though two `Point(1,2)` are equal by `equals()`. Since `hashCode()` is
> not overridden, the two objects have different hash codes, land in different HashSet
> buckets, and `contains()` cannot find the match. This is the `equals`/`hashCode`
> contract violation in action.

**Q: Is `final` variable the same as a constant?**
> Not quite. A `final` local variable means it is assigned once. A true constant is
> `static final` — one copy for the whole class, assigned once, never changed.
> By convention, constants are named in `UPPER_SNAKE_CASE`:
> `public static final int MAX_SIZE = 100;`

---

## 14. Small Coding Exercises

1. Create an `Employee` class and override `toString()`, `equals()`, and `hashCode()`
   correctly. Test:
   - Two employees with same values in a `HashMap` as key — verify `get()` works
   - Two employees with same values in a `HashSet` — verify only one entry exists

2. Demonstrate the Integer cache trap:
   - Show `==` returning `true` for value `100` and `false` for value `1000`
   - Explain why in comments
   - Show the correct fix using `.equals()`

3. Demonstrate the `final` reference trap:
   ```java
   final List<String> list = new ArrayList<>();
   // Try to reassign list — show compile error
   // Then add elements — show it works
   // Explain the difference
   ```

4. Create an enum `Season` with fields for average temperature and a method
   `isWarm()` that returns `true` for SUMMER and SPRING. Iterate all seasons
   using `Season.values()`.

5. Create an enum `HttpStatus` with values `OK(200)`, `NOT_FOUND(404)`,
   `INTERNAL_SERVER_ERROR(500)`. Each constant stores its numeric code.
   Write a method `fromCode(int code)` that returns the matching enum constant.

6. Demonstrate the autoboxing performance trap:
   - Version 1: use `Long total = 0L` and loop 1 million times
   - Version 2: use `long total = 0L` and loop 1 million times
   - Measure both with `System.currentTimeMillis()` and compare

7. What is the output? Explain each line before running:
   ```java
   Integer x = 1000;
   Integer y = 1000;
   int    z = 1000;

   System.out.println(x == y);
   System.out.println(x == z);
   System.out.println(x.equals(y));
   ```

---

## 15. Summary and Revision Points

| Concept                        | Key Point                                                                       |
|--------------------------------|---------------------------------------------------------------------------------|
| `static` field                 | One copy in Method Area, shared by all instances                                |
| `static` method                | No `this`; can only access static members; called on class name                 |
| `static` block                 | Runs once at class loading, before any constructor or main                      |
| Why `main` is static           | JVM needs to call it before any object is created                               |
| `final` variable               | Assigned once; blank finals must be assigned in every constructor               |
| `final` reference              | Reference cannot be reassigned; object it points to can still be mutated        |
| `final` method                 | Cannot be overridden by subclasses                                              |
| `final` class                  | Cannot be subclassed (e.g., `String`, `Integer`)                                |
| Effectively final (Java 8+)    | Never reassigned — lambdas can capture without explicit `final` keyword          |
| `Object` class                 | Root of all Java classes; provides `equals`, `hashCode`, `toString`, etc.       |
| `toString()` default           | Useless `ClassName@hash` — always override for meaningful output                |
| `equals()` contract            | Reflexive, symmetric, transitive, consistent, null-safe                         |
| `hashCode()` contract          | Equal objects MUST have equal hash codes — override both or neither             |
| Integer cache                  | -128 to 127 cached; `==` unreliable outside this range — use `.equals()`        |
| Autoboxing/unboxing            | Automatic primitive↔wrapper conversion; avoid in tight loops                    |
| Unboxing null                  | Throws `NullPointerException` — check for null first                            |
| `enum` internals               | Compiles to a `final` class extending `java.lang.Enum`; constants are static fields|
| Enum constructor               | Always implicitly private — no external instantiation                           |
| `ordinal()`                    | Avoid using as meaningful value — brittle when enum is reordered                |

---

## What's Coming in Phase 9

Phase 9 covers **Exception Handling** — one of the most heavily tested Java topics:
- Checked vs unchecked exceptions — the design philosophy
- The exception hierarchy — `Throwable`, `Error`, `Exception`, `RuntimeException`
- `try-catch-finally` — execution order, the finally guarantee
- `try-with-resources` — automatic resource management (Java 7+)
- Custom exceptions — when and how to create them
- Multi-catch, exception chaining, re-throwing
- Common pitfalls — swallowing exceptions, catching `Throwable`

**Before moving to Phase 9:**
Complete the 7 exercises in Section 14. Exercise 1 (equals+hashCode+HashMap) and
Exercise 7 (predict Integer == output) are the most interview-critical.
Share your answers when ready.
