# Phase 4: Methods — Declaration, Overloading, Pass by Value & Recursion

---

## Why This Phase Matters

Methods are the fundamental unit of behavior in Java. Every action your program takes
happens inside a method. But most developers only learn the surface — how to declare and
call a method — without understanding:

- What the JVM actually does when a method is called (stack frames)
- Why Java is strictly **pass by value** — even for objects — and what that truly means
- How the compiler resolves **overloaded** methods at compile time
- How **recursion** works in memory and why it can crash your program
- What **varargs** compiles to under the hood

These internals are tested heavily in interviews and are the root cause of some of the
most confusing bugs developers encounter in production code.

---

## 1. Goal of This Phase

By the end of Phase 4, you will be able to:

- Declare methods with correct syntax — access modifiers, return types, parameters
- Explain what happens in JVM memory (the call stack) during every method call
- Clearly explain Java's pass-by-value semantics for both primitives and objects
- Define and resolve method overloading like the compiler does
- Write recursive methods and understand their memory cost
- Use `varargs` correctly and know their pitfalls

---

## 2. What Is a Method?

A method is a named block of code that performs a specific task. It encapsulates behavior,
promotes reuse, and makes code readable and testable.

```
[access modifier] [static?] [return type] methodName([parameters]) {
    // body
    [return value;]
}
```

### Simple Example

```java
public class Calculator {

    // A method that takes two ints, returns their sum
    public int add(int a, int b) {
        return a + b;
    }

    // A method that takes nothing, returns nothing
    public void printGreeting() {
        System.out.println("Hello!");
    }

    // A static method — belongs to the class, not an instance
    public static int square(int n) {
        return n * n;
    }
}
```

### The Parts of a Method Signature

```
public    int    add    (int a, int b)
  │        │      │           │
  │        │      │     parameter list
  │        │   method name
  │     return type
access modifier
```

The **method signature** (used by the compiler) = method name + parameter types.
Return type and access modifier are NOT part of the signature.

---

## 3. How the JVM Executes a Method — The Call Stack

This is the most important internal mechanism to understand for methods.

### The Call Stack

The JVM maintains a **call stack** (also called the execution stack). Every time a method
is invoked, the JVM pushes a new **stack frame** onto the call stack. When the method
returns, its frame is popped off.

**Each stack frame contains:**
- Local variables (including method parameters)
- The operand stack (intermediate computation values)
- A reference to the runtime constant pool
- The return address (where to continue after this method returns)

### Visual: What Happens During Method Calls

```java
public class Demo {
    public static void main(String[] args) {  // Frame 1 pushed
        int result = add(3, 4);               // Frame 2 pushed
        System.out.println(result);           // Frame 3 pushed, then popped
    }                                         // Frame 1 popped

    public static int add(int a, int b) {     // Frame 2
        int sum = a + b;                      // local variable in Frame 2
        return sum;                           // Frame 2 popped, sum returned
    }
}
```

```
Call Stack during add(3, 4):

┌─────────────────────┐  ← top of stack
│  add()              │
│  a = 3, b = 4       │
│  sum = 7            │
│  return address     │
├─────────────────────┤
│  main()             │
│  args = [...]       │
│  result = ?         │  ← waiting for add() to return
│  return address     │
└─────────────────────┘  ← bottom of stack
```

After `add()` returns `7`:
- `add()` frame is popped
- `7` is placed into `result` in `main()`'s frame
- `main()` continues executing

### Stack Overflow Error

Each thread has a fixed-size stack (typically 512KB–1MB by default).
If method calls nest too deeply (usually via unbounded recursion), the stack runs out of
space and the JVM throws:

```
java.lang.StackOverflowError
```

This is a runtime error, not an exception — it indicates the call stack is exhausted.

---

## 4. return Statement

Every non-`void` method must return a value of its declared type.

```java
public int max(int a, int b) {
    if (a > b) {
        return a;    // exits method immediately, returns a
    }
    return b;        // reached only if a <= b
}
```

**`return` in `void` methods:**
```java
public void printIfPositive(int n) {
    if (n <= 0) {
        return;   // early exit — no value needed
    }
    System.out.println(n);
}
```

**Rule:** The compiler checks every possible execution path in a non-`void` method.
If any path can be reached without a `return` statement, it is a compile error.

```java
public int sign(int n) {
    if (n > 0) return 1;
    if (n < 0) return -1;
    // COMPILE ERROR — what if n == 0? No return statement covers this path
}

public int sign(int n) {
    if (n > 0) return 1;
    if (n < 0) return -1;
    return 0;   // CORRECT — all paths covered
}
```

---

## 5. Pass by Value — The Most Misunderstood Java Concept

This is one of the most common misconceptions in Java and a guaranteed interview topic.

### The Rule — Say It Out Loud

> **Java is ALWAYS pass by value. Always. Without exception.**

### What This Means for Primitives

When you pass a primitive to a method, the method receives a **copy** of the value.
Changes inside the method do NOT affect the original variable.

```java
public static void main(String[] args) {
    int x = 10;
    modify(x);
    System.out.println(x);  // still 10 — original unchanged
}

public static void modify(int num) {
    num = 99;   // modifies the LOCAL COPY inside this stack frame
                // has zero effect on x in main()
}
```

```
Stack during modify(x):

┌──────────────────┐
│  modify()        │
│  num = 10 → 99  │  ← copy of x, not x itself
├──────────────────┤
│  main()          │
│  x = 10          │  ← untouched
└──────────────────┘
```

### What This Means for Objects — The Common Trap

When you pass an object to a method, the method receives a **copy of the reference**
(the memory address). Both the original and the copy point to the **same object on the Heap**.

This means:
- **You CAN modify the object's internal state** through the reference copy — both references
  point to the same object
- **You CANNOT reassign the original reference** — reassigning the local copy only affects
  the local frame

```java
public static void main(String[] args) {
    int[] arr = {1, 2, 3};
    changeContent(arr);
    System.out.println(arr[0]);  // prints 99 — object content WAS changed

    reassign(arr);
    System.out.println(arr[0]);  // still 99 — reassignment did NOT affect original
}

public static void changeContent(int[] array) {
    array[0] = 99;   // modifies the OBJECT that the reference points to — visible outside
}

public static void reassign(int[] array) {
    array = new int[]{7, 8, 9};  // changes LOCAL COPY of reference only
                                  // original arr in main() still points to {99, 2, 3}
}
```

### The Memory Picture

```
Before changeContent(arr):

Stack                     Heap
┌────────────────┐        ┌───────────────────┐
│ main()         │        │  int[] {1, 2, 3}  │
│ arr = 0xABCD ──┼──────→ │  address: 0xABCD  │
└────────────────┘        └───────────────────┘

During changeContent(array):

Stack                     Heap
┌────────────────┐        ┌───────────────────┐
│changeContent() │        │  int[] {99, 2, 3} │  ← MODIFIED
│ array = 0xABCD─┼──────→ │  address: 0xABCD  │
├────────────────┤        └───────────────────┘
│ main()         │                ↑
│ arr = 0xABCD ──┼────────────────┘  ← both point to same object
└────────────────┘

During reassign(array):

Stack                     Heap
┌────────────────┐        ┌───────────────────┐
│ reassign()     │        │  int[] {99, 2, 3} │  ← arr still points here
│ array = 0xNEW ─┼──────→ │  new int[]{7,8,9} │
├────────────────┤        └───────────────────┘
│ main()         │
│ arr = 0xABCD   │  ← unchanged — reassignment in reassign() had no effect
└────────────────┘
```

### The Interview-Ready Summary

| What is passed    | Method receives          | Can modify object state? | Can reassign caller's variable? |
|-------------------|--------------------------|--------------------------|----------------------------------|
| Primitive         | Copy of value            | N/A                      | No                               |
| Object reference  | Copy of reference        | Yes                      | No                               |

> **"Java passes the value of the reference, not the reference itself."**
> This is why people sometimes say "pass by reference" — because you can mutate the object —
> but that is technically incorrect. The reference itself is passed by value.

---

## 6. Method Overloading — Same Name, Different Signatures

Method overloading allows multiple methods in the same class to share the same name,
as long as their **parameter lists differ** (number, type, or order of parameters).

```java
public class Printer {

    public void print(int n) {
        System.out.println("int: " + n);
    }

    public void print(double d) {
        System.out.println("double: " + d);
    }

    public void print(String s) {
        System.out.println("String: " + s);
    }

    public void print(int a, int b) {
        System.out.println("two ints: " + a + ", " + b);
    }
}
```

### How the Compiler Resolves Overloaded Methods

This is called **static dispatch** — the compiler decides which overloaded method to call
at **compile time**, based on the declared types of the arguments.

The compiler follows these steps (in order):

**Step 1: Exact match**
```java
print(42);        // calls print(int) — exact match
print(3.14);      // calls print(double) — exact match
print("hello");   // calls print(String) — exact match
```

**Step 2: Widening conversion (if no exact match)**
```java
byte b = 5;
print(b);   // no print(byte) exists → widens to print(int) automatically
```

**Step 3: Autoboxing (if no widening match)**
```java
print(Integer.valueOf(5));  // boxes int → calls print(Integer) if it exists
```

**Step 4: Varargs (if nothing else matches)**

### What is NOT valid overloading

```java
// INVALID — same parameter list, only return type differs
// Compile error — return type is not part of the signature
public int getValue() { return 1; }
public double getValue() { return 1.0; }  // ERROR
```

### Why Overloading Exists

Overloading makes APIs cleaner. Instead of `printInt()`, `printDouble()`, `printString()`,
you use one intuitive name `print()`. The compiler picks the right version.
`System.out.println()` is a perfect real-world example — it has 10 overloaded versions.

---

## 7. Recursion — A Method That Calls Itself

A recursive method calls itself to break a problem into smaller sub-problems.

### Anatomy of a Recursive Method

Every correct recursive method has exactly two parts:

1. **Base case** — the stopping condition. Without this, recursion is infinite.
2. **Recursive case** — the call to itself with a simpler/smaller input.

```java
public static int factorial(int n) {
    // Base case — stop recursion
    if (n == 0 || n == 1) {
        return 1;
    }
    // Recursive case — calls itself with n-1
    return n * factorial(n - 1);
}
```

### How Recursion Uses the Call Stack

```java
factorial(4)
```

```
Call Stack builds up:               Then unwinds:

┌─────────────────┐
│ factorial(1)    │  returns 1
├─────────────────┤
│ factorial(2)    │  returns 2 * 1 = 2
├─────────────────┤
│ factorial(3)    │  returns 3 * 2 = 6
├─────────────────┤
│ factorial(4)    │  returns 4 * 6 = 24
├─────────────────┤
│ main()          │  receives 24
└─────────────────┘
```

Each recursive call adds a new frame. Each return pops a frame. The final result
bubbles back up through all the frames.

### The Fibonacci Example

```java
public static int fibonacci(int n) {
    if (n <= 1) return n;                          // base cases: fib(0)=0, fib(1)=1
    return fibonacci(n - 1) + fibonacci(n - 2);   // recursive case
}
```

**Warning:** This naive implementation has exponential time complexity O(2ⁿ).
`fibonacci(50)` makes over a trillion recursive calls. This is a classic interview
discussion point about recursion vs dynamic programming / memoization.

### Recursion vs Iteration — Trade-offs

| Aspect         | Recursion                               | Iteration                              |
|----------------|-----------------------------------------|----------------------------------------|
| Readability    | Often cleaner for tree/graph problems   | Cleaner for simple loops               |
| Memory         | Uses call stack — StackOverflowError risk | Uses loop variable — minimal memory   |
| Performance    | Overhead of stack frame per call        | Generally faster                       |
| Best for       | Trees, graphs, divide & conquer, parsing| Arrays, counting, linear processing    |

**Rule of thumb:** If you can solve it cleanly with a loop, use a loop. Use recursion
when the problem is naturally hierarchical (trees, file directories, nested structures).

---

## 8. Variable Arguments — varargs

`varargs` allows a method to accept **zero or more arguments** of the same type.

```java
public static int sum(int... numbers) {
    int total = 0;
    for (int n : numbers) {
        total += n;
    }
    return total;
}

// Can be called with any number of arguments:
sum();              // 0
sum(1);             // 1
sum(1, 2, 3);       // 6
sum(1, 2, 3, 4, 5); // 15
```

### What varargs Compiles To

`int... numbers` is syntactic sugar for `int[] numbers`. The compiler automatically
wraps the arguments into an array before calling the method.

```java
sum(1, 2, 3)
// compiler generates:
sum(new int[]{1, 2, 3})
```

This means inside the method, `numbers` is just a regular array — you can use `.length`,
iterate with enhanced `for`, etc.

### varargs Rules

1. A method can have **only one** varargs parameter
2. The varargs parameter must be **last** in the parameter list

```java
public void log(String level, String... messages) { ... }  // valid
public void log(String... messages, String level) { ... }  // COMPILE ERROR
public void log(int... a, String... b) { ... }             // COMPILE ERROR
```

### varargs and Overloading — A Tricky Case

```java
public static void display(String s) {
    System.out.println("Single: " + s);
}

public static void display(String... s) {
    System.out.println("Varargs");
}

display("hello");  // calls display(String) — exact match wins over varargs
```

The compiler prefers the exact-match overload over the varargs overload.

---

## 9. static Methods vs Instance Methods

### Static Methods

- Belong to the **class**, not to any object
- Called on the class name: `ClassName.methodName()`
- Cannot access instance variables or call instance methods directly
- No `this` reference available

```java
public class MathUtils {
    public static int add(int a, int b) {
        return a + b;
    }
}

// Call without creating an object:
int result = MathUtils.add(3, 5);
```

### Instance Methods

- Belong to a specific **object instance**
- Can access instance variables via `this`
- Called on an object reference: `object.methodName()`

```java
public class Circle {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double area() {           // instance method — uses this.radius
        return Math.PI * radius * radius;
    }
}

Circle c = new Circle(5.0);
double area = c.area();   // called on an instance
```

### When to Use Which

| Use `static` when...                              | Use instance when...                    |
|---------------------------------------------------|-----------------------------------------|
| Method doesn't need object state                  | Method operates on or modifies object state |
| Utility/helper methods (Math, Arrays, Collections)| Business logic tied to an object       |
| Factory methods                                   | Methods that vary per object            |

---

## 10. Common Mistakes Beginners Make

| Mistake                                    | Problem                                       | Fix                                            |
|--------------------------------------------|-----------------------------------------------|------------------------------------------------|
| Expecting primitive to change after method | Primitives are passed by value — copy only    | Return the new value instead                   |
| Thinking object reassignment affects caller| Reassigning reference only changes local copy | Only mutating object state is visible outside  |
| Missing base case in recursion             | StackOverflowError                            | Always define a clear base case                |
| Overloading by return type only            | Compile error — not valid overloading         | Change parameter types/count                   |
| Calling instance method from static context| Compile error — no `this` in static methods  | Make method static or create an instance       |
| Using varargs not as last parameter        | Compile error                                 | Move varargs to last position                  |
| Forgetting `return` on a code path         | Compile error                                 | Ensure all paths return a value                |

---

## 11. Best Practices

1. **Keep methods small and focused.** A method should do one thing and do it well.
   If it needs a long comment to explain what it does, it probably should be split.

2. **Name methods as verbs** that describe their action:
   `calculateTax()`, `getUserById()`, `validateInput()` — not `taxCalc()` or `doStuff()`.

3. **Prefer returning values over modifying parameters.** Methods that return new values
   are easier to test and reason about than methods that modify objects passed in.

4. **Limit parameters to 3–4 maximum.** More than that is a sign the method is doing
   too much, or a parameter object should be introduced.

5. **Use `static` for pure utility methods** that don't depend on object state — they are
   easier to test and have no hidden dependencies.

6. **Document non-obvious method contracts** with comments:
   - What `null` inputs mean
   - What the method throws
   - Any preconditions on parameters

---

## 12. Real-World Use Cases

- **Overloading** → `System.out.println()` (10 overloads), `String.valueOf()`, `Math.max()`
- **Recursion** → Directory/file tree traversal, JSON/XML parsing, merge sort, quick sort
- **varargs** → Logging frameworks (`log.info("User {} logged in", userId)`), test assertions
- **Static methods** → Utility classes (`Collections.sort()`, `Arrays.fill()`, `Math.sqrt()`)
- **Pass by value** → Understanding why DTO (Data Transfer Object) patterns copy data
- **Call stack** → Reading stack traces in production logs to diagnose exceptions

---

## 13. Common Interview Questions

**Q1: Is Java pass by value or pass by reference?**
> Java is strictly **pass by value**. For primitives, a copy of the value is passed.
> For objects, a copy of the reference (memory address) is passed. This means you can
> mutate the object the reference points to, but you cannot make the caller's variable
> point to a different object.

**Q2: What is method overloading and how does the compiler resolve it?**
> Overloading is defining multiple methods with the same name but different parameter lists
> in the same class. The compiler resolves which version to call at compile time (static
> dispatch) by matching the argument types: first exact match, then widening, then
> autoboxing, then varargs.

**Q3: What is a StackOverflowError and what causes it?**
> It is a runtime error thrown when the JVM's call stack runs out of space. The most
> common cause is unbounded recursion — a recursive method with no base case, or a base
> case that is never reached.

**Q4: Can you overload a method by changing only the return type?**
> No. Return type is not part of the method signature. Two methods with the same name and
> same parameter types but different return types cause a compile error.

---

## 14. Tricky Interview Questions

**Q: What is the output?**
```java
public static void main(String[] args) {
    StringBuilder sb = new StringBuilder("Hello");
    append(sb);
    System.out.println(sb);
}

public static void append(StringBuilder s) {
    s.append(" World");
}
```
> `Hello World`. A copy of the reference to the `StringBuilder` object is passed.
> Both `sb` in `main` and `s` in `append` point to the same object on the Heap.
> Calling `.append()` mutates the object — visible from `main`.

**Q: What is the output?**
```java
public static void main(String[] args) {
    StringBuilder sb = new StringBuilder("Hello");
    replace(sb);
    System.out.println(sb);
}

public static void replace(StringBuilder s) {
    s = new StringBuilder("World");  // reassigns LOCAL reference only
}
```
> `Hello`. The reassignment `s = new StringBuilder(...)` only changes the local copy
> of the reference inside `replace()`. The `sb` variable in `main` still points to
> the original `"Hello"` object.

**Q: Which overloaded method is called and why?**
```java
public static void test(int a, double b) { System.out.println("int-double"); }
public static void test(double a, int b) { System.out.println("double-int"); }

test(1, 2);  // what happens?
```
> **Compile error — ambiguous method call.** `test(1, 2)` could match either overload
> via widening (1 widens to double, or 2 widens to double). The compiler cannot determine
> which one to call and reports an ambiguity error.

**Q: What is the maximum depth of recursion in Java?**
> It depends on the stack size (configurable with `-Xss` JVM flag) and the size of each
> stack frame. Larger local variable sets mean fewer frames fit. Default stack is typically
> 512KB–1MB, giving roughly 1,000–10,000 recursive calls depending on frame size.

---

## 15. Small Coding Exercises

1. Write an overloaded method `area()` that:
   - Takes one `double` (radius) and returns the area of a circle
   - Takes two `doubles` (length, width) and returns the area of a rectangle
   - Takes one `double` (side) and returns the area of a square

2. Write a method `swap(int a, int b)` that tries to swap two integers.
   Call it from `main` and print before and after. Explain why the swap does or does not work.

3. Write a recursive method `power(int base, int exp)` that calculates base^exp
   without using `Math.pow()`. Identify the base case and recursive case clearly.

4. Write a `sum(int... numbers)` varargs method. Then call it with:
   - No arguments
   - One argument
   - Five arguments
   - An existing `int[]` array

5. Predict the output and explain each line:
   ```java
   public static void main(String[] args) {
       int[] arr = {1, 2, 3};
       int x = 10;
       modify(arr, x);
       System.out.println(arr[0]);
       System.out.println(x);
   }

   public static void modify(int[] array, int num) {
       array[0] = 99;
       num = 99;
   }
   ```

6. Write a recursive method to compute the sum of digits of a positive integer.
   (Example: `sumOfDigits(1234)` → `10`)

7. Trace the call stack manually for `factorial(3)` — draw each frame as it is pushed
   and popped, showing the value of local variables at each step.

---

## 16. Summary and Revision Points

| Concept                    | Key Point                                                                    |
|----------------------------|------------------------------------------------------------------------------|
| Stack frame                | Created for every method call; holds local vars, operand stack, return addr  |
| StackOverflowError         | Call stack exhausted — usually unbounded recursion                           |
| Pass by value (primitive)  | Copy of value passed — caller's variable never changes                       |
| Pass by value (object)     | Copy of reference passed — object state CAN change, reference CANNOT         |
| Method signature           | Name + parameter types only — return type is NOT part of signature           |
| Overloading resolution     | Compile-time: exact match → widening → autoboxing → varargs                  |
| Overloading by return type | NOT valid — causes compile error                                             |
| Base case in recursion     | Mandatory — without it, StackOverflowError is guaranteed                     |
| varargs internals          | Compiled to array; must be last parameter; only one allowed per method       |
| static vs instance method  | Static belongs to class, no `this`; instance belongs to object, has `this`   |
| Tail recursion             | Java does NOT optimize tail recursion — each call still creates a stack frame|

---

## What's Coming in Phase 5

Phase 5 covers:
- **Arrays** — single and multi-dimensional, memory layout, `Arrays` utility class
- How arrays are stored in the Heap and indexed in memory
- **Array vs ArrayList** — when to use which
- Common array algorithms — searching, sorting, reversing
- **Strings** — immutability, String pool, `==` vs `.equals()`, `intern()`
- **StringBuilder vs StringBuffer** — why `String` concatenation in loops is a performance trap

**Before moving to Phase 5:**
Work through the 7 exercises in Section 15 — especially exercise 2 (the swap trap)
and exercise 7 (manual stack trace). Share your answers when ready.
