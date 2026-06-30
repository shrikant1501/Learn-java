# Phase 10: Generics — Type Safety, Wildcards & Type Erasure

---

## Why This Phase Matters

Before generics (Java 1.4 and earlier), collections stored everything as `Object`.
Every retrieval required a cast. Every cast could fail at runtime with a `ClassCastException`.
There was no compile-time guarantee that a `List` of "employees" didn't accidentally contain
a `String`.

Generics, introduced in Java 5, moved these errors from **runtime to compile time** — the
safest possible place to catch a bug. But generics are also one of the most misunderstood
Java features because of:

- Wildcard syntax that looks intimidating (`? extends T`, `? super T`)
- Type erasure — generics disappear at runtime in ways that surprise developers
- Covariance rules that seem counterintuitive (`List<Dog>` is NOT a `List<Animal>`)

Every serious Java codebase uses generics heavily. The Collections Framework, Streams API,
Optional, CompletableFuture — all built on generics. Interviewing without understanding
them deeply puts you at a significant disadvantage.

---

## 1. Goal of This Phase

By the end of Phase 10, you will be able to:

- Explain why generics exist and what problem they solve
- Write generic classes, generic interfaces, and generic methods
- Use bounded type parameters (`<T extends Comparable<T>>`)
- Understand and apply wildcards — `?`, `? extends T`, `? super T`
- Explain type erasure — what generics compile to and why it matters
- Apply the PECS principle correctly
- Identify common generics pitfalls and compile errors

---

## 2. The Problem Generics Solve — Pre-Generics Java

Without generics, the only way to write reusable container classes was to use `Object`:

```java
// Pre-generics List (Java 1.4 style)
List employees = new ArrayList();
employees.add(new Employee("Alice"));
employees.add(new Employee("Bob"));
employees.add("Charlie");    // String accidentally added — NO compile error!

// Every retrieval requires a cast
Employee e = (Employee) employees.get(0);    // OK
Employee e2 = (Employee) employees.get(2);   // ClassCastException at RUNTIME!
```

The bugs only appeared at runtime — possibly in production, possibly in a rarely-executed
code path that no test covered.

### Generics Solution

```java
// With generics — type is declared at compile time
List<Employee> employees = new ArrayList<>();
employees.add(new Employee("Alice"));
employees.add(new Employee("Bob"));
employees.add("Charlie");    // COMPILE ERROR — caught immediately!

Employee e = employees.get(0);   // no cast needed — compiler knows the type
```

The compiler now enforces type correctness. The `ClassCastException` is impossible.
No casts needed. Intent is clear from the declaration.

---

## 3. Generic Classes

A generic class has one or more **type parameters** declared in angle brackets after
the class name:

```java
public class Box<T> {           // T is the type parameter — a placeholder
    private T content;

    public Box(T content) {
        this.content = content;
    }

    public T getContent() {
        return content;
    }

    public void setContent(T content) {
        this.content = content;
    }

    @Override
    public String toString() {
        return "Box[" + content + "]";
    }
}
```

### Using the Generic Class

```java
Box<String>  stringBox  = new Box<>("Hello");
Box<Integer> intBox     = new Box<>(42);
Box<Employee> empBox    = new Box<>(new Employee("Alice"));

String  s = stringBox.getContent();   // no cast — compiler knows it's String
Integer i = intBox.getContent();      // no cast — compiler knows it's Integer

stringBox.setContent(123);   // COMPILE ERROR — 123 is not a String
```

### The Diamond Operator (Java 7+)

The compiler can infer the type parameter on the right side:

```java
Box<String> box = new Box<String>("Hello");  // verbose — repeat type
Box<String> box = new Box<>("Hello");        // clean — diamond infers String
```

### Type Parameter Naming Conventions

| Letter | Conventional Meaning        |
|--------|-----------------------------|
| `T`    | Type (general purpose)      |
| `E`    | Element (in collections)    |
| `K`    | Key (in maps)               |
| `V`    | Value (in maps)             |
| `N`    | Number                      |
| `R`    | Return type                 |
| `S,U,V`| Second, third, fourth types |

---

## 4. Generic Methods

A method can be generic independently of whether its class is generic:

```java
public class Utility {

    // Generic method — type parameter declared BEFORE return type
    public static <T> T getFirst(List<T> list) {
        if (list == null || list.isEmpty()) return null;
        return list.get(0);
    }

    // Generic method with multiple type parameters
    public static <K, V> Map<V, K> invertMap(Map<K, V> original) {
        Map<V, K> inverted = new HashMap<>();
        for (Map.Entry<K, V> entry : original.entrySet()) {
            inverted.put(entry.getValue(), entry.getKey());
        }
        return inverted;
    }

    // Generic method that swaps array elements
    public static <T> void swap(T[] arr, int i, int j) {
        T temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

```java
List<String> names = List.of("Alice", "Bob", "Charlie");
String first = Utility.getFirst(names);   // type inferred as String — no cast

String[] words = {"Hello", "World"};
Utility.swap(words, 0, 1);   // ["World", "Hello"]
```

---

## 5. Bounded Type Parameters

Sometimes you want to restrict what types can be used as a type argument.

### Upper Bound — `<T extends SomeType>`

```java
// T must be a Number or a subclass of Number
public static <T extends Number> double sum(List<T> list) {
    double total = 0;
    for (T element : list) {
        total += element.doubleValue();  // safe — T is guaranteed to be a Number
    }
    return total;
}

sum(List.of(1, 2, 3));          // works — Integer extends Number
sum(List.of(1.5, 2.5, 3.0));    // works — Double extends Number
sum(List.of("a", "b"));         // COMPILE ERROR — String does not extend Number
```

### Multiple Bounds

A type parameter can have multiple bounds (one class, multiple interfaces):

```java
// T must extend Animal AND implement both Flyable and Swimmable
public <T extends Animal & Flyable & Swimmable> void process(T creature) {
    creature.eat();    // Animal method
    creature.fly();    // Flyable method
    creature.swim();   // Swimmable method
}
```

**Rule:** The class bound must come first, interfaces after the `&`.

---

## 6. Wildcards — The Most Confusing Part of Generics

Wildcards (`?`) represent an **unknown type** and appear in type arguments, not in type
parameter declarations.

### Unbounded Wildcard — `<?>`

Means "a List of some unknown type":

```java
public void printList(List<?> list) {   // accepts List<String>, List<Integer>, anything
    for (Object element : list) {
        System.out.println(element);
    }
}

printList(List.of("a", "b", "c"));   // works
printList(List.of(1, 2, 3));         // works
printList(List.of(new Employee())); // works
```

**Limitation:** You cannot add anything (except `null`) to a `List<?>` — the type
is unknown so the compiler cannot verify safety:

```java
List<?> list = new ArrayList<String>();
list.add("hello");   // COMPILE ERROR — cannot add to wildcard list
list.add(null);      // OK — null is valid for any type
```

---

## 7. The Critical Rule: `List<Dog>` is NOT a `List<Animal>`

This surprises every Java developer the first time. Let's understand why.

```java
List<Dog> dogs = new ArrayList<>();
dogs.add(new Dog("Rex"));

List<Animal> animals = dogs;    // COMPILE ERROR — even though Dog IS-A Animal!
```

**Why?** Imagine if this were allowed:

```java
List<Animal> animals = dogs;  // if this worked...
animals.add(new Cat("Whiskers"));   // Cat IS-A Animal, so this would be allowed
Dog d = dogs.get(1);   // ClassCastException — Cat is not a Dog!
```

Allowing `List<Dog>` to be assigned to `List<Animal>` would break type safety.
Java generics are **invariant** — `List<Dog>` and `List<Animal>` are completely
unrelated types, regardless of the Dog/Animal relationship.

**Arrays ARE covariant (a historical mistake):**
```java
Animal[] animals = new Dog[5];   // compiles — arrays are covariant
animals[0] = new Cat("Misty");   // ArrayStoreException at RUNTIME!
```

Generics were designed to avoid exactly this kind of runtime failure.

---

## 8. Upper Bounded Wildcard — `<? extends T>`

Means "a List of T or any subtype of T" — read-only (producer):

```java
// Accepts List<Animal>, List<Dog>, List<Cat> — any subtype of Animal
public double totalWeight(List<? extends Animal> animals) {
    double total = 0;
    for (Animal a : animals) {
        total += a.getWeight();
    }
    return total;
}

totalWeight(new ArrayList<Dog>());   // works
totalWeight(new ArrayList<Cat>());   // works
totalWeight(new ArrayList<Animal>()); // works
```

**You CANNOT add to `List<? extends T>`** — the compiler doesn't know the exact
type (is it `List<Dog>` or `List<Cat>`?), so adding anything would be unsafe:

```java
List<? extends Animal> animals = new ArrayList<Dog>();
animals.add(new Dog("Rex"));  // COMPILE ERROR — unsafe!
animals.add(new Animal());    // COMPILE ERROR — unsafe!
```

Upper bounded wildcard = **read from it, don't write to it**.

---

## 9. Lower Bounded Wildcard — `<? super T>`

Means "a List of T or any supertype of T" — write-only (consumer):

```java
// Accepts List<Dog>, List<Animal>, List<Object> — any supertype of Dog
public void addDogs(List<? super Dog> list) {
    list.add(new Dog("Rex"));    // safe — Dog is definitely a valid element
    list.add(new Dog("Buddy")); // safe
}

addDogs(new ArrayList<Dog>());     // works
addDogs(new ArrayList<Animal>());  // works
addDogs(new ArrayList<Object>());  // works
addDogs(new ArrayList<Cat>());     // COMPILE ERROR — Cat is not a supertype of Dog
```

**Reading from `List<? super T>` gives you `Object`** — the only guaranteed common type:

```java
List<? super Dog> list = new ArrayList<Animal>();
Object o = list.get(0);   // only Object — actual type is unknown
Dog d    = list.get(0);   // COMPILE ERROR — might not be a Dog
```

Lower bounded wildcard = **write to it, reading gives only `Object`**.

---

## 10. The PECS Principle — Producer Extends, Consumer Super

This mnemonic rule, coined by Joshua Bloch in *Effective Java*, tells you which
wildcard to use:

> **P**roducer **E**xtends, **C**onsumer **S**uper

- If a collection **produces** data that you read out → `<? extends T>`
- If a collection **consumes** data that you write in → `<? super T>`

```java
// Copy all elements from src into dst
// src PRODUCES elements → extends
// dst CONSUMES elements → super
public static <T> void copy(List<? super T> dst, List<? extends T> src) {
    for (T element : src) {
        dst.add(element);
    }
}

List<Dog>    dogs    = List.of(new Dog("Rex"), new Dog("Buddy"));
List<Animal> animals = new ArrayList<>();

copy(animals, dogs);  // dogs produces Dogs, animals consumes them — works!
```

**The rule simplified:**
```
Reading  (producer) → ? extends T
Writing  (consumer) → ? super T
Both               → T (exact type)
Neither            → ?  (unbounded)
```

---

## 11. Type Erasure — The Hidden Reality of Generics

This is the most important internal mechanism of generics. Understanding it explains
many seemingly inexplicable compile errors and limitations.

### What Type Erasure Does

At compile time, the compiler uses generic type information to check type safety.
At runtime, **all generic type information is erased**. The JVM has no knowledge of
generics — it only sees raw types.

```java
// What you write:
List<String> strings = new ArrayList<String>();
List<Integer> ints   = new ArrayList<Integer>();

// What the JVM actually sees after erasure:
List strings = new ArrayList();
List ints    = new ArrayList();
```

The compiler inserts casts where needed (from `Object` to the expected type) but the
runtime class is just `ArrayList`.

### Consequence 1: Same Class at Runtime

```java
List<String>  ls = new ArrayList<>();
List<Integer> li = new ArrayList<>();

System.out.println(ls.getClass() == li.getClass());  // true — both are ArrayList.class
System.out.println(ls.getClass().getName());          // java.util.ArrayList
```

### Consequence 2: Cannot Use `instanceof` with Generic Type

```java
List<String> list = new ArrayList<>();

if (list instanceof List<String>) { }  // COMPILE ERROR — generic type erased at runtime
if (list instanceof List)          { }  // OK — raw type check is fine
if (list instanceof List<?>)       { }  // OK — unbounded wildcard allowed
```

### Consequence 3: Cannot Create Generic Arrays

```java
T[] arr = new T[10];         // COMPILE ERROR — T is unknown at runtime due to erasure
T[] arr = (T[]) new Object[10];  // workaround — unchecked cast warning
```

### Consequence 4: Cannot Catch Generic Exception Types

```java
catch (SomeException<String> e) { }  // COMPILE ERROR — type erased, can't match at runtime
catch (SomeException e)          { }  // OK
```

### Why Was Type Erasure Chosen?

Backward compatibility. Java 5 introduced generics but had to remain compatible with
pre-generics code. By erasing generics at compile time and inserting casts, generics
worked with existing JVMs and existing non-generic code without changes.

### Erasure Rules

| Generic declaration     | After erasure                  |
|-------------------------|--------------------------------|
| `T`                     | `Object`                       |
| `T extends Number`      | `Number` (upper bound)         |
| `T extends A & B`       | `A` (first bound)              |
| `List<T>`               | `List`                         |
| `Map<K, V>`             | `Map`                          |

---

## 12. Generic Interfaces

```java
// Generic interface
public interface Repository<T, ID> {
    T findById(ID id);
    List<T> findAll();
    void save(T entity);
    void delete(ID id);
}

// Implementation specifies concrete types
public class UserRepository implements Repository<User, Long> {

    @Override
    public User findById(Long id) { /* ... */ return null; }

    @Override
    public List<User> findAll() { /* ... */ return null; }

    @Override
    public void save(User user) { /* ... */ }

    @Override
    public void delete(Long id) { /* ... */ }
}
```

This pattern is the foundation of Spring Data JPA (`JpaRepository<Entity, ID>`).

---

## 13. Raw Types — The Legacy Trap

A raw type is using a generic class without its type parameter. It exists only for
backward compatibility with pre-Java-5 code. Never use raw types in new code.

```java
// Raw type — heap pollution, unsafe
List list = new ArrayList();
list.add("hello");
list.add(42);
String s = (String) list.get(1);  // ClassCastException — back to pre-generics problems

// Correct — always specify the type
List<String> list = new ArrayList<>();
```

The compiler warns about raw types with `unchecked` warnings. These warnings exist
to tell you that type safety is not guaranteed.

---

## 14. Common Generics Mistakes

| Mistake                                     | Problem                                              | Fix                                            |
|---------------------------------------------|------------------------------------------------------|------------------------------------------------|
| `List<Animal> = List<Dog>`                  | Compile error — generics are invariant               | Use `List<? extends Animal>`                   |
| Adding to `List<? extends T>`               | Compile error — can't write to upper bounded wildcard| Use exact type or `List<? super T>`            |
| `instanceof List<String>`                   | Compile error — generic type erased at runtime       | Use `instanceof List<?>`                       |
| Creating generic array `new T[n]`           | Compile error — can't create generic arrays          | Use `(T[]) new Object[n]` or use `List<T>`     |
| Using raw type `List` instead of `List<T>`  | Unchecked warnings, loses type safety                | Always specify type parameter                  |
| Catching generic exception type             | Compile error — can't match erased type at runtime   | Catch raw exception type                       |

---

## 15. Best Practices

1. **Always specify type parameters.** Never use raw types in new code. Let the compiler
   protect you.

2. **Use `<? extends T>` when reading from a collection** (passing a collection to a method
   that only reads from it). This makes the method accept more types.

3. **Use `<? super T>` when writing into a collection** (passing a collection that will
   receive elements).

4. **Prefer generic methods over raw types** for utility operations. Type inference means
   you rarely need to specify the type explicitly at the call site.

5. **Use bounded wildcards to maximize API flexibility.** A method that takes
   `List<? extends Number>` is more useful than one that takes `List<Number>`.

6. **Do not use wildcards in return types.** It forces the caller to deal with wildcards,
   making the API harder to use. Use exact types or bounded type parameters in return types.

---

## 16. Real-World Use Cases

- **`List<T>`, `Map<K,V>`, `Set<T>`** → Every use of Java Collections is generics
- **`Optional<T>`** → Null-safe value container (covered in Java 8 phase)
- **`Comparable<T>`** → `class Employee implements Comparable<Employee>` for natural ordering
- **`Repository<T, ID>`** → Spring Data JPA base interface pattern
- **`Callable<T>`** → Represents a task returning a result of type T
- **`CompletableFuture<T>`** → Async computation returning T
- **`Pair<A,B>`, `Either<L,R>`** → Functional programming patterns
- **Generic DAO pattern** → Base CRUD operations typed to entity + ID

---

## 17. Common Interview Questions

**Q1: What is type erasure in Java?**
> Type erasure is the process by which the Java compiler removes all generic type
> information after compile-time type checking. At runtime, `List<String>` and
> `List<Integer>` are both just `List`. The compiler inserts casts where needed.
> Type erasure was chosen for backward compatibility with pre-Java-5 code.

**Q2: Why is `List<Dog>` not a subtype of `List<Animal>` even though `Dog extends Animal`?**
> Because generics are invariant. If `List<Dog>` were assignable to `List<Animal>`,
> you could add a `Cat` (which IS-A `Animal`) to what is actually a `List<Dog>`, causing
> a `ClassCastException` when you try to retrieve it as a `Dog`. Java arrays are covariant
> and this exact problem exists with arrays (`ArrayStoreException`). Generics were designed
> to catch this at compile time instead.

**Q3: What is the PECS principle?**
> Producer Extends, Consumer Super. If a parameterized collection produces values you
> read from it, use `? extends T`. If it consumes values you write into it, use
> `? super T`. If it does both, use the exact type `T`.

**Q4: What is the difference between `List<?>` and `List<Object>`?**
> `List<Object>` accepts only a `List` explicitly typed as `List<Object>` — you cannot
> pass a `List<String>` to a method taking `List<Object>`. `List<?>` accepts any
> parameterized `List` regardless of type — but you cannot add anything to it (except null).

**Q5: Can you create an instance of a generic type `T`?**
> Not directly — `new T()` is a compile error because `T` is erased to `Object` at
> runtime and the JVM doesn't know what constructor to call. Common workarounds are:
> passing a `Class<T>` parameter and using reflection (`clazz.getDeclaredConstructor().newInstance()`),
> or using a factory function (`Supplier<T>`).

---

## 18. Tricky Interview Questions

**Q: What is the output?**
```java
List<String>  ls = new ArrayList<>();
List<Integer> li = new ArrayList<>();
System.out.println(ls.getClass() == li.getClass());
```
> `true`. Due to type erasure, both are `ArrayList.class` at runtime.
> Generic type information does not exist at runtime.

**Q: Why does this compile?**
```java
List<String> list = new ArrayList<>();
list.add("hello");
Object obj = list;                     // fine — everything is an Object
List rawList = obj;                    // raw type — unchecked warning
rawList.add(42);                       // compiles with warning — heap pollution!
String s = list.get(1);               // ClassCastException at runtime!
```
> This is **heap pollution** — a raw type bypasses generic type checking, adding wrong-typed
> elements. The exception occurs at the point of retrieval, not insertion — making the bug
> hard to trace. This is why raw types are dangerous.

**Q: Will this compile? What happens?**
```java
public <T> T[] toArray(List<T> list) {
    return (T[]) list.toArray();
}
List<String> strings = List.of("a", "b");
String[] arr = toArray(strings);
```
> It compiles with an unchecked cast warning. At runtime it will throw a
> `ClassCastException` because `list.toArray()` returns `Object[]` and you cannot
> cast `Object[]` to `String[]`. Use `list.toArray(new String[0])` instead.

---

## 19. Small Coding Exercises

1. Create a generic `Pair<A, B>` class that holds two values of potentially different types.
   Include `getFirst()`, `getSecond()`, `swap()` (returns `Pair<B,A>`), and `toString()`.
   Test with `Pair<String, Integer>` and `Pair<Integer, Integer>`.

2. Write a generic method `<T extends Comparable<T>> T findMax(List<T> list)` that
   returns the maximum element. Test with `List<Integer>` and `List<String>`.

3. Write a generic stack class `Stack<T>` with:
   - `push(T item)`, `pop()`, `peek()`, `isEmpty()`, `size()`
   - Internal `ArrayList<T>` backing store
   - `pop()` and `peek()` should throw `EmptyStackException` if empty

4. Demonstrate the invariance rule:
   ```java
   List<Integer> ints = new ArrayList<>(List.of(1, 2, 3));
   // Try assigning to List<Number> — show compile error and explain why
   // Then fix using List<? extends Number> in a method that prints the sum
   ```

5. Apply PECS — write a `copyElements` method:
   - Source: `List<? extends Number>` (produces Numbers)
   - Destination: `List<? super Number>` (consumes Numbers)
   - Copy all elements from source to destination
   - Test with `List<Integer>` source and `List<Number>` destination

6. Demonstrate type erasure:
   - Create `List<String>` and `List<Integer>`
   - Print their `getClass()` and show they are equal
   - Show that `instanceof List<String>` causes a compile error
   - Show `instanceof List<?>` works

7. Write a generic method `<K, V> Map<V, List<K>> groupByValue(Map<K, V> input)` that
   inverts a map, grouping keys with the same value into a list.
   Example: `{a=1, b=2, c=1}` → `{1=[a,c], 2=[b]}`

---

## 20. Summary and Revision Points

| Concept                        | Key Point                                                                          |
|--------------------------------|------------------------------------------------------------------------------------|
| Why generics                   | Move type errors from runtime to compile time; eliminate casts                     |
| Type parameter syntax          | `class Box<T>`, `<T extends Number>`, `<K, V>`                                     |
| Diamond operator               | `new Box<>()` — compiler infers the type argument (Java 7+)                        |
| Generic method syntax          | Type parameter declared before return type: `public <T> T method(...)`            |
| Bounded type parameter         | `<T extends X>` — T must be X or subtype; access X's methods on T                 |
| Generics are invariant         | `List<Dog>` is NOT a `List<Animal>` — completely unrelated types                   |
| Unbounded wildcard `<?>`       | Any type; can read as Object; cannot add (except null)                             |
| Upper bounded `<? extends T>`  | T or subtype; read-only; producer side — use when collection produces values       |
| Lower bounded `<? super T>`    | T or supertype; write-friendly; consumer side — use when collection consumes values|
| PECS                           | Producer Extends, Consumer Super                                                   |
| Type erasure                   | Generic info erased at runtime; both `List<String>` and `List<Integer>` = `List`   |
| Erasure consequences           | No `instanceof` with generic type; no generic arrays; same class at runtime        |
| Raw types                      | Legacy only; heap pollution risk; never use in new code                            |
| Heap pollution                 | Raw type bypasses generics → ClassCastException at retrieval, not insertion        |

---

## What's Coming in Phase 11

Phase 11 covers the **Collections Framework** — the most used API in Java:
- `Collection` hierarchy — `List`, `Set`, `Queue`, `Deque`
- `Map` — `HashMap`, `LinkedHashMap`, `TreeMap`, `ConcurrentHashMap`
- Internal implementations — how `ArrayList`, `LinkedList`, `HashMap`, `TreeMap` work
- `Comparable` vs `Comparator` — natural ordering vs custom ordering
- `Iterator` and `ListIterator` — how iteration works internally
- Choosing the right collection — performance characteristics of each implementation

**Before moving to Phase 11:**
Complete the 7 exercises in Section 19. Exercise 2 (`findMax` with bounded type parameter)
and Exercise 5 (PECS application) are the most important for solidifying wildcard understanding.
Share your answers when ready.
