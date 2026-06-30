# Phase 5: Arrays & Strings — Memory, Immutability, and Performance

---

## Why This Phase Matters

Arrays and Strings are the two most commonly used data structures in any Java program.
Yet most developers use them without understanding:

- How arrays are laid out in memory and why index access is O(1)
- Why `String` is immutable and what that means internally
- What the **String Pool** is and how it saves memory
- Why `String` concatenation inside a loop is a serious performance bug
- The difference between `StringBuilder` and `StringBuffer` and when to use each
- How `==` vs `.equals()` behaves differently for Strings — and why it catches people off guard

These topics appear in almost every Java interview and are directly responsible for
subtle production bugs and performance issues in real codebases.

---

## 1. Goal of This Phase

By the end of Phase 5, you will be able to:

- Declare, initialize, and use single and multi-dimensional arrays
- Explain how arrays are stored in the JVM Heap
- Use the `Arrays` utility class for sorting, searching, copying, and filling
- Explain why `String` is immutable and the benefits of immutability
- Describe the String Pool and how `new String()` bypasses it
- Correctly use `==` vs `.equals()` for String comparison
- Use `StringBuilder` and `StringBuffer` appropriately
- Avoid the String concatenation performance trap in loops

---

## 2. Arrays — The Foundation

An array is a fixed-size, ordered collection of elements of the **same type**.

### Why Arrays Exist

Before collections like `ArrayList`, arrays were the only way to group multiple values.
Even today, arrays underpin many collection implementations internally.

### Declaration and Initialization

```java
// Declaration only — no memory allocated yet
int[] numbers;

// Declaration + allocation — memory allocated, elements set to default values
int[] numbers = new int[5];      // [0, 0, 0, 0, 0]

// Declaration + initialization with values
int[] primes = {2, 3, 5, 7, 11};

// Alternative (less common) syntax — bracket after name, not type
int numbers[] = new int[5];      // valid but discouraged — use int[] numbers style
```

### How Arrays Are Stored in Memory

Arrays are **objects** in Java. They live on the **Heap**.

```java
int[] arr = {10, 20, 30, 40, 50};
```

```
Stack                     Heap
┌──────────────┐          ┌────────────────────────────────────────┐
│ arr = 0xAB12 │ ───────→ │ int[]                                  │
└──────────────┘          │ length = 5                             │
                          │ [0]=10  [1]=20  [2]=30  [3]=40  [4]=50 │
                          │ address: 0xAB12                        │
                          └────────────────────────────────────────┘
```

**Why is array index access O(1) — constant time?**

Elements are stored in **contiguous memory** (one after another). Given the base address
of the array and the index, the JVM calculates the exact memory address using:

```
element address = base address + (index × element size in bytes)
arr[3] = 0xAB12 + (3 × 4 bytes) = 0xAB1E   ← direct jump, no searching
```

This is why arrays are the fastest data structure for random access.

### Array Length and Bounds

```java
int[] arr = {10, 20, 30};

System.out.println(arr.length);  // 3 — note: no parentheses, length is a field not a method

arr[0]  // first element — index 0
arr[2]  // last element  — index length-1
arr[3]  // ArrayIndexOutOfBoundsException — index 3 does not exist
```

**`length` is a final field** of the array object, not a method like `String.length()`.

### Default Values in Arrays

When you create an array with `new`, all elements are initialized to default values:

| Element Type   | Default Value |
|----------------|---------------|
| `int`, `short` | `0`           |
| `long`         | `0L`          |
| `double`       | `0.0`         |
| `boolean`      | `false`       |
| `char`         | `'\u0000'`    |
| Object types   | `null`        |

---

## 3. Common Array Operations

### Traversal

```java
int[] scores = {85, 92, 78, 96, 88};

// Index-based for — use when you need the index
for (int i = 0; i < scores.length; i++) {
    System.out.println("Score " + i + ": " + scores[i]);
}

// Enhanced for — use when you only need the value
for (int score : scores) {
    System.out.println(score);
}
```

### Finding Max and Min

```java
int[] numbers = {3, 7, 1, 9, 4};
int max = numbers[0];   // start with first element, not 0 (could be all negatives!)

for (int i = 1; i < numbers.length; i++) {
    if (numbers[i] > max) {
        max = numbers[i];
    }
}
System.out.println("Max: " + max);  // 9
```

### Copying an Array

```java
int[] original = {1, 2, 3, 4, 5};

// Wrong way — this copies the REFERENCE, not the data
int[] wrong = original;
wrong[0] = 99;   // also changes original[0]! Both point to the same array.

// Correct way 1 — manual loop
int[] copy = new int[original.length];
for (int i = 0; i < original.length; i++) {
    copy[i] = original[i];
}

// Correct way 2 — System.arraycopy (fastest, native implementation)
int[] copy2 = new int[original.length];
System.arraycopy(original, 0, copy2, 0, original.length);

// Correct way 3 — Arrays.copyOf (most readable)
int[] copy3 = Arrays.copyOf(original, original.length);
```

---

## 4. The Arrays Utility Class

`java.util.Arrays` provides static utility methods for common array operations.

```java
import java.util.Arrays;

int[] arr = {5, 2, 8, 1, 9, 3};

// Sort (modifies original array in-place)
Arrays.sort(arr);
System.out.println(Arrays.toString(arr));  // [1, 2, 3, 5, 8, 9]

// Binary search (array MUST be sorted first)
int index = Arrays.binarySearch(arr, 8);
System.out.println(index);  // 4

// Fill all elements with a value
Arrays.fill(arr, 0);
System.out.println(Arrays.toString(arr));  // [0, 0, 0, 0, 0, 0]

// Compare two arrays for equality (element by element)
int[] a = {1, 2, 3};
int[] b = {1, 2, 3};
System.out.println(a == b);              // false — different references
System.out.println(Arrays.equals(a, b)); // true  — same content

// Copy with new length
int[] original = {1, 2, 3, 4, 5};
int[] shorter = Arrays.copyOf(original, 3);     // [1, 2, 3]
int[] longer  = Arrays.copyOf(original, 7);     // [1, 2, 3, 4, 5, 0, 0]
int[] range   = Arrays.copyOfRange(original, 1, 4); // [2, 3, 4]
```

### Printing Arrays — A Common Mistake

```java
int[] arr = {1, 2, 3};
System.out.println(arr);              // [I@7852e922  — prints hash code, NOT values!
System.out.println(Arrays.toString(arr)); // [1, 2, 3]  — correct
```

**`arr.toString()` and `System.out.println(arr)` do NOT print array contents.**
Always use `Arrays.toString()` for 1D arrays.

---

## 5. Multi-Dimensional Arrays

### 2D Arrays (Array of Arrays)

```java
// Declaration and initialization
int[][] matrix = new int[3][4];   // 3 rows, 4 columns

// Direct initialization
int[][] grid = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

System.out.println(grid[1][2]);  // 6  (row 1, column 2)
```

### How 2D Arrays Are Stored in Memory

Java 2D arrays are NOT contiguous blocks of memory like in C. They are
**arrays of array references** — each row is a separate array object on the Heap.

```
Stack               Heap
┌──────────┐        ┌────────────────┐
│ grid     │ ─────→ │ Object[]       │
│ = 0xAA   │        │ [0] = 0xBB ───→│ int[] {1, 2, 3}
└──────────┘        │ [1] = 0xCC ───→│ int[] {4, 5, 6}
                    │ [2] = 0xDD ───→│ int[] {7, 8, 9}
                    └────────────────┘
```

This is why Java supports **jagged arrays** — rows can have different lengths:

```java
int[][] jagged = new int[3][];
jagged[0] = new int[1];   // row 0 has 1 element
jagged[1] = new int[3];   // row 1 has 3 elements
jagged[2] = new int[2];   // row 2 has 2 elements
```

### Traversing a 2D Array

```java
int[][] matrix = {{1,2,3},{4,5,6},{7,8,9}};

for (int row = 0; row < matrix.length; row++) {
    for (int col = 0; col < matrix[row].length; col++) {
        System.out.print(matrix[row][col] + " ");
    }
    System.out.println();
}

// Enhanced for equivalent
for (int[] row : matrix) {
    for (int val : row) {
        System.out.print(val + " ");
    }
    System.out.println();
}
```

---

## 6. String — The Most Used Class in Java

`String` represents a sequence of characters. It is implemented as a class in Java —
not a primitive — but it has special language-level support.

### String is Immutable — The Most Important String Fact

**Once a `String` object is created, its value cannot be changed.**

```java
String s = "Hello";
s = s + " World";
```

What actually happens:

```
1. "Hello" object created on Heap
2. " World" object created on Heap
3. "Hello World" — a NEW object created by concatenation
4. s now points to the NEW object
5. The original "Hello" object is now unreferenced (eligible for GC)
```

```
Before:
s ───→ "Hello"

After s = s + " World":
s ───→ "Hello World"   (new object)
       "Hello"          (abandoned — waiting for GC)
```

**The original `"Hello"` was never changed. A brand new `String` object was created.**

### Why Was String Made Immutable?

This was a deliberate design decision with multiple benefits:

1. **Thread safety:** Immutable objects can be shared between threads without synchronization.
   No thread can corrupt a String another thread is reading.

2. **String Pool (caching):** Because Strings can't change, the JVM can safely share them
   in a pool. Multiple variables can reference the same object safely.

3. **Security:** Strings are used for class names, file paths, network connections, passwords.
   If they were mutable, malicious code could change these values after security checks.

4. **Hash code caching:** `String` caches its `hashCode()` result after first computation
   (since the value never changes). This makes Strings fast as `HashMap` keys.

---

## 7. The String Pool (String Intern Pool)

The JVM maintains a special area of memory called the **String Pool** (inside the Heap
in Java 8+, was in PermGen before Java 7).

When you create a String **literal**, the JVM checks the pool first:
- If an identical String already exists → returns the existing reference
- If not → creates a new String in the pool

```java
String a = "hello";   // "hello" created in String Pool
String b = "hello";   // same "hello" found in pool — b points to SAME object as a

System.out.println(a == b);       // true  — same reference from pool
System.out.println(a.equals(b));  // true  — same content
```

### new String() Bypasses the Pool

```java
String c = new String("hello");   // forces creation of a NEW object on Heap, OUTSIDE pool
String d = new String("hello");   // another NEW object on Heap

System.out.println(a == c);       // false — a is in pool, c is on Heap
System.out.println(c == d);       // false — two different Heap objects
System.out.println(c.equals(d));  // true  — same content
```

### The String Pool Visual

```
Heap Memory
┌────────────────────────────────────────────────────┐
│                                                     │
│   String Pool                                       │
│   ┌──────────────────────────────┐                  │
│   │  "hello"  ←── a points here  │                  │
│   │           ←── b points here  │  (same object!)  │
│   └──────────────────────────────┘                  │
│                                                     │
│   Regular Heap                                      │
│   ┌────────────┐  ┌────────────┐                    │
│   │  "hello"   │  │  "hello"   │                    │
│   │  ← c       │  │  ← d       │  (two objects)     │
│   └────────────┘  └────────────┘                    │
└────────────────────────────────────────────────────┘
```

### intern() Method

You can manually add a String to the pool using `intern()`:

```java
String c = new String("hello");
String e = c.intern();   // returns the pool version (same as a and b)

System.out.println(a == e);  // true — e now points to pool object
```

### The Golden Rule for String Comparison

> **Always use `.equals()` to compare String content. Never use `==`.**

`==` compares references (memory addresses). It may accidentally return `true` for pool
strings, but it will return `false` for `new String()` objects with the same content.
`.equals()` always compares the actual character sequence.

---

## 8. Important String Methods

```java
String s = "  Hello, World!  ";

// Length
s.length()                    // 17 (includes spaces)

// Case conversion
s.toUpperCase()               // "  HELLO, WORLD!  "
s.toLowerCase()               // "  hello, world!  "

// Trim whitespace
s.trim()                      // "Hello, World!"  (removes leading/trailing spaces)
s.strip()                     // "Hello, World!"  (Java 11+ — unicode-aware trim)

// Substring
s.trim().substring(7)         // "World!"
s.trim().substring(0, 5)      // "Hello"

// Character access
s.trim().charAt(0)            // 'H'

// Search
s.indexOf("World")            // 8
s.contains("World")           // true
s.startsWith("  Hello")       // true
s.endsWith("  ")              // true

// Replace
s.replace("World", "Java")    // "  Hello, Java!  "
s.replaceAll("\\s+", "-")     // replaces all whitespace sequences with "-"

// Split
"a,b,c,d".split(",")          // String[] {"a", "b", "c", "d"}

// Check empty
"".isEmpty()                  // true
"  ".isEmpty()                // false (has spaces)
"  ".isBlank()                // true (Java 11+ — only whitespace counts as blank)

// String to number and back
String.valueOf(42)            // "42"
Integer.parseInt("42")        // 42
Double.parseDouble("3.14")    // 3.14

// Char array conversion
"hello".toCharArray()         // char[] {'h','e','l','l','o'}
new String(new char[]{'h','i'}) // "hi"
```

### String Comparison Methods

```java
String a = "Hello";
String b = "hello";

a.equals(b)             // false — case-sensitive
a.equalsIgnoreCase(b)   // true  — ignores case
a.compareTo(b)          // negative — 'H' (72) < 'h' (104) in Unicode
a.compareToIgnoreCase(b)// 0 — equal ignoring case
```

---

## 9. String Concatenation Internals and the Performance Trap

### The `+` Operator with Strings

```java
String name = "Shrikant";
String greeting = "Hello, " + name + "!";
```

The Java compiler optimizes this to use `StringBuilder` internally for simple cases.
**But it cannot optimize concatenation inside a loop:**

```java
// SEVERE PERFORMANCE BUG — O(n²) time and memory
String result = "";
for (int i = 0; i < 10000; i++) {
    result = result + i;   // creates a NEW String object every iteration!
}
```

What happens in each iteration:
1. Current `result` string (e.g., 5000 characters) is copied
2. `i` is appended
3. A new String object of 5001 characters is created
4. Old 5000-character String is abandoned for GC

After 10,000 iterations: ~50 million characters were copied and discarded.

### The Fix — StringBuilder

```java
// CORRECT — O(n) time, minimal memory
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);   // modifies existing buffer — no new objects
}
String result = sb.toString();  // only ONE String created at the end
```

---

## 10. StringBuilder vs StringBuffer

Both are mutable character sequences used when you need to build or modify strings.

| Feature        | `StringBuilder`             | `StringBuffer`                  |
|----------------|-----------------------------|---------------------------------|
| Mutability     | Mutable                     | Mutable                         |
| Thread Safety  | **Not** thread-safe         | Thread-safe (synchronized)      |
| Performance    | **Faster** (no sync overhead)| Slower (synchronization cost)   |
| Introduced     | Java 5                      | Java 1.0                        |
| Use when       | Single-threaded code        | Multiple threads share the buffer|

**Use `StringBuilder` by default** in almost all cases. `StringBuffer` is only needed
when multiple threads access the same buffer concurrently — which is rare in modern code
(other concurrent constructs are usually more appropriate).

### StringBuilder API

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" World");          // Hello World
sb.insert(5, ",");            // Hello, World
sb.replace(7, 12, "Java");    // Hello, Java
sb.delete(5, 7);              // HelloJava
sb.reverse();                 // avaJolleH
sb.charAt(0);                 // 'a'
sb.length();                  // 9
sb.toString();                // converts back to immutable String

// Method chaining — each method returns the same StringBuilder
sb.append("!").append("!").append("!");
```

### How StringBuilder Works Internally

`StringBuilder` maintains a **char array buffer** with some extra capacity.

```
Initial: capacity = 16 (default) + length of initial string
         buffer = ['H','e','l','l','o', _, _, _, _, _, _, _, _, _, _, _, _, _, _, _]

After append(" World"):
         buffer = ['H','e','l','l','o',' ','W','o','r','l','d', _, _, _, _, _, _, _, _, _]
```

When the buffer is full, `StringBuilder` **doubles its capacity** and copies the existing
content — similar to how `ArrayList` grows. This is why it's O(1) amortized for append.

---

## 11. String, StringBuilder, StringBuffer — Decision Guide

```
Need to store text?
        │
        ▼
Is the text fixed / won't change?
   YES → use String
   NO  → Are multiple threads sharing this sequence?
             YES → use StringBuffer
             NO  → use StringBuilder   ← default choice
```

---

## 12. Common Mistakes Beginners Make

| Mistake                                  | Problem                                           | Fix                                          |
|------------------------------------------|---------------------------------------------------|----------------------------------------------|
| `arr == anotherArr` for content check    | Compares references, not elements                 | Use `Arrays.equals(arr, anotherArr)`         |
| `System.out.println(arr)`                | Prints hash code, not values                      | Use `Arrays.toString(arr)`                   |
| `int max = 0` before finding array max   | Fails if all elements are negative                | Initialize with `max = arr[0]`               |
| `a == b` to compare Strings              | Unreliable — compares references                  | Use `a.equals(b)`                            |
| String concatenation in a loop           | O(n²) performance — creates objects every iteration | Use `StringBuilder`                        |
| `new String("literal")`                  | Bypasses String Pool — wastes memory              | Use `String s = "literal"` directly         |
| Modifying String thinking it changed     | String is immutable — original unchanged          | Assign the return value: `s = s.trim()`      |
| Using `StringBuffer` instead of `StringBuilder` | Unnecessary synchronization overhead       | Use `StringBuilder` for single-threaded code |
| Forgetting `int[][] matrix[row].length`  | Using `matrix.length` for columns in jagged array | Use `matrix[row].length` for each row        |

---

## 13. Best Practices

1. **Always compare Strings with `.equals()`**, never `==`.
   For null-safe comparison, use `Objects.equals(a, b)` (Java 7+).

2. **Use `StringBuilder` for string building in loops** or when assembling many pieces.

3. **Prefer `Arrays.toString()` for debugging arrays** — never print the array reference directly.

4. **Initialize the max/min variable with the first element**, not 0 or `Integer.MAX_VALUE`,
   to correctly handle all-negative or all-positive arrays.

5. **Avoid `new String("literal")`** — it creates an unnecessary extra object outside the pool.

6. **Use `String.format()` or `String.formatted()` (Java 15+)** for complex string assembly
   with mixed types — more readable than multiple `+` concatenations:
   ```java
   String msg = String.format("User %s logged in at %s", username, timestamp);
   ```

7. **Use `isBlank()` instead of `isEmpty()` (Java 11+)** when whitespace-only Strings
   should also be considered empty.

---

## 14. Real-World Use Cases

- **String immutability** → Safe HashMap keys, thread-safe configuration values, URL building
- **String Pool** → Reduces memory for repeated string literals in large applications
- **StringBuilder** → Building SQL queries, HTML templates, log messages, CSV generation
- **`String.split()`** → Parsing CSV files, URL query parameters, config file values
- **`charAt()` + char array** → Password validation, character frequency counting
- **`Arrays.sort()` + `Arrays.binarySearch()`** → Lookup tables, sorted config lists
- **Multi-dimensional arrays** → Matrix operations, game boards (chess, Sudoku), image pixel grids
- **Jagged arrays** → Pascal's triangle, variable-length record groups

---

## 15. Common Interview Questions

**Q1: Why is String immutable in Java?**
> For thread safety (immutable objects need no synchronization), to enable the String Pool
> (safe sharing of instances), for security (file paths, class names, passwords can't be
> modified after validation), and for hash code caching (makes String an efficient HashMap key).

**Q2: What is the String Pool?**
> A special memory area in the Heap where the JVM stores String literals. When a String
> literal is created, the JVM checks if an identical String exists in the pool. If yes, it
> returns the existing reference. If no, it creates a new one. This avoids duplicate String
> objects for the same value, saving memory.

**Q3: What is the difference between `String`, `StringBuilder`, and `StringBuffer`?**
> `String` is immutable — any modification creates a new object. `StringBuilder` is mutable
> and not thread-safe but fast — use for single-threaded string manipulation. `StringBuffer`
> is mutable and thread-safe (methods are synchronized) but slower — use when multiple
> threads share the same buffer.

**Q4: Why should you not use `==` to compare Strings?**
> `==` compares memory references (addresses), not content. Two String variables with the
> same characters may point to different objects (especially with `new String()`), so `==`
> would return `false`. `.equals()` compares the actual character sequences and is always correct.

**Q5: What is the time complexity of array access vs search?**
> Access by index is O(1) — constant time, because elements are contiguous in memory and
> the address is calculated directly. Linear search is O(n) — must check each element.
> Binary search on a sorted array is O(log n).

---

## 16. Tricky Interview Questions

**Q: What is the output?**
```java
String a = "hello";
String b = "hello";
String c = new String("hello");
String d = c.intern();

System.out.println(a == b);   // ?
System.out.println(a == c);   // ?
System.out.println(a == d);   // ?
```
> - `a == b` → `true` — both are literals, same pool object
> - `a == c` → `false` — `c` is a new Heap object, outside the pool
> - `a == d` → `true` — `intern()` returns the pool object that `a` points to

**Q: How many String objects are created?**
```java
String s = new String("Java");
```
> Two. One in the String Pool for the literal `"Java"` (if not already there),
> and one on the regular Heap by `new String()`. The `new` keyword always creates a
> fresh Heap object regardless of the pool.

**Q: What is the output and why?**
```java
String s = "Hello";
s.concat(" World");
System.out.println(s);
```
> `Hello`. `String` is immutable. `concat()` returns a **new** String — it does not
> modify `s`. The return value was discarded. To see the change: `s = s.concat(" World");`

**Q: What is the difference between `str.length()` and `arr.length`?**
> `String.length()` is a **method** (note the parentheses) that returns the number of
> characters. `array.length` is a **field** (no parentheses) — a final instance variable
> of the array object. This inconsistency is a historical quirk of Java's design.

**Q: Can you store a `String` of 1 million characters? What are the limits?**
> Yes. `String` internally uses a `char[]` (or `byte[]` in Java 9+ for compact strings).
> The theoretical limit is `Integer.MAX_VALUE` characters (~2 billion). In practice, you
> are limited by available heap memory.

---

## 17. Small Coding Exercises

1. Write a method that reverses an integer array **in-place** without using any library
   method or extra array.

2. Write a method that checks whether a given String is a **palindrome**
   (reads the same forwards and backwards), ignoring case and spaces.
   Example: `"A man a plan a canal Panama"` → `true`

3. Without running the code, predict the output and explain each line:
   ```java
   String s1 = "Java";
   String s2 = "Java";
   String s3 = new String("Java");
   String s4 = s3.intern();

   System.out.println(s1 == s2);
   System.out.println(s1 == s3);
   System.out.println(s1 == s4);
   System.out.println(s3 == s4);
   ```

4. Write a program to count the frequency of each character in a given String.
   Example: `"banana"` → `b=1, a=3, n=2`

5. Rewrite the following code to fix the performance problem:
   ```java
   String result = "";
   String[] words = {"Hello", " ", "World", "!", " ", "How", " ", "are", " ", "you?"};
   for (String word : words) {
       result = result + word;
   }
   System.out.println(result);
   ```

6. Write a method that finds the second largest element in an integer array.
   Handle edge cases: array with fewer than 2 elements, all elements equal.

7. Write a method using `StringBuilder` to reverse the **words** in a sentence
   (not the individual characters).
   Example: `"Hello World Java"` → `"Java World Hello"`

---

## 18. Summary and Revision Points

| Concept                      | Key Point                                                                      |
|------------------------------|--------------------------------------------------------------------------------|
| Array memory layout          | Contiguous Heap allocation; index access is O(1) via base + offset calculation |
| Array is an object           | Lives on the Heap; variable on Stack holds reference                           |
| 2D array is array of arrays  | Each row is a separate Heap object; jagged arrays are possible                 |
| `arr.length`                 | Field, not a method — no parentheses                                           |
| `Arrays.toString()`          | Required to print array contents — direct print shows hash code                |
| String immutability          | Value never changes; modifications create new objects                          |
| String Pool                  | JVM caches string literals; `new String()` bypasses pool                       |
| `==` vs `.equals()`          | `==` compares references; `.equals()` compares content — always use `.equals()`|
| `intern()`                   | Returns the pool version of a String                                           |
| Concatenation in loop        | Creates O(n) objects — O(n²) total work; use StringBuilder instead            |
| StringBuilder vs StringBuffer| StringBuilder is faster (not synchronized); StringBuffer is thread-safe       |
| StringBuilder internals      | Char array buffer that doubles capacity when full — O(1) amortized append      |
| `String.length()`            | Method (with parentheses); `array.length` is a field (no parentheses)         |

---

## What's Coming in Phase 6

Phase 6 is where Java truly begins — **Object-Oriented Programming**:
- **Classes and Objects** — what they are, how objects are created in memory
- **Constructors** — default, parameterized, copy constructors, constructor chaining
- **`this` keyword** — what it refers to and all its uses
- **Encapsulation** — access modifiers, getters/setters, and why it matters
- **The full object lifecycle** — creation, usage, and garbage collection

This is the most important phase in the entire roadmap. Everything after it builds on
a solid understanding of classes and objects.

**Before moving to Phase 6:**
Work through the 7 exercises in Section 17 — especially exercise 2 (palindrome check)
and exercise 6 (second largest element). Share your answers when ready.
