# Phase 6: Object-Oriented Programming — Classes, Objects, Constructors & Encapsulation

---

## Why This Phase Matters

Everything in Java is built on Object-Oriented Programming (OOP). Arrays, Strings,
collections, frameworks — all of it is OOP at its core.

Before this phase, you were writing procedures — sequences of steps. OOP changes the
entire mental model:

- Instead of asking *"what steps do I perform?"* you ask *"what things exist, and what can they do?"*
- Instead of scattered variables and methods, you group **state** (data) and **behavior** (methods)
  into a single unit called a **class**

This is not just a syntax change. It is a fundamentally different way of thinking about
programs — and it is the way every Java production codebase is structured.

Understanding OOP deeply — especially what happens in JVM memory when objects are created —
separates developers who write working code from developers who write **well-designed** code.

---

## 1. Goal of This Phase

By the end of Phase 6, you will be able to:

- Explain the difference between a class and an object precisely
- Describe what the JVM does when you write `new ClassName()`
- Write constructors — default, parameterized, and copy constructors
- Use constructor chaining with `this()` and `super()`
- Apply all uses of the `this` keyword
- Implement encapsulation correctly using access modifiers and getters/setters
- Explain the full lifecycle of an object from creation to garbage collection

---

## 2. The Core OOP Idea — Modeling the Real World

Before code, think about the concept.

Imagine you need to manage employees in a system. Without OOP:
```java
// Scattered, unrelated variables — no structure
String emp1Name = "Alice";
int emp1Age = 30;
double emp1Salary = 75000.0;

String emp2Name = "Bob";
int emp2Age = 25;
double emp2Salary = 60000.0;
```

With OOP, you define a **blueprint** (class) that groups related data and behavior:
```java
// Blueprint
class Employee {
    String name;
    int age;
    double salary;

    void displayInfo() {
        System.out.println(name + " | Age: " + age + " | Salary: " + salary);
    }
}

// Instances created from the blueprint
Employee emp1 = new Employee();
Employee emp2 = new Employee();
```

**Class = blueprint / template (exists in Method Area)**
**Object = instance created from the blueprint (exists on Heap)**

One class can create millions of objects. Each object has its own copy of instance variables
but shares the same method definitions.

---

## 3. Classes — Structure and Anatomy

```java
public class Employee {

    // ── FIELDS (instance variables) ─────────────────────────
    private String name;        // state — unique per object
    private int age;
    private double salary;

    // ── STATIC FIELD ─────────────────────────────────────────
    private static int employeeCount = 0;  // shared across all instances

    // ── CONSTRUCTOR ──────────────────────────────────────────
    public Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
        employeeCount++;
    }

    // ── INSTANCE METHODS ─────────────────────────────────────
    public void displayInfo() {
        System.out.println("Name: " + name + ", Age: " + age + ", Salary: " + salary);
    }

    public void giveRaise(double percent) {
        salary += salary * (percent / 100);
    }

    // ── GETTERS AND SETTERS ──────────────────────────────────
    public String getName()         { return name; }
    public void   setName(String n) { this.name = n; }

    // ── STATIC METHOD ────────────────────────────────────────
    public static int getEmployeeCount() {
        return employeeCount;
    }
}
```

---

## 4. Objects — Creation and Memory

### What Happens When You Write `new Employee(...)`

```java
Employee emp = new Employee("Alice", 30, 75000.0);
```

The JVM performs these steps:

**Step 1: Class Loading**
The JVM checks if `Employee.class` has been loaded. If not, the ClassLoader loads it into
the Method Area.

**Step 2: Memory Allocation on the Heap**
The JVM allocates a block of memory on the Heap large enough to hold all instance variables
of `Employee`.

**Step 3: Default Initialization**
All instance variables are set to their default values (`null`, `0`, `false`, `0.0`).

**Step 4: Constructor Execution**
The constructor runs, assigning the provided values to the instance variables.

**Step 5: Reference Returned**
The memory address (reference) of the new object is returned and stored in `emp` on the Stack.

### Memory Layout

```
Stack                           Heap
┌─────────────────┐             ┌──────────────────────────────────┐
│  emp = 0xC3F1   │ ──────────→ │  Employee object @ 0xC3F1        │
└─────────────────┘             │  name   = 0xD2A4 ──→ "Alice"     │
                                │  age    = 30                      │
                                │  salary = 75000.0                 │
                                └──────────────────────────────────┘

Method Area
┌──────────────────────────────────────────────────────┐
│  Employee class definition                           │
│  - field metadata                                    │
│  - method bytecode (displayInfo, giveRaise, etc.)    │
│  - static field: employeeCount = 1                   │
└──────────────────────────────────────────────────────┘
```

**Key insight:** Methods are NOT stored per object. All objects of the same class share
the single copy of method bytecode in the Method Area. Only instance variable values
are unique per object.

### Object Assignment — Reference Copying

```java
Employee emp1 = new Employee("Alice", 30, 75000.0);
Employee emp2 = emp1;   // copies the REFERENCE, not the object

emp2.setName("Bob");

System.out.println(emp1.getName());  // "Bob" — emp1 and emp2 point to the SAME object!
```

To create a truly independent copy, you need a **copy constructor** or a `clone()` method.

---

## 5. Constructors — Initializing Objects

A constructor is a special method that initializes a new object. It has:
- The **same name** as the class
- **No return type** (not even `void`)
- Runs automatically when `new` is called

### Default Constructor

If you write **no constructor at all**, the Java compiler automatically inserts a
**default no-argument constructor**:

```java
class Dog {
    String name;
    // Compiler inserts: public Dog() {}
}

Dog d = new Dog();  // works — uses compiler-generated default constructor
```

**Critical rule:** As soon as you define **any** constructor yourself, the compiler
does **NOT** generate the default constructor anymore.

```java
class Dog {
    String name;

    public Dog(String name) {   // you defined a constructor
        this.name = name;
    }
}

Dog d = new Dog();           // COMPILE ERROR — no-arg constructor no longer exists
Dog d = new Dog("Rex");      // CORRECT
```

### Parameterized Constructor

```java
public class Rectangle {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double area() {
        return width * height;
    }
}

Rectangle r = new Rectangle(5.0, 3.0);
System.out.println(r.area());  // 15.0
```

### Copy Constructor

Creates a new object that is an independent copy of an existing object:

```java
public class Rectangle {
    private double width;
    private double height;

    // Parameterized constructor
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    // Copy constructor
    public Rectangle(Rectangle other) {
        this.width  = other.width;
        this.height = other.height;
    }
}

Rectangle r1 = new Rectangle(5.0, 3.0);
Rectangle r2 = new Rectangle(r1);   // independent copy

r2.width = 10.0;
System.out.println(r1.width);  // still 5.0 — r1 is unaffected
```

### Constructor Overloading

You can have multiple constructors with different parameter lists:

```java
public class Person {
    private String name;
    private int age;

    public Person() {
        this("Unknown", 0);   // calls the two-arg constructor below
    }

    public Person(String name) {
        this(name, 0);        // calls the two-arg constructor below
    }

    public Person(String name, int age) {
        this.name = name;
        this.age  = age;
    }
}
```

---

## 6. The `this` Keyword — Five Uses

`this` is a reference to the **current object instance** — the object whose method or
constructor is currently executing.

### Use 1: Resolve Naming Conflicts (Most Common)

When a parameter name shadows an instance variable:

```java
public class Circle {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;  // this.radius = instance variable
                               // radius      = constructor parameter
    }
}
```

Without `this`, `radius = radius` would assign the parameter to itself — the instance
variable would remain at its default value `0.0`.

### Use 2: Call Another Constructor — `this()`

Must be the **first statement** in the constructor body:

```java
public Person() {
    this("Unknown", 0);   // delegates to Person(String, int)
}
```

This is called **constructor chaining** — reusing constructor logic without duplication.

### Use 3: Pass Current Object as Argument

```java
public class Button {
    public void click() {
        EventHandler.handle(this);  // passes the current Button object to the handler
    }
}
```

### Use 4: Return Current Object (Method Chaining / Builder Pattern)

```java
public class Builder {
    private String name;
    private int age;

    public Builder setName(String name) {
        this.name = name;
        return this;           // returns the same object
    }

    public Builder setAge(int age) {
        this.age = age;
        return this;
    }
}

// Enables fluent chaining:
Builder b = new Builder().setName("Alice").setAge(30);
```

### Use 5: Distinguish Static Context

`this` is NOT available in static methods — static methods belong to the class, not
to any instance. Trying to use `this` in a static method is a compile error.

```java
public static void staticMethod() {
    System.out.println(this);  // COMPILE ERROR — no instance in static context
}
```

---

## 7. Encapsulation — The First Pillar of OOP

Encapsulation means **bundling data (fields) and methods that operate on that data into
a single unit (class), and restricting direct external access to the data**.

In practice this means:
1. Make fields `private`
2. Provide `public` getter and setter methods to controlled access

### Without Encapsulation — The Problem

```java
class BankAccount {
    public double balance;   // anyone can access and modify directly
}

BankAccount account = new BankAccount();
account.balance = -99999;   // negative balance — logically invalid, but allowed!
```

### With Encapsulation — The Solution

```java
class BankAccount {
    private double balance;   // hidden from outside

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount > 0) {         // validation — enforced by the class
            balance += amount;
        }
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {  // validation
            balance -= amount;
        } else {
            System.out.println("Invalid withdrawal");
        }
    }
}
```

Now the balance can only be changed through `deposit()` and `withdraw()`, which enforce
business rules. Outside code can never set `balance = -99999` directly.

### Why Encapsulation Matters — The Real Benefits

1. **Validation:** Setters can reject invalid values before they corrupt state.
2. **Flexibility:** You can change the internal representation without breaking callers.
   (e.g., change `balance` from `double` to `BigDecimal` — only the getter/setter changes)
3. **Read-only and write-only fields:** Omit setter for read-only; omit getter for write-only.
4. **Debugging:** Every state change goes through a method — you can add a breakpoint or log.
5. **Invariants:** The class guarantees its state is always valid.

---

## 8. Access Modifiers — Controlling Visibility

Java has four access levels:

| Modifier    | Same Class | Same Package | Subclass | Everywhere |
|-------------|:----------:|:------------:|:--------:|:----------:|
| `private`   | ✅         | ❌           | ❌       | ❌         |
| (default)   | ✅         | ✅           | ❌       | ❌         |
| `protected` | ✅         | ✅           | ✅       | ❌         |
| `public`    | ✅         | ✅           | ✅       | ✅         |

### Best Practice: The Principle of Least Privilege

> **Start with the most restrictive access and only widen it when needed.**

- Fields → almost always `private`
- Internal helper methods → `private`
- Methods part of the class's API → `public`
- Methods meant for subclasses → `protected`

---

## 9. The Object Lifecycle — Creation to Garbage Collection

```
1. CLASS LOADING
   JVM loads Employee.class into Method Area (once per class)
          │
          ▼
2. OBJECT CREATION
   new Employee(...) → Heap allocation → default init → constructor runs
          │
          ▼
3. OBJECT IN USE
   References point to the object → methods called → state changes
          │
          ▼
4. OBJECT BECOMES UNREACHABLE
   All references go out of scope or are set to null
   emp = null;  ← object no longer reachable
          │
          ▼
5. GARBAGE COLLECTION
   GC identifies unreachable objects → reclaims Heap memory
   (timing is non-deterministic — GC decides when)
          │
          ▼
6. finalize() [DEPRECATED]
   Java 9+ deprecated finalize(). Use try-with-resources or Cleaner instead.
```

### What Makes an Object Eligible for GC?

```java
Employee emp = new Employee("Alice", 30, 75000.0);  // object reachable via emp

emp = null;   // reference removed — object now unreachable — eligible for GC

emp = new Employee("Bob", 25, 60000.0);  // old object orphaned — previous one eligible for GC
```

You cannot force garbage collection (`System.gc()` is only a hint, not a command).
The JVM decides when to run GC based on memory pressure.

---

## 10. static Fields and Methods Revisited

Now that we understand classes and objects, static becomes clearer:

```java
public class Employee {
    private String name;
    private static int count = 0;   // ONE copy, shared by ALL Employee objects

    public Employee(String name) {
        this.name = name;
        count++;   // every new Employee increments the shared counter
    }

    public static int getCount() {
        return count;   // static method can only access static members
    }
}

Employee e1 = new Employee("Alice");
Employee e2 = new Employee("Bob");
Employee e3 = new Employee("Charlie");

System.out.println(Employee.getCount());  // 3
```

```
Heap                          Method Area
┌────────────────┐            ┌──────────────────────────────┐
│ Employee @ e1  │            │ Employee class               │
│ name = "Alice" │            │ static count = 3             │
├────────────────┤            │ method bytecode: ...         │
│ Employee @ e2  │            └──────────────────────────────┘
│ name = "Bob"   │
├────────────────┤
│ Employee @ e3  │
│ name="Charlie" │
└────────────────┘
```

---

## 11. Common Mistakes Beginners Make

| Mistake                                    | Problem                                           | Fix                                               |
|--------------------------------------------|---------------------------------------------------|---------------------------------------------------|
| Public fields (no encapsulation)           | No validation, no control over state              | Make fields `private`, add getters/setters        |
| `this.x = x` missing `this`               | Parameter assigned to itself — field unchanged    | Always use `this.field` when names conflict       |
| Defining a constructor, losing default     | `new MyClass()` compile error                     | Add explicit no-arg constructor if needed         |
| `emp2 = emp1` thinking it copies the object| Both variables point to same object               | Use copy constructor or `clone()`                 |
| Calling instance method from static        | Compile error — no `this` reference               | Create an instance, or make method static         |
| `this()` not the first constructor statement| Compile error                                    | Put `this(...)` call as first line in constructor |
| Assuming GC runs immediately after `= null`| GC timing is non-deterministic                    | Don't rely on immediate GC; manage resources explicitly|

---

## 12. Best Practices

1. **Always encapsulate fields.** Make them `private` and expose behavior through methods,
   not raw data. Ask yourself: *"Does the caller need to know how I store this?"* — usually no.

2. **Initialize all fields in the constructor.** Don't rely on default values to set
   meaningful state — future readers won't know if `0` was intentional or forgotten.

3. **One responsibility per class.** A class should represent one clearly-defined concept.
   `Employee` handles employee data. It should not also handle database access or PDF generation.

4. **Keep constructors simple.** Constructors should initialize state and nothing else.
   Never call overridable methods from a constructor — it leads to initialization bugs
   in inheritance hierarchies.

5. **Use constructor chaining** (`this(...)`) to avoid duplicating initialization logic
   across multiple constructors.

6. **Validate in setters**, not just constructors. If state can be changed after creation,
   setters need the same validation as constructors.

---

## 13. Real-World Use Cases

- **Encapsulation** → Every POJO (Plain Old Java Object), DTO, Entity class in Spring Boot
- **Copy constructor** → Defensive copying in immutable-style APIs, cloning configuration objects
- **`this` for chaining** → Builder pattern (used in `StringBuilder`, `Stream.Builder`, Lombok)
- **Static fields** → Counters, constants (`Math.PI`), singleton instances
- **Object lifecycle** → Spring Bean lifecycle (creation → injection → use → destruction)
- **Access modifiers** → Library design — `public` API vs `private` implementation details

---

## 14. Common Interview Questions

**Q1: What is the difference between a class and an object?**
> A class is a blueprint or template that defines the structure (fields) and behavior
> (methods) of objects. It exists in the Method Area. An object is an instance created
> from the class — it exists on the Heap and has its own copy of instance variable values.
> One class can create many objects.

**Q2: What is encapsulation and why is it important?**
> Encapsulation is the practice of hiding internal state (making fields `private`) and
> exposing controlled access through methods (getters/setters). It ensures data integrity
> via validation, allows internal implementation to change without breaking callers,
> and enforces the class invariants.

**Q3: What is a constructor? How is it different from a method?**
> A constructor initializes a new object. It has the same name as the class, has no return
> type (not even `void`), and is called automatically by `new`. A method has a return type,
> has any name, and must be called explicitly. The compiler generates a default no-arg
> constructor only if you define no constructor at all.

**Q4: What is constructor chaining?**
> Calling one constructor from another using `this()`. It avoids duplicating initialization
> code. `this()` must be the first statement in the constructor body.

**Q5: What does `this` refer to in Java?**
> `this` is a reference to the current object instance — the object whose method or
> constructor is currently executing. It is used to disambiguate instance variables from
> parameters, call other constructors, pass the current object as an argument, and
> return the current object for method chaining.

---

## 15. Tricky Interview Questions

**Q: Can a constructor call another constructor of the same class?**
> Yes, using `this()` — constructor chaining. The `this()` call must be the very first
> statement in the constructor. You cannot have mutual recursion between constructors
> (A calling B, B calling A) — the compiler detects this as a recursive constructor
> invocation error.

**Q: Can a constructor be `private`?**
> Yes. A `private` constructor prevents any external code from creating instances directly.
> This is used in the **Singleton pattern** (only one instance allowed) and in utility
> classes (like `Math`, `Collections`) where no instances should be created at all.

**Q: What is the output?**
```java
class Counter {
    private static int count = 0;
    private int id;

    public Counter() {
        count++;
        id = count;
    }

    public static void main(String[] args) {
        Counter a = new Counter();
        Counter b = new Counter();
        Counter c = new Counter();
        System.out.println(a.id + " " + b.id + " " + c.id);
        System.out.println(Counter.count);
    }
}
```
> `1 2 3` and `3`. Each constructor call increments the shared `count` and assigns
> the current value to the instance's `id`. `count` is static — shared and accumulated.

**Q: If two objects have the same field values, are they equal in Java?**
> Not by default. `==` compares references — two objects at different memory addresses
> return `false` even with identical field values. To define meaningful equality,
> you must override `equals()` (and `hashCode()`) from the `Object` class.
> We cover this in the Object class phase.

---

## 16. Small Coding Exercises

1. Create a `BankAccount` class with:
   - `private` fields: `accountNumber (String)`, `balance (double)`, `owner (String)`
   - A parameterized constructor
   - `deposit(double amount)` — validates amount > 0
   - `withdraw(double amount)` — validates amount > 0 and <= balance
   - `getBalance()` getter
   - `displayInfo()` method
   - Test it from `main()`

2. Create a `Student` class demonstrating constructor chaining:
   - `Student()` → calls `Student(String)` with `"Unknown"`
   - `Student(String name)` → calls `Student(String, int)` with grade `0`
   - `Student(String name, int grade)` → initializes all fields
   - Verify all three constructors work from `main()`

3. Demonstrate the reference-copy trap:
   ```java
   // Create two Employee variables pointing to the same object
   // Show that changing state via one variable affects the other
   // Then implement a copy constructor and show they are independent
   ```

4. Create a `Counter` class with:
   - A `private static int totalCount` shared across all instances
   - An instance field `int id` set from `totalCount` on construction
   - A `static` method `getTotalCount()`
   - Create 5 instances and verify the count

5. Create a `Person` class and demonstrate all 5 uses of the `this` keyword
   in a single class:
   - Field disambiguation
   - Constructor chaining
   - Pass `this` to a method
   - Return `this` for chaining
   - Show the compile error when using `this` in a static method

6. Identify every encapsulation violation in the following class and rewrite it correctly:
   ```java
   public class Circle {
       public double radius;
       public String color;

       public Circle(double r, String c) {
           radius = r;
           color = c;
       }

       public double area() {
           return 3.14159 * radius * radius;
       }
   }
   ```

---

## 17. Summary and Revision Points

| Concept                       | Key Point                                                                       |
|-------------------------------|---------------------------------------------------------------------------------|
| Class vs Object               | Class = blueprint in Method Area; Object = instance on Heap                    |
| `new` keyword steps           | Load class → allocate Heap → default init → run constructor → return reference |
| Methods shared, fields unique | Method bytecode is in Method Area; instance variables are per-object on Heap   |
| Reference copy trap           | `emp2 = emp1` copies the reference — both point to the same object             |
| Default constructor           | Compiler-generated only when NO constructor is explicitly defined               |
| Constructor vs method         | No return type, same name as class, auto-called by `new`                       |
| Constructor chaining          | `this()` — must be the first statement; avoids code duplication                |
| `this` keyword                | Reference to current instance; 5 uses: disambiguate, chain, pass, return, NA in static |
| Encapsulation                 | `private` fields + public methods with validation = controlled, safe state     |
| Access modifiers              | private < (default) < protected < public — use least access necessary          |
| Static field                  | One copy per class in Method Area; shared by all instances                     |
| Object eligibility for GC     | When no live references point to it — JVM decides when to actually collect     |

---

## What's Coming in Phase 7

Phase 7 covers the next three pillars of OOP:
- **Inheritance** — `extends`, method overriding, `super`, the inheritance chain
- **Polymorphism** — compile-time (overloading) vs runtime (overriding), dynamic dispatch
- **Abstraction** — `abstract` classes and `interface`s, when to use which
- How the JVM resolves method calls at runtime using the **vtable (virtual method table)**

These three pillars build directly on the class/object foundation from this phase.
A weak understanding of Phase 6 will make Phase 7 confusing — so make sure constructors,
`this`, and encapsulation are solid before moving forward.

**Before moving to Phase 7:**
Complete the 6 exercises in Section 16. Exercise 3 (reference-copy trap) and
Exercise 5 (all 5 uses of `this`) are the most important ones to get right.
Share your answers when ready.
