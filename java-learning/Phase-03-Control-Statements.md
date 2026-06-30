# Phase 3: Control Statements — Branching, Looping, and Flow Control

---

## Why This Phase Matters

Every real program makes decisions and repeats actions. Without control statements, your code
would execute top-to-bottom in a straight line — no conditions, no loops, no flexibility.

Control statements are where logic lives. They are also where:
- **Most beginner bugs originate** (off-by-one errors, infinite loops, wrong conditions)
- **Interviewers test your precision** (tricky `switch` fall-through, loop variable scoping)
- **Performance decisions happen** (choosing the right loop for the right job)

Understanding not just the syntax but *how the JVM executes branching and looping at the
bytecode level* will make you a sharper debugger and a stronger interview candidate.

---

## 1. Goal of This Phase

By the end of Phase 3, you will be able to:

- Use all forms of `if-else`, `switch`, `for`, `while`, and `do-while` correctly
- Explain how the JVM handles branching using bytecode jump instructions
- Understand `switch` fall-through and why it exists
- Use `break`, `continue`, and labeled statements precisely
- Identify and fix off-by-one errors and infinite loops
- Use enhanced `for` loops and understand what they compile to
- Understand the modern `switch` expression (Java 14+)

---

## 2. The Three Categories of Control Flow

```
Control Statements
      │
      ├──→ Selection (Branching)
      │       if, if-else, if-else-if, switch
      │
      ├──→ Iteration (Looping)
      │       for, while, do-while, enhanced for
      │
      └──→ Jump
              break, continue, return, (labeled)
```

---

## 3. Selection Statements — Making Decisions

### if Statement

The most fundamental decision-making construct:

```java
int temperature = 35;

if (temperature > 30) {
    System.out.println("It is hot outside.");
}
```

**What the JVM does internally:**
The compiler translates `if` into a bytecode **conditional jump instruction** (`ifeq`, `ifne`,
`iflt`, `ifge`, etc.). If the condition is false, the JVM jumps past the block. If true, it
executes the block and falls through to the next statement.

```
Bytecode (conceptual):
  evaluate (temperature > 30)
  if result is FALSE → jump to label_after_block
  [execute block body]
  label_after_block:
  [continue...]
```

### if-else Statement

```java
int score = 72;

if (score >= 90) {
    System.out.println("Grade: A");
} else {
    System.out.println("Grade: B or below");
}
```

**Key rule:** The `else` block executes **only if** the `if` condition is false. Only one branch
ever executes — they are mutually exclusive.

### if-else-if Chain

```java
int score = 72;

if (score >= 90) {
    System.out.println("Grade: A");
} else if (score >= 80) {
    System.out.println("Grade: B");
} else if (score >= 70) {
    System.out.println("Grade: C");
} else {
    System.out.println("Grade: F");
}
// Prints: Grade: C
```

**Execution model:** The JVM evaluates conditions **top to bottom** and stops at the first
true condition. Once a match is found, all remaining `else if` blocks are skipped entirely.

**Order matters — a common bug:**
```java
// BUGGY — wrong order
if (score >= 70) {
    System.out.println("Grade: C");   // This fires even for score = 95!
} else if (score >= 80) {
    System.out.println("Grade: B");   // Never reached for score >= 70
} else if (score >= 90) {
    System.out.println("Grade: A");   // Never reached
}
```

Always place **more specific (higher) conditions first** in an if-else-if chain.

### The Dangling else Problem

```java
int x = 10;

if (x > 5)
    if (x > 8)
        System.out.println("x > 8");
else
    System.out.println("x <= 5");   // Which if does this else belong to?
```

**Java rule:** An `else` always pairs with the **nearest preceding unmatched `if`**.
So the `else` above belongs to `if (x > 8)`, not `if (x > 5)`.

The output is nothing (x > 8 is true, so inner-if executes; else is skipped).

**Best practice: Always use curly braces `{}` even for single-statement blocks.**
This eliminates the dangling-else ambiguity and protects against bugs when adding lines later.

```java
// SAFE — always use braces
if (x > 5) {
    if (x > 8) {
        System.out.println("x > 8");
    }
} else {
    System.out.println("x <= 5");
}
```

---

## 4. switch Statement — Multi-Way Branching

`switch` is a clean alternative to long if-else-if chains when you are matching a single
variable against multiple constant values.

### Basic switch Syntax

```java
int day = 3;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Other day");
}
// Prints: Wednesday
```

### What the JVM Does Internally

The JVM compiles `switch` into one of two bytecode structures depending on the case values:

**`tableswitch`** — used when case values are dense (consecutive or nearly consecutive).
The JVM builds a lookup table indexed by the switch value. Jump is O(1) — constant time.

**`lookupswitch`** — used when case values are sparse (widely spread out).
The JVM performs a binary search across the sorted case values. Jump is O(log n).

This is why `switch` can be **faster than equivalent if-else-if chains** for many cases —
the JVM jumps directly to the right case rather than evaluating conditions one by one.

### Fall-Through — The Most Dangerous switch Feature

**Without `break`, execution falls through to the next case:**

```java
int day = 2;

switch (day) {
    case 1:
        System.out.println("Monday");
    case 2:
        System.out.println("Tuesday");   // execution starts here
    case 3:
        System.out.println("Wednesday"); // falls through here too!
    default:
        System.out.println("Other day"); // and here!
}
// Prints:
// Tuesday
// Wednesday
// Other day
```

**Why does fall-through exist?** It was inherited from C/C++ and enables grouping cases
that share the same action:

```java
// Intentional fall-through — grouping cases
switch (day) {
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        System.out.println("Weekday");
        break;
    case 6:
    case 7:
        System.out.println("Weekend");
        break;
}
```

**Rule:** Always add `break` unless fall-through is intentional. When intentional, add a
comment like `// fall through` so other developers know it's deliberate.

### Types Allowed in switch

| Java Version | Allowed Types in switch                            |
|--------------|----------------------------------------------------|
| Original     | `byte`, `short`, `int`, `char`                     |
| Java 5+      | + `enum`                                           |
| Java 7+      | + `String`                                         |
| Java 14+     | + `switch` expressions, pattern matching preview   |

**`long`, `float`, `double` are NOT allowed in switch.** (Too many possible values
to build a practical jump table.)

### switch with String (Java 7+)

```java
String command = "START";

switch (command) {
    case "START":
        System.out.println("Starting...");
        break;
    case "STOP":
        System.out.println("Stopping...");
        break;
    default:
        System.out.println("Unknown command");
}
```

**Internally:** Java compares Strings using `.hashCode()` first (fast), then `.equals()`
to confirm (safe). This is why `switch` on String is efficient despite Strings being objects.

**`null` is not allowed as a switch value — it throws `NullPointerException`.**

---

## 5. switch Expression (Java 14+ — Modern Java)

Java 14 introduced `switch` expressions — a cleaner, safer form of `switch` that:
- Returns a value directly
- Eliminates fall-through by default
- Uses `->` arrow syntax

```java
int day = 3;

String dayName = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    case 4 -> "Thursday";
    case 5 -> "Friday";
    case 6 -> "Saturday";
    case 7 -> "Sunday";
    default -> "Invalid day";
};

System.out.println(dayName);  // Wednesday
```

**Key differences from traditional switch:**

| Feature              | Traditional switch      | switch Expression (Java 14+) |
|----------------------|-------------------------|-------------------------------|
| Returns a value      | No                      | Yes                           |
| Fall-through         | Yes (needs break)       | No (arrow → prevents it)      |
| Syntax               | `case X: ... break;`    | `case X -> value;`            |
| Missing cases        | Silently skipped        | Compile error if not exhaustive|

```java
// Multi-line block in switch expression using yield
String result = switch (day) {
    case 6, 7 -> "Weekend";
    default -> {
        String msg = "Weekday number " + day;
        yield msg;   // 'yield' returns a value from a block in switch expression
    }
};
```

---

## 6. Iteration Statements — Loops

### for Loop

Use when you know **exactly how many times** to iterate.

```java
for (int i = 0; i < 5; i++) {
    System.out.println("i = " + i);
}
// Prints: i = 0, i = 1, i = 2, i = 3, i = 4
```

**Anatomy of the for loop:**
```
for ( initialization ; condition ; update ) { body }
       ↑                  ↑           ↑
       runs once      checked before  runs after
       at start       each iteration  each iteration
```

**Execution order:**
1. `initialization` — runs once before the loop starts
2. `condition` — evaluated before each iteration (including the first)
3. `body` — executes if condition is true
4. `update` — runs after body completes
5. Back to step 2

```
initialization
      │
      ▼
  condition ──→ false ──→ EXIT LOOP
      │
     true
      │
      ▼
    body
      │
      ▼
   update
      │
      └──────────────────────────┐
                                 ▼
                             condition ...
```

**What the JVM does:** The `for` loop compiles to the same bytecode as `while`. The JVM
has no special `for` instruction — it is purely a compiler-level convenience.

### Common for Loop Patterns

```java
// Counting down
for (int i = 10; i >= 0; i--) {
    System.out.print(i + " ");
}
// 10 9 8 7 6 5 4 3 2 1 0

// Stepping by 2
for (int i = 0; i <= 10; i += 2) {
    System.out.print(i + " ");
}
// 0 2 4 6 8 10

// Multiple variables (rare but valid)
for (int i = 0, j = 10; i < j; i++, j--) {
    System.out.println("i=" + i + " j=" + j);
}
```

### The Off-By-One Error (Most Common Loop Bug)

```java
int[] numbers = {10, 20, 30, 40, 50};  // length = 5, indices 0-4

// WRONG — ArrayIndexOutOfBoundsException
for (int i = 0; i <= numbers.length; i++) {  // i goes 0,1,2,3,4,5 → index 5 doesn't exist!
    System.out.println(numbers[i]);
}

// CORRECT
for (int i = 0; i < numbers.length; i++) {   // i goes 0,1,2,3,4 → all valid
    System.out.println(numbers[i]);
}
```

**Memory rule:** Arrays are **zero-indexed**. Last valid index is always `length - 1`.
Always use `i < length`, not `i <= length`.

### while Loop

Use when you don't know how many iterations are needed — the loop continues as long as
a condition remains true.

```java
int count = 1;

while (count <= 5) {
    System.out.println("Count: " + count);
    count++;
}
```

**Execution order:**
1. Check condition
2. If true → execute body → back to step 1
3. If false → exit loop

The condition is checked **before** the body executes. If the condition starts false,
the body **never executes** (zero iterations possible).

### Infinite Loop — Intentional and Accidental

```java
// Accidental infinite loop — common bug
int x = 0;
while (x < 10) {
    System.out.println(x);
    // forgot x++ — x never changes, loop runs forever
}

// Intentional infinite loop — used in servers, game loops, polling
while (true) {
    // process incoming requests
    if (shouldStop()) break;
}
```

### do-while Loop

The only loop that **guarantees at least one execution** of the body.

```java
int number;
Scanner scanner = new Scanner(System.in);

do {
    System.out.print("Enter a positive number: ");
    number = scanner.nextInt();
} while (number <= 0);  // keeps asking until user enters a positive number
```

**Execution order:**
1. Execute body (always, unconditionally, the first time)
2. Check condition
3. If true → back to step 1
4. If false → exit loop

**Comparison:**

| Loop         | Condition checked | Minimum executions |
|--------------|-------------------|--------------------|
| `while`      | Before body       | 0                  |
| `do-while`   | After body        | 1                  |
| `for`        | Before body       | 0                  |

**When to use `do-while`:** When you always need to perform an action at least once before
checking whether to repeat it — classic use case is input validation menus.

---

## 7. Enhanced for Loop (for-each)

Introduced in Java 5. Clean syntax for iterating over arrays and collections without
managing an index variable.

```java
int[] numbers = {10, 20, 30, 40, 50};

for (int num : numbers) {
    System.out.println(num);
}
```

**Read as:** "For each `int` named `num` in `numbers`, do..."

### What the JVM Does Internally

For arrays, the enhanced `for` compiles to a standard index-based `for` loop:
```java
// Compiler transforms this:
for (int num : numbers) { ... }

// Into this:
for (int i = 0; i < numbers.length; i++) {
    int num = numbers[i];
    ...
}
```

For collections (like `ArrayList`), it compiles to an `Iterator`:
```java
// Compiler transforms this:
for (String s : list) { ... }

// Into this:
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    ...
}
```

This is why you **cannot modify a collection's size** while iterating with enhanced `for` —
the underlying `Iterator` throws `ConcurrentModificationException` if the collection changes.

### Limitations of Enhanced for

```java
int[] numbers = {1, 2, 3, 4, 5};

// Cannot get index
for (int num : numbers) {
    // no way to know we're at index 2 without an external counter
}

// Cannot modify the array through the loop variable
for (int num : numbers) {
    num = num * 2;  // modifies LOCAL COPY only — original array unchanged!
}
```

**Use a traditional `for` loop when:**
- You need the index
- You need to modify array elements
- You need to iterate in reverse or skip elements

---

## 8. Jump Statements

### break

Immediately exits the **nearest enclosing** loop or switch statement.

```java
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;   // exits the for loop entirely
    }
    System.out.println(i);
}
// Prints: 0 1 2 3 4
```

### continue

Skips the **rest of the current iteration** and jumps to the next one.

```java
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) {
        continue;  // skip even numbers
    }
    System.out.println(i);
}
// Prints: 1 3 5 7 9
```

**continue in while loop — a dangerous bug:**
```java
int i = 0;
while (i < 10) {
    if (i == 5) {
        continue;  // INFINITE LOOP! i never increments past 5
    }
    System.out.println(i);
    i++;
}
```

When using `continue` in a `while` loop, make sure the update statement runs before `continue`,
or put the update before the `continue` statement.

```java
int i = 0;
while (i < 10) {
    i++;              // increment FIRST
    if (i == 5) {
        continue;     // now safe — i will keep incrementing
    }
    System.out.println(i);
}
```

### Labeled break and continue

Java supports labels for breaking out of **nested loops** — something not possible with
plain `break`.

```java
outer:                           // label on the outer loop
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) {
            break outer;         // exits BOTH loops, not just the inner one
        }
        System.out.println("i=" + i + " j=" + j);
    }
}
// Prints:
// i=0 j=0
// i=0 j=1
// i=0 j=2
// i=1 j=0   ← then hits break outer → exits everything
```

**Use labeled break sparingly.** It can make code hard to read. Often a better solution is
to extract the nested loop into a method and use `return`.

---

## 9. Nested Loops — How the JVM Handles Them

```java
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        System.out.print(i * j + "\t");
    }
    System.out.println();
}
```

Output (multiplication table):
```
1   2   3
2   4   6
3   6   9
```

**Performance consideration:** A nested loop with outer `n` and inner `m` iterations
executes the body `n × m` times. Nested loops inside nested loops (three levels) become
`n × m × p` — this grows fast and is a common source of performance problems.

---

## 10. Visual Execution Flow

### if-else Flow
```
         ┌─────────────┐
         │  condition  │
         └──────┬──────┘
          true  │  false
          ┌─────┘  └──────┐
          ▼               ▼
     [if block]     [else block]
          │               │
          └───────┬────────┘
                  ▼
            [next statement]
```

### for Loop Flow
```
    [init]
       │
       ▼
  [condition] ──false──→ [exit]
       │ true
       ▼
   [body]
       │
       ▼
   [update]
       │
       └────→ [condition]
```

### do-while Flow
```
       │
       ▼
    [body]   ← always executes first
       │
       ▼
  [condition] ──true──→ [body]
       │ false
       ▼
    [exit]
```

---

## 11. Common Mistakes Beginners Make

| Mistake                                    | Problem                                     | Fix                                            |
|--------------------------------------------|---------------------------------------------|------------------------------------------------|
| `if (x = 5)` instead of `if (x == 5)`     | Assignment in condition — always true       | Use `==` for comparison                        |
| Missing `break` in switch                  | Fall-through causes multiple cases to run   | Add `break` after every case (unless intended) |
| `i <= array.length` in for loop            | ArrayIndexOutOfBoundsException              | Use `i < array.length`                         |
| Forgetting update in `while` loop          | Infinite loop                               | Ensure loop variable changes each iteration    |
| Modifying array element via enhanced `for` | Changes local copy, not original array      | Use index-based `for` to modify elements       |
| `continue` before update in `while`        | Infinite loop — update never reached        | Move update before `continue`                  |
| `switch` on `long`, `float`, `double`      | Compile error — not supported               | Use if-else-if or convert to `int`             |
| `switch (nullString)`                      | NullPointerException                        | Check for null before switching on String      |

---

## 12. Best Practices

1. **Always use `{}` braces** for `if`, `for`, `while` bodies, even single-line ones. It prevents
   the dangling-else bug and protects against mistakes when adding code later.

2. **Prefer enhanced `for` over index-based `for`** when you don't need the index.
   It's cleaner and eliminates off-by-one errors.

3. **Prefer `switch` expression (Java 14+) over traditional `switch`** for new code.
   Arrow syntax eliminates fall-through and makes intent clear.

4. **Avoid deeply nested loops.** More than 2 levels is a code smell. Extract inner loops
   into named methods for readability and testability.

5. **Name loop variables meaningfully** beyond `i`, `j` for nested loops:
   ```java
   for (int row = 0; row < rows; row++) {
       for (int col = 0; col < cols; col++) { ... }
   }
   ```

6. **Use `break` and `continue` sparingly.** Overuse makes flow hard to follow.
   Often a well-structured condition in the loop header is cleaner.

---

## 13. Real-World Use Cases

- **`for` loop** → Iterating over database result rows, processing array elements, building strings
- **`while` loop** → Reading lines from a file until EOF, polling a message queue, retry logic
- **`do-while` loop** → Input validation prompts, game loops that must run at least once
- **Enhanced `for`** → Iterating Collections (List, Set, Map.entrySet()), processing streams
- **`switch`** → HTTP status code handling, command pattern, state machines, day/month names
- **`break`** → Search loops that exit when item is found, circuit breakers
- **Labeled `break`** → Matrix search algorithms, early exit from nested processing

---

## 14. Common Interview Questions

**Q1: What is the difference between `while` and `do-while`?**
> In a `while` loop, the condition is checked before the body executes — the body may
> execute zero times. In `do-while`, the body executes first and the condition is checked
> after — the body always executes at least once.

**Q2: Can we use `String` in a `switch` statement?**
> Yes, since Java 7. Internally, Java uses `hashCode()` for the initial comparison and
> `equals()` to confirm the match. Note: `null` cannot be used as a `switch` value —
> it throws `NullPointerException`.

**Q3: What is switch fall-through? Is it a bug or a feature?**
> Fall-through means that when a `case` block has no `break`, execution continues into the
> next `case` block. It is a feature (inherited from C) that allows grouping cases with
> shared behavior. However, unintentional fall-through is a common bug. Always add `break`
> unless fall-through is intentional and documented with a comment.

**Q4: What does the enhanced `for` loop compile to?**
> For arrays, it compiles to a standard index-based `for` loop. For `Iterable` objects
> (like `ArrayList`), it compiles to an `Iterator`-based `while` loop using
> `iterator()`, `hasNext()`, and `next()`.

---

## 15. Tricky Interview Questions

**Q: What is the output?**
```java
for (int i = 0; i < 5; i++) {
    if (i == 3) continue;
    if (i == 4) break;
    System.out.print(i + " ");
}
```
> `0 1 2`. When `i = 3`, `continue` skips the print. When `i = 4`, `break` exits before print.

**Q: What is the output?**
```java
int x = 0;
switch (x) {
    case 0:
        System.out.println("Zero");
    case 1:
        System.out.println("One");
    case 2:
        System.out.println("Two");
        break;
    case 3:
        System.out.println("Three");
}
```
> `Zero`, `One`, `Two`. No `break` after `case 0` or `case 1` — fall-through runs all three.
> `break` after `case 2` stops execution before `case 3`.

**Q: Is there an infinite loop here? If yes, why?**
```java
for (int i = 0; i >= 0; i++) {
    System.out.println(i);
}
```
> Yes. `i` starts at 0, increments forever. The condition `i >= 0` is always true for
> positive values — until integer overflow causes `i` to wrap around to `Integer.MIN_VALUE`
> (a large negative number), at which point `i >= 0` becomes false and the loop ends.
> But this takes ~2 billion iterations first.

**Q: What does this print?**
```java
int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 0);
```
> `0`. The body executes once (printing 0, then i becomes 1). Then the condition `1 < 0`
> is false, so the loop exits. do-while always executes the body at least once.

**Q: What is the difference between `break` and `continue` in a nested loop?**
> `break` exits the **nearest enclosing loop** entirely. `continue` skips the rest of the
> **current iteration** of the nearest enclosing loop and proceeds to the next iteration.
> Neither affects outer loops unless used with a label.

---

## 16. Small Coding Exercises

1. Write a program that prints all even numbers from 1 to 20 using a `for` loop.

2. Write a program using `while` loop that calculates the sum of digits of a given integer.
   (Example: `1234` → `1 + 2 + 3 + 4 = 10`)

3. Using a `do-while` loop, simulate a simple menu that keeps asking the user to enter
   a number between 1–3 until a valid input is provided.

4. Predict the output before running:
   ```java
   outer:
   for (int i = 0; i < 3; i++) {
       for (int j = 0; j < 3; j++) {
           if (j == 1) continue outer;
           System.out.println("i=" + i + " j=" + j);
       }
   }
   ```

5. Write a program to print the following pattern using nested loops:
   ```
   *
   * *
   * * *
   * * * *
   * * * * *
   ```

6. Rewrite this traditional `switch` as a `switch` expression (Java 14+ style):
   ```java
   int month = 4;
   int days;
   switch (month) {
       case 1: case 3: case 5: case 7:
       case 8: case 10: case 12:
           days = 31; break;
       case 4: case 6: case 9: case 11:
           days = 30; break;
       case 2:
           days = 28; break;
       default:
           days = -1;
   }
   ```

7. Find and fix the bug:
   ```java
   int[] arr = {5, 3, 8, 1, 9, 2};
   int max = 0;
   for (int i = 1; i <= arr.length; i++) {
       if (arr[i] > max) {
           max = arr[i];
       }
   }
   System.out.println("Max: " + max);
   ```

---

## 17. Summary and Revision Points

| Concept                   | Key Point                                                                  |
|---------------------------|----------------------------------------------------------------------------|
| if-else-if order          | More specific conditions must come first; evaluated top to bottom          |
| Dangling else             | `else` pairs with nearest unmatched `if` — always use braces to be safe   |
| switch fall-through       | Without `break`, execution continues to next case — intended or a bug      |
| switch types              | byte, short, int, char, enum, String — NOT long, float, double             |
| switch expression (14+)   | Arrow syntax, returns a value, no fall-through, `yield` for blocks         |
| JVM switch bytecode       | `tableswitch` (dense values, O(1)) or `lookupswitch` (sparse, O(log n))   |
| for vs while              | `for` when count known; `while` when condition-driven                      |
| do-while guarantee        | Body executes at least once — use for input validation, game loops         |
| Enhanced for internals    | Compiles to index loop (arrays) or Iterator loop (Collections)             |
| Off-by-one               | Use `i < length`, never `i <= length` for array iteration                  |
| continue in while         | Must ensure update runs before `continue` — easy infinite loop trap        |
| Labeled break             | Exits specific outer loop — use sparingly; prefer method extraction        |

---

## What's Coming in Phase 4

Phase 4 covers:
- **Methods** — declaration, parameters, return types, method overloading
- How the JVM manages the **call stack** — stack frames, method invocation, return addresses
- **Pass by value** — the most misunderstood concept in Java (objects are NOT passed by reference)
- **Recursion** — how it works, stack overflow, tail recursion
- **Variable arguments (varargs)** and when to use them
- **Method signatures** and how the compiler resolves overloaded methods

**Before moving to Phase 4:**
Work through the 7 exercises in Section 16 — especially exercise 4 (labeled `continue outer`)
and exercise 7 (find the bug). They test the trickiest parts of this phase.
Share your answers when ready.
