# Phase 7: Inheritance, Polymorphism & Abstraction

---

## Why This Phase Matters

This phase covers the three most powerful — and most misunderstood — pillars of OOP.

Inheritance, polymorphism, and abstraction are not just Java features. They are
**design tools** that let you:
- Eliminate duplicate code across related classes
- Write code that works with objects you haven't even created yet
- Design flexible systems that can be extended without being modified

Every major Java framework (Spring, Hibernate, JUnit) is built entirely on these concepts.
Every design pattern uses them. Every interview tests them — deeply.

The critical difference between a junior and senior developer is not knowing the syntax
of these features, but understanding **how the JVM executes them internally** and
**when to use each one wisely**.

---

## 1. Goal of This Phase

By the end of Phase 7, you will be able to:

- Use `extends` to build inheritance hierarchies correctly
- Explain what is and is not inherited from a parent class
- Use `super` to access parent constructors and methods
- Override methods correctly and explain runtime dynamic dispatch
- Distinguish compile-time polymorphism from runtime polymorphism
- Explain how the JVM resolves method calls using the vtable
- Design with `abstract` classes vs `interface`s and know when to use which
- Explain the IS-A relationship and how it applies to polymorphism

---

## 2. Inheritance — Building on Existing Classes

Inheritance allows a class (subclass/child) to acquire the fields and methods of another
class (superclass/parent), extending or specializing its behavior.

### The `extends` Keyword

```java
// Parent class (Superclass)
public class Animal {
    private String name;
    private int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age  = age;
    }

    public void eat() {
        System.out.println(name + " is eating.");
    }

    public void sleep() {
        System.out.println(name + " is sleeping.");
    }

    public String getName() { return name; }
    public int    getAge()  { return age;  }
}

// Child class (Subclass)
public class Dog extends Animal {
    private String breed;

    public Dog(String name, int age, String breed) {
        super(name, age);       // calls Animal's constructor — MANDATORY if parent has no default constructor
        this.breed = breed;
    }

    public void bark() {        // new behavior added by Dog
        System.out.println(getName() + " says: Woof!");
    }
}
```

```java
Dog dog = new Dog("Rex", 3, "Labrador");
dog.eat();    // inherited from Animal
dog.sleep();  // inherited from Animal
dog.bark();   // defined in Dog
```

### What Is and Is NOT Inherited

| Inherited                             | NOT Inherited                         |
|---------------------------------------|---------------------------------------|
| `public` and `protected` methods      | `private` fields                      |
| `public` and `protected` fields       | `private` methods                     |
| Instance initializer blocks           | Constructors                          |
| Static methods (accessible, not overridden) | Static initializer blocks        |

**Private fields are NOT inherited.** `Dog` cannot access `Animal`'s `name` directly —
it must use `getName()`. This is encapsulation working with inheritance.

**Constructors are NOT inherited.** Each class must define its own constructors.

### The Inheritance Chain in Memory

```java
Dog dog = new Dog("Rex", 3, "Labrador");
```

```
Heap — single object containing BOTH parent and child fields:
┌─────────────────────────────────────────────┐
│  Dog object                                  │
│  ── from Animal ──                           │
│  name  = "Rex"                               │
│  age   = 3                                   │
│  ── from Dog ──                              │
│  breed = "Labrador"                          │
└─────────────────────────────────────────────┘
```

A `Dog` object contains ALL fields from both `Animal` and `Dog` in a single Heap block.
There is no separate `Animal` object — it is one combined object.

### Constructor Chaining with `super()`

When a subclass constructor runs, the parent constructor MUST run first. Java enforces this:

- If you don't write `super(...)`, Java inserts `super()` (no-arg) automatically
- If the parent has no no-arg constructor, you MUST call `super(...)` explicitly with arguments

```java
public class Vehicle {
    private String brand;

    public Vehicle(String brand) {   // no default constructor
        this.brand = brand;
    }
}

public class Car extends Vehicle {
    private int doors;

    public Car(String brand, int doors) {
        super(brand);    // MANDATORY — Vehicle has no no-arg constructor
        this.doors = doors;
    }
}
```

**Constructor execution order (always top-down):**
```
new Car("Toyota", 4)
    │
    └─→ Car() runs super(brand) first
            │
            └─→ Vehicle(brand) runs  ← executes first
            ←   returns to Car()     ← then Car finishes
```

---

## 3. Method Overriding — Redefining Behavior

Overriding means providing a **new implementation** of a method in the subclass that
was already defined in the superclass.

```java
public class Animal {
    public void makeSound() {
        System.out.println("Some generic animal sound");
    }
}

public class Dog extends Animal {
    @Override
    public void makeSound() {    // overrides Animal's makeSound
        System.out.println("Woof!");
    }
}

public class Cat extends Animal {
    @Override
    public void makeSound() {    // overrides Animal's makeSound
        System.out.println("Meow!");
    }
}
```

### Rules for Overriding

| Rule                        | Detail                                                        |
|-----------------------------|---------------------------------------------------------------|
| Same method name            | Must exactly match the parent method name                     |
| Same parameter list         | Exact same types and order                                    |
| Return type                 | Same, or a **covariant** (subtype) return type (Java 5+)      |
| Access modifier             | Same or **more permissive** (cannot reduce visibility)        |
| `private` methods           | Cannot be overridden — they are invisible to subclasses       |
| `static` methods            | Cannot be overridden — they are **hidden**, not overridden    |
| `final` methods             | Cannot be overridden                                          |

### The `@Override` Annotation

Always use `@Override` when overriding. It tells the compiler to verify you are actually
overriding a parent method — catching typos and signature mismatches at compile time.

```java
@Override
public void mkeSound() {  // COMPILE ERROR — typo caught! No such method in parent
    System.out.println("Woof!");
}
```

Without `@Override`, this silently compiles as a brand new method — the override never
happens and you spend hours debugging.

### Calling the Parent's Version — `super.method()`

```java
public class Dog extends Animal {
    @Override
    public void makeSound() {
        super.makeSound();               // calls Animal's version first
        System.out.println("Woof!");     // then adds Dog's behavior
    }
}
```

---

## 4. Polymorphism — One Interface, Many Forms

Polymorphism is the ability to treat objects of different classes through a common type.

### Compile-Time Polymorphism (Static Binding / Method Overloading)

Resolved at **compile time** by the compiler based on argument types.
We covered this in Phase 4 (method overloading).

```java
print(42);       // compiler picks print(int)
print("hello");  // compiler picks print(String)
```

### Runtime Polymorphism (Dynamic Binding / Method Overriding)

Resolved at **runtime** by the JVM based on the actual object type.
This is the more powerful and important form.

```java
Animal a1 = new Dog("Rex", 3, "Labrador");  // Animal reference, Dog object
Animal a2 = new Cat("Whiskers", 2);         // Animal reference, Cat object
Animal a3 = new Animal("Generic", 1);       // Animal reference, Animal object

a1.makeSound();  // "Woof!"   — calls Dog's version
a2.makeSound();  // "Meow!"   — calls Cat's version
a3.makeSound();  // "Some generic animal sound"
```

**The reference type (`Animal`) is determined at compile time.**
**The actual method called is determined at runtime based on the object type.**

This is called **dynamic dispatch**.

### The IS-A Relationship

A `Dog` IS-A `Animal`. A `Cat` IS-A `Animal`.
Because of IS-A, you can assign a `Dog` to an `Animal` variable — this is called **upcasting**.

```java
Animal a = new Dog("Rex", 3, "Lab");   // upcast — implicit, always safe
Dog d = (Dog) a;                       // downcast — explicit, may throw ClassCastException
```

### Polymorphism's Real Power — Writing Flexible Code

```java
public void makeAllSoundsLoud(Animal[] animals) {
    for (Animal animal : animals) {
        animal.makeSound();   // correct method called for EACH actual type at runtime
    }
}

// Works with any mix of Dogs, Cats, Birds — you never need to change this method
Animal[] zoo = { new Dog("Rex",3,"Lab"), new Cat("Misty",2), new Dog("Buddy",5,"Poodle") };
makeAllSoundsLoud(zoo);
```

This method was written once and works with animal types that didn't exist when it was written.
**That is the essence of polymorphism.**

---

## 5. How the JVM Resolves Overridden Methods — The vtable

This is what interviewers want when they ask "explain dynamic dispatch internally."

The JVM uses a **virtual method table (vtable)** — a per-class table of method references.

When a class is loaded:
- The JVM creates a vtable for it
- The vtable contains pointers to the actual method implementations
- If a method is overridden, the child's vtable entry points to the child's version
- If not overridden, it points to the parent's version

```
Animal vtable:              Dog vtable:
┌─────────────────────┐     ┌─────────────────────┐
│ makeSound → Animal  │     │ makeSound → Dog      │  ← overridden, points to Dog
│ eat       → Animal  │     │ eat       → Animal   │  ← not overridden, inherited
│ sleep     → Animal  │     │ sleep     → Animal   │  ← not overridden, inherited
└─────────────────────┘     │ bark      → Dog      │  ← new method in Dog
                            └─────────────────────┘
```

When the JVM executes `a1.makeSound()`:
1. Looks up the vtable of the **actual object** (`Dog`) — not the reference type (`Animal`)
2. Finds `makeSound → Dog`
3. Calls `Dog.makeSound()`

This lookup adds negligible overhead but enables complete runtime flexibility.

---

## 6. Abstraction — Hiding Implementation, Exposing Interface

Abstraction means **defining what something does, without specifying how it does it**.

Java provides two mechanisms:
1. **Abstract classes** — partial abstraction
2. **Interfaces** — pure abstraction (contract)

---

## 7. Abstract Classes

An abstract class is a class that **cannot be instantiated** and may contain
**abstract methods** (declared but not implemented).

```java
public abstract class Shape {
    private String color;

    public Shape(String color) {
        this.color = color;
    }

    // Abstract method — subclasses MUST implement this
    public abstract double area();
    public abstract double perimeter();

    // Concrete method — shared implementation for all shapes
    public void displayInfo() {
        System.out.println("Shape: " + getClass().getSimpleName()
            + " | Color: " + color
            + " | Area: " + area());
    }

    public String getColor() { return color; }
}
```

```java
public class Circle extends Shape {
    private double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }

    @Override
    public double perimeter() {
        return 2 * Math.PI * radius;
    }
}

public class Rectangle extends Shape {
    private double width, height;

    public Rectangle(String color, double width, double height) {
        super(color);
        this.width  = width;
        this.height = height;
    }

    @Override
    public double area() { return width * height; }

    @Override
    public double perimeter() { return 2 * (width + height); }
}
```

```java
Shape s1 = new Circle("Red", 5.0);
Shape s2 = new Rectangle("Blue", 4.0, 6.0);

s1.displayInfo();   // "Shape: Circle | Color: Red | Area: 78.54"
s2.displayInfo();   // "Shape: Rectangle | Color: Blue | Area: 24.0"

Shape s3 = new Shape("Green");  // COMPILE ERROR — cannot instantiate abstract class
```

### Rules for Abstract Classes

- Declared with `abstract` keyword
- **Cannot be instantiated** directly
- Can have both abstract and concrete methods
- Can have constructors (called by subclass via `super()`)
- Can have fields, static methods, everything a normal class can have
- A subclass MUST implement ALL abstract methods — or be declared abstract itself

---

## 8. Interfaces — Pure Contracts

An interface defines **what** a class must do, with no say in **how** it does it.
Think of it as a contract: any class that `implements` this interface must provide
these methods.

```java
public interface Flyable {
    void fly();              // implicitly public abstract
    void land();
}

public interface Swimmable {
    void swim();
}
```

```java
public class Duck extends Animal implements Flyable, Swimmable {

    public Duck(String name, int age) {
        super(name, age);
    }

    @Override
    public void fly() {
        System.out.println(getName() + " is flying.");
    }

    @Override
    public void land() {
        System.out.println(getName() + " has landed.");
    }

    @Override
    public void swim() {
        System.out.println(getName() + " is swimming.");
    }

    @Override
    public void makeSound() {
        System.out.println("Quack!");
    }
}
```

### Interface Members (Java 8+ Evolution)

| Member type          | Java version | Description                                    |
|----------------------|--------------|------------------------------------------------|
| Abstract methods     | All          | `public abstract` by default                   |
| Constants            | All          | `public static final` by default               |
| `default` methods    | Java 8+      | Concrete methods with a default implementation |
| `static` methods     | Java 8+      | Utility methods belonging to the interface     |
| `private` methods    | Java 9+      | Helper methods for default methods             |

```java
public interface Printable {
    void print();  // abstract — must be implemented

    // Default method — provides a default implementation
    // implementing class can override this, or use as-is
    default void printTwice() {
        print();
        print();
    }

    // Static utility method
    static void printBanner() {
        System.out.println("=== PRINT JOB ===");
    }

    // Constant
    int MAX_COPIES = 100;   // implicitly public static final
}
```

---

## 9. Abstract Class vs Interface — The Critical Comparison

This is one of the most common interview questions. Know this table deeply.

| Feature                      | Abstract Class                         | Interface                                      |
|------------------------------|----------------------------------------|------------------------------------------------|
| Instantiation                | Cannot be instantiated                 | Cannot be instantiated                         |
| Methods                      | Abstract + concrete                    | Abstract + default + static + private (Java 9+)|
| Fields                       | Any type (instance, static, final)     | Only `public static final` constants           |
| Constructors                 | Can have constructors                  | Cannot have constructors                       |
| Inheritance                  | Single — one class extends one parent  | Multiple — one class can implement many        |
| Access modifiers on methods  | Any (`private`, `protected`, `public`) | `public` by default (private in Java 9+)       |
| State                        | Can maintain state (instance fields)   | Cannot maintain state (no instance fields)     |
| Use when                     | Classes share common state + behavior  | Define a capability/contract across unrelated classes |

### The Decision Rule

**Use an abstract class when:**
- Classes are closely related and share common state (fields) and/or behavior
- You want to provide a partial implementation that subclasses build upon
- Example: `Shape` (all shapes have a color, and share `displayInfo()`)

**Use an interface when:**
- You are defining a capability that unrelated classes might share
- You need multiple "inheritance" of contracts
- You are designing an API where the implementation is unknown
- Example: `Comparable`, `Serializable`, `Runnable`, `Flyable`

### Real-World Example

```java
// Abstract class — shared state and behavior
abstract class Vehicle {
    private String brand;
    private int year;
    // all vehicles have brand and year (state)
    // all vehicles start/stop (shared behavior pattern)
    public abstract void start();
    public abstract void stop();
}

// Interface — capability contract
interface Electric {
    void charge();
    int getBatteryLevel();
}

interface Autonomous {
    void enableAutoPilot();
}

// Tesla IS-A Vehicle, IS-A Electric, IS-A Autonomous
class Tesla extends Vehicle implements Electric, Autonomous {
    @Override public void start()           { System.out.println("Silent start"); }
    @Override public void stop()            { System.out.println("Regenerative stop"); }
    @Override public void charge()          { System.out.println("Charging..."); }
    @Override public int  getBatteryLevel() { return 85; }
    @Override public void enableAutoPilot() { System.out.println("Autopilot on"); }
}
```

---

## 10. The `final` Keyword in Inheritance

| Applied to  | Effect                                                              |
|-------------|---------------------------------------------------------------------|
| `final` class  | Cannot be extended — no subclasses allowed (`String`, `Integer`)  |
| `final` method | Cannot be overridden by subclasses                                |
| `final` field  | Value cannot be changed after initialization (constant)           |

```java
public final class ImmutablePoint {   // no one can extend this
    private final double x;           // value set once, never changed
    private final double y;

    public ImmutablePoint(double x, double y) {
        this.x = x;
        this.y = y;
    }

    public double getX() { return x; }
    public double getY() { return y; }
}
```

---

## 11. Casting — Upcasting and Downcasting

### Upcasting (Implicit — Always Safe)

Moving up the hierarchy — assigning a subclass object to a superclass reference:

```java
Dog dog = new Dog("Rex", 3, "Lab");
Animal animal = dog;   // upcast — implicit, no cast operator needed, always safe
```

After upcasting, only `Animal` methods are accessible through `animal`, even though
the object is still a `Dog`. The extra `Dog`-specific methods (`bark()`) are hidden.

### Downcasting (Explicit — May Throw Exception)

Moving down the hierarchy — casting a superclass reference back to a subclass type:

```java
Animal animal = new Dog("Rex", 3, "Lab");  // actually a Dog
Dog dog = (Dog) animal;    // downcast — explicit cast required
dog.bark();                // now Dog-specific methods accessible again
```

**Risk:** If the actual object is NOT the type you're casting to, you get
`ClassCastException` at runtime:

```java
Animal animal = new Cat("Misty", 2);
Dog dog = (Dog) animal;    // ClassCastException at runtime! Cat is not a Dog
```

### Safe Downcasting with `instanceof`

```java
if (animal instanceof Dog) {      // check before casting
    Dog dog = (Dog) animal;
    dog.bark();
}

// Java 16+ — Pattern Matching instanceof (cleaner)
if (animal instanceof Dog dog) {  // checks AND casts in one step
    dog.bark();
}
```

---

## 12. Common Mistakes Beginners Make

| Mistake                                    | Problem                                           | Fix                                               |
|--------------------------------------------|---------------------------------------------------|---------------------------------------------------|
| Forgetting `super()` in child constructor  | Compile error if parent has no default constructor| Explicitly call `super(args)` as first statement  |
| Overriding without `@Override`             | Typo creates new method, override never happens   | Always write `@Override`                          |
| Reducing access modifier in override       | Compile error — cannot narrow visibility          | Keep same or widen access modifier                |
| Overriding `static` methods                | Static methods are hidden, not overridden         | Use instance methods for polymorphism             |
| Instantiating abstract class directly      | Compile error                                     | Instantiate a concrete subclass                   |
| Using abstract class where interface fits  | Limits flexibility — one parent max in Java       | Prefer interface if no shared state needed        |
| Downcasting without `instanceof` check     | ClassCastException at runtime                     | Always check with `instanceof` before downcasting |
| Accessing parent private field in child    | Compile error — private not inherited             | Use getter method from parent                     |

---

## 13. Best Practices

1. **Favor composition over inheritance.** Inheritance creates tight coupling. Prefer
   composing objects (having a field of another type) over extending. Inherit only when
   a genuine IS-A relationship exists.

2. **Always use `@Override`.** No exceptions. It saves hours of debugging silent mistakes.

3. **Keep inheritance hierarchies shallow.** Deep chains (5+ levels) become hard to
   understand and maintain. Prefer 2–3 levels maximum.

4. **Code to an interface, not an implementation.** Declare variables as the interface type:
   ```java
   List<String> list = new ArrayList<>();   // not: ArrayList<String> list = ...
   ```
   This makes it trivial to swap implementations later.

5. **Abstract classes should model IS-A, interfaces should model CAN-DO.**
   `Dog IS-A Animal`. `Dog CAN-DO Swimmable`. This naming instinct guides the design.

6. **Don't call overridable methods from constructors.** If a parent constructor calls
   a method that a child overrides, the child's version runs before the child's constructor
   has initialized its fields — leading to subtle `NullPointerException`s.

---

## 14. Real-World Use Cases

- **Inheritance** → Spring's `HttpServlet` (extend it, override `doGet`/`doPost`)
- **Abstract classes** → `AbstractList`, `AbstractMap` in Java Collections Framework
- **Interfaces** → `Comparable`, `Runnable`, `Callable`, `Serializable`, `Cloneable`
- **Polymorphism** → Spring dependency injection — inject `UserRepository` interface,
  swap between `JpaUserRepository` or `InMemoryUserRepository` without changing calling code
- **`final` class** → `String`, `Integer`, all wrapper classes — immutability guaranteed
- **vtable dispatch** → Every virtual method call in a JVM application

---

## 15. Common Interview Questions

**Q1: What is the difference between method overloading and method overriding?**
> Overloading is multiple methods with the same name but different parameter lists in the
> same class — resolved at compile time (static binding). Overriding is a subclass
> redefining a parent's method with the same signature — resolved at runtime (dynamic binding).

**Q2: What is dynamic dispatch (runtime polymorphism)?**
> The JVM resolves which overridden method to call at runtime based on the actual type
> of the object, not the declared type of the reference. It uses the vtable (virtual method
> table) to look up the correct implementation for the actual object's class.

**Q3: What is the difference between an abstract class and an interface?**
> Abstract classes can have state (instance fields), constructors, and methods of any
> access level. Interfaces can only have constants and abstract/default/static methods.
> A class can extend only one abstract class but implement multiple interfaces. Use abstract
> class for closely related classes with shared state; use interface for defining a contract
> or capability that unrelated classes can fulfill.

**Q4: Can an interface extend another interface?**
> Yes. An interface can extend one or more interfaces using `extends`. A class implementing
> the child interface must implement all methods from both the child and parent interfaces.

**Q5: Can you override a `static` method?**
> No. Static methods belong to the class, not instances. If a subclass defines a static
> method with the same signature, it **hides** the parent's method — it does not override it.
> Dynamic dispatch does not apply to static methods.

---

## 16. Tricky Interview Questions

**Q: What is the output?**
```java
class Parent {
    public void print() { System.out.println("Parent"); }
}
class Child extends Parent {
    public void print() { System.out.println("Child"); }
}
public class Test {
    public static void main(String[] args) {
        Parent p = new Child();
        p.print();
    }
}
```
> `Child`. The reference type is `Parent`, but the object is a `Child`.
> Runtime polymorphism — the JVM looks up the vtable of the actual object (`Child`)
> and calls `Child.print()`.

**Q: What is the output?**
```java
class A {
    public A() { print(); }
    public void print() { System.out.println("A"); }
}
class B extends A {
    private int value = 10;
    @Override
    public void print() { System.out.println("B value=" + value); }
}
new B();
```
> `B value=0`. When `new B()` is called, `A`'s constructor runs first (before `B`'s fields
> are initialized). `A`'s constructor calls `print()` — which is overridden by `B`. But at
> this point `B`'s `value` field hasn't been initialized yet (still `0`). This is why
> calling overridable methods from constructors is dangerous.

**Q: Can an abstract class have a constructor?**
> Yes. Abstract classes can and should have constructors. They cannot be called directly
> (you can't do `new AbstractClass()`), but they ARE called via `super()` when a subclass
> is instantiated. This is how the abstract class initializes its own fields.

**Q: What is the difference between hiding and overriding?**
> **Overriding** applies to instance methods — the JVM uses the actual object's type
> (vtable lookup) to determine which version to call at runtime. **Hiding** applies to
> static methods — the compiler uses the reference type to determine which version to call
> at compile time. Dynamic dispatch never applies to hidden methods.

---

## 17. Small Coding Exercises

1. Create an inheritance hierarchy:
   - `Animal` (abstract) with abstract method `makeSound()` and concrete `sleep()`
   - `Dog extends Animal` — `makeSound()` prints `"Woof"`
   - `Cat extends Animal` — `makeSound()` prints `"Meow"`
   - `Bird extends Animal` — `makeSound()` prints `"Tweet"`
   - Write a method `makeAllSpeak(Animal[] animals)` that calls `makeSound()` on each —
     demonstrate polymorphism

2. Create a `Shape` abstract class with abstract methods `area()` and `perimeter()`.
   Implement `Circle`, `Rectangle`, and `Triangle`. Store all three in a `Shape[]` array
   and print each shape's area using a loop — one loop, three types, no if-else.

3. Define a `Payable` interface with `double calculatePay()`.
   Implement it in `FullTimeEmployee` (monthly salary) and `Contractor` (hourly rate × hours).
   Process a `Payable[]` array to print total payroll.

4. Demonstrate the constructor execution order:
   - `A` → `B extends A` → `C extends B`
   - Each constructor prints `"A constructor"`, `"B constructor"`, `"C constructor"`
   - Create `new C()` and verify the order

5. Show the downcasting `ClassCastException` trap:
   - Create `Animal[] arr = {new Dog(...), new Cat(...), new Dog(...)}`
   - Attempt `Dog d = (Dog) arr[1]` and catch the exception
   - Fix it using `instanceof` check

6. Create an interface `Describable` with a `default` method `describe()` that prints
   `"I am a " + getClass().getSimpleName()`. Implement it in `Book` and `Car` classes.
   Show that both get the default behavior without writing any method body.

---

## 18. Summary and Revision Points

| Concept                     | Key Point                                                                       |
|-----------------------------|---------------------------------------------------------------------------------|
| Inheritance                 | Child acquires parent's non-private members; extends a single class             |
| `super()`                   | Calls parent constructor; must be first statement; mandatory if no parent default|
| `super.method()`            | Calls parent's version of an overridden method from the child                  |
| What is inherited           | public/protected fields and methods; NOT private, NOT constructors              |
| Method overriding rules     | Same name + params; same/wider access; same/covariant return; not final/static  |
| `@Override`                 | Always use it — compiler verifies the override is valid                         |
| Runtime polymorphism        | JVM resolves method at runtime from actual object's vtable, not reference type  |
| vtable                      | Per-class table mapping method names to their actual implementations            |
| Abstract class              | Cannot instantiate; can have state + partial implementation; single inheritance |
| Interface                   | Pure contract; no state; multiple implementation allowed; default methods (Java 8+)|
| Abstract class vs interface | State + IS-A → abstract class; contract + CAN-DO → interface                   |
| Upcasting                   | Implicit, always safe; hides subclass-specific methods                          |
| Downcasting                 | Explicit; may throw ClassCastException; always guard with `instanceof`          |
| `final` class/method        | No subclassing / no overriding — used for immutability and security             |
| Calling overridable in ctor | Dangerous — child fields not yet initialized when parent ctor runs              |

---

## What's Coming in Phase 8

Phase 8 covers the remaining foundational OOP topics:
- **`static` keyword** — deep dive: static blocks, static imports, why `main` is static
- **`final` keyword** — final variables, blank finals, effectively final (Java 8+)
- **The `Object` class** — `equals()`, `hashCode()`, `toString()`, `clone()` contract
- **Wrapper Classes** — autoboxing/unboxing, Integer cache, the `==` trap on Integer
- **Enums** — what they compile to, methods on enums, enum in switch

These are smaller topics individually but packed with interview traps and production gotchas.

**Before moving to Phase 8:**
Complete the 6 exercises in Section 17 — especially Exercise 2 (Shape array, no if-else)
and Exercise 4 (constructor execution order). These directly test runtime polymorphism.
Share your answers when ready.
