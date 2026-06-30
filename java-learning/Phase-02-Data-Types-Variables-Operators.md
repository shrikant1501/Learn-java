# Phase 2: Data Types, Variables, Type Casting & Operators

---

## Why This Phase Matters

Every program you will ever write manipulates data. Before you can write logic, build objects,
or solve problems, you must understand:

- What **kinds of data** Java can work with
- How that data is **stored in memory** (Stack vs Heap)
- How Java handles **type safety** at compile time
- What happens **inside the JVM** when you assign, cast, or operate on values

This phase is deceptively simple on the surface — but it contains some of the most commonly
asked interview questions and the most common sources of subtle bugs in production code.

Skipping the internals here will cost you later when debugging silent data loss, overflow bugs,
or `NullPointerException`s you can't explain.

---

## 1. Goal of This Phase

By the end of Phase 2, you will be able to:

- Name all 8 primitive types and their exact memory sizes
- Explain the difference between primitive and reference types at the memory level
- Declare variables with correct scope (local, instance, static)
- Understand widening and narrowing type casting and when data loss occurs
- Use all Java operators correctly, including tricky ones interviewers love
- Explain integer overflow, floating-point precision issues, and how to avoid them

---

## 2. The Two Categories of Data Types in Java

Java has a strict two-category type system:

```
Java Data Types
      │
      ├──→ Primitive Types   (8 types)
      │     - Store actual values directly
      │     - Live on the Stack
      │     - Fixed memory size
      │
      └──→ Reference Types   (infinite — any class)
            - Store a memory address (reference) to an object
            - Object itself lives on the Heap
            - Default value is null
```

This distinction is fundamental. It affects:
- How variables are copied
- How methods receive arguments (pass by value vs pass by reference — a famous interview trap)
- How memory is managed
- How equality (`==`) works

---

## 3. Primitive Data Types — The 8 Building Blocks

Java has exactly **8 primitive types**. You must know their size, range, and default values.

| Type      | Size    | Range / Values                              | Default | Example Literal  |
|-----------|---------|---------------------------------------------|---------|------------------|
| `byte`    | 8 bits  | -128 to 127                                 | 0       | `byte b = 100;`  |
| `short`   | 16 bits | -32,768 to 32,767                           | 0       | `short s = 200;` |
| `int`     | 32 bits | -2,147,483,648 to 2,147,483,647             | 0       | `int i = 42;`    |
| `long`    | 64 bits | -9.2 × 10¹⁸ to 9.2 × 10¹⁸                  | 0L      | `long l = 99L;`  |
| `float`   | 32 bits | ~6–7 decimal digits of precision            | 0.0f    | `float f = 3.14f;` |
| `double`  | 64 bits | ~15–16 decimal digits of precision          | 0.0d    | `double d = 3.14;` |
| `char`    | 16 bits | 0 to 65,535 (Unicode characters)            | '\u0000'| `char c = 'A';`  |
| `boolean` | ~1 bit* | `true` or `false` only                      | false   | `boolean flag = true;` |

> *`boolean` is technically JVM-implementation-dependent in size — the JVM spec does not
>  mandate an exact byte size. In practice, it's stored as an `int` (4 bytes) in most JVMs
>  for alignment efficiency, but as 1 byte in arrays (`boolean[]`).

### Why These Specific Sizes?

The sizes follow **powers of 2** because computers store data in binary. An 8-bit byte can
represent 2⁸ = 256 distinct values. A 32-bit int can represent 2³² ≈ 4.3 billion values.
Java chose signed representation (using two's complement), so half the range is negative.

### The `long` Literal Gotcha

```java
long bigNumber = 9876543210;   // COMPILE ERROR — Java reads this as an int literal first
long bigNumber = 9876543210L;  // CORRECT — L suffix tells the compiler it's a long literal
```

### The `float` Literal Gotcha

```java
float price = 3.14;    // COMPILE ERROR — 3.14 is a double literal by default
float price = 3.14f;   // CORRECT — f suffix declares it as float
```

---

## 4. How Primitives Are Stored in Memory

When you write:
```java
int age = 25;
double salary = 55000.50;
```

The JVM stores these values **directly on the Stack**:

```
Stack Memory
┌────────────────────────┐
│  age     │  25         │  ← actual value stored here
│  salary  │  55000.50   │  ← actual value stored here
└────────────────────────┘
```

No object is created. No heap allocation. The variable **is** the value.

---

## 5. Reference Types — Everything Else

Any type that is not a primitive is a **reference type**: classes, arrays, interfaces, enums, strings.

```java
String name = "Shrikant";
int[] numbers = {1, 2, 3};
```

What actually happens in memory:

```
Stack Memory                      Heap Memory
┌──────────────────────┐          ┌──────────────────────────────┐
│  name   │ 0x5A3F2B   │ ──────→  │  String object: "Shrikant"   │
│ numbers │ 0x7C1D9E   │ ──────→  │  int[] object: [1, 2, 3]     │
└──────────────────────┘          └──────────────────────────────┘
```

The Stack holds a **reference** (memory address). The actual object lives on the **Heap**.

### The Critical Implication: `==` vs `.equals()`

```java
String a = new String("hello");
String b = new String("hello");

System.out.println(a == b);        // false — compares references (different addresses)
System.out.println(a.equals(b));   // true  — compares actual content
```

`==` on reference types compares **memory addresses**, not content.
This is one of the most common beginner bugs and a guaranteed interview question.

---

## 6. Variables — Declaration, Initialization, and Scope

Java has three kinds of variables, each with different lifetime, storage, and default value rules.

### Local Variables

Declared inside a method or block. Live on the Stack. Destroyed when the method returns.

```java
public void calculate() {
    int result = 0;   // local variable — must be initialized before use
    System.out.println(result);
}
```

**Key rule:** Local variables have **no default value**. The compiler will refuse to compile
code that reads a local variable before it has been assigned. This is a compile-time safety check.

```java
public void test() {
    int x;
    System.out.println(x);  // COMPILE ERROR: variable x might not have been initialized
}
```

### Instance Variables (Fields)

Declared inside a class, outside any method. One copy per object. Live on the Heap (inside the object).

```java
public class Person {
    String name;   // instance variable — default value is null
    int age;       // instance variable — default value is 0
}
```

Instance variables **do** receive default values automatically (0, false, null).

### Static Variables (Class Variables)

Declared with the `static` keyword. One copy shared by ALL instances of the class.
Lives in the Method Area (Metaspace).

```java
public class Counter {
    static int count = 0;   // shared across all Counter objects
    
    public Counter() {
        count++;
    }
}
```

### Default Values Summary

| Type              | Default Value |
|-------------------|---------------|
| `byte, short, int`| `0`           |
| `long`            | `0L`          |
| `float`           | `0.0f`        |
| `double`          | `0.0d`        |
| `char`            | `'\u0000'`    |
| `boolean`         | `false`       |
| Reference types   | `null`        |

> Default values apply to **instance and static variables only**, never to local variables.

---

## 7. Type Casting — Converting Between Types

When you need to store a value of one type into a variable of another type, Java requires
a **type cast**. There are two directions:

### Widening Conversion (Implicit / Automatic)

Going from a **smaller** type to a **larger** type. No data loss is possible, so Java does
this automatically without any syntax.

```
byte → short → int → long → float → double
                        char ──┘
```

```java
int i = 100;
long l = i;       // automatic — int (32-bit) fits safely into long (64-bit)
double d = i;     // automatic — int fits safely into double
```

**What the JVM does internally:** It simply zero-extends or sign-extends the binary
representation to fill the larger memory slot. No information is lost.

### Narrowing Conversion (Explicit / Manual)

Going from a **larger** type to a **smaller** type. Data loss **can** occur, so Java forces
you to write an explicit cast to acknowledge the risk.

```java
double d = 9.99;
int i = (int) d;   // explicit cast required
System.out.println(i);  // prints 9 — the decimal part is TRUNCATED, not rounded
```

```java
int bigNumber = 300;
byte b = (byte) bigNumber;  // byte max is 127
System.out.println(b);      // prints 44 — data loss via overflow!
```

**What the JVM does internally for narrowing:** It simply discards the higher-order bits.
For `300` to `byte`: 300 in binary is `100101100`. The JVM keeps only the last 8 bits:
`00101100` = 44. The leading `1` is silently thrown away.

### The Narrowing Visualization

```
300 in binary (32-bit int):
00000000 00000000 00000001 00101100
                           ^^^^^^^^
                           Only these 8 bits survive in a byte
                           = 00101100 = 44
```

This is not a bug — it is defined behavior. But silently losing data is a common production bug.

### Char and Int Casting (Interesting Corner Case)

`char` is a 16-bit unsigned integer representing a Unicode code point:

```java
char c = 'A';
int i = c;             // widening — prints 65 (ASCII/Unicode value of 'A')
System.out.println(i); // 65

int code = 66;
char letter = (char) code;       // narrowing
System.out.println(letter);      // prints 'B'
```

---

## 8. Integer Overflow — A Silent Production Bug

When a value exceeds the maximum for its type, it **wraps around** silently. No exception is thrown.

```java
int max = Integer.MAX_VALUE;   // 2,147,483,647
System.out.println(max);       // 2147483647
System.out.println(max + 1);   // -2147483648  ← wraps around to MIN_VALUE!
```

**Why?** Because integers use two's complement binary arithmetic. Adding 1 to the maximum
positive value flips the sign bit, producing the most negative value.

```
MAX_VALUE:  01111111 11111111 11111111 11111111
+ 1:        10000000 00000000 00000000 00000000  ← MIN_VALUE in two's complement
```

**Production fix:** Use `long` for large numbers, or use `Math.addExact()` which throws
`ArithmeticException` on overflow instead of silently wrapping.

```java
int result = Math.addExact(Integer.MAX_VALUE, 1);  // throws ArithmeticException
```

---

## 9. Floating-Point Precision — The Famous Trap

```java
System.out.println(0.1 + 0.2);   // prints 0.30000000000000004, NOT 0.3
```

**Why?** `float` and `double` use the IEEE 754 binary floating-point standard.
The number `0.1` cannot be represented exactly in binary (just like `1/3` cannot be
represented exactly in decimal). The binary representation is an approximation,
and small errors accumulate.

**Never use `double` for money or financial calculations.**

```java
// WRONG — floating point precision errors
double price = 0.1 + 0.2;  // 0.30000000000000004

// CORRECT — use BigDecimal for exact decimal arithmetic
import java.math.BigDecimal;
BigDecimal price = new BigDecimal("0.1").add(new BigDecimal("0.2"));
System.out.println(price);  // 0.3  (exact)
```

---

## 10. Operators

### Arithmetic Operators

| Operator | Meaning         | Example         | Result |
|----------|-----------------|-----------------|--------|
| `+`      | Addition        | `5 + 3`         | `8`    |
| `-`      | Subtraction     | `5 - 3`         | `2`    |
| `*`      | Multiplication  | `5 * 3`         | `15`   |
| `/`      | Division        | `5 / 2`         | `2` (integer division!) |
| `%`      | Modulus         | `5 % 2`         | `1`    |

**Integer Division Trap:**
```java
int a = 5, b = 2;
System.out.println(a / b);          // 2 — decimal part is discarded
System.out.println((double) a / b); // 2.5 — cast one operand to double first
```

### Increment and Decrement — The Pre vs Post Trap

```java
int x = 5;
System.out.println(x++);  // prints 5 — uses THEN increments (post-increment)
System.out.println(x);    // prints 6

int y = 5;
System.out.println(++y);  // prints 6 — increments THEN uses (pre-increment)
System.out.println(y);    // prints 6
```

**Memory model:** `x++` reads the value (5), stores it temporarily, increments x to 6,
then returns the temporarily stored 5.

### Compound Assignment Operators

```java
int x = 10;
x += 5;   // x = x + 5  → 15
x -= 3;   // x = x - 3  → 12
x *= 2;   // x = x * 2  → 24
x /= 4;   // x = x / 4  → 6
x %= 4;   // x = x % 4  → 2
```

**Hidden casting in compound assignment:**
```java
byte b = 10;
b = b + 5;    // COMPILE ERROR — b + 5 produces int, cannot assign to byte without cast
b += 5;       // COMPILES FINE — compound assignment has a built-in implicit narrowing cast
```

This is a tricky interview question. `+=` secretly performs a cast for you.

### Relational Operators

| Operator | Meaning                  |
|----------|--------------------------|
| `==`     | Equal to                 |
| `!=`     | Not equal to             |
| `>`      | Greater than             |
| `<`      | Less than                |
| `>=`     | Greater than or equal    |
| `<=`     | Less than or equal       |

**Warning:** `==` on reference types compares addresses, not content. (See Section 5.)

### Logical Operators

| Operator | Meaning     | Short-circuits? |
|----------|-------------|-----------------|
| `&&`     | Logical AND | Yes             |
| `\|\|`   | Logical OR  | Yes             |
| `!`      | Logical NOT | N/A             |
| `&`      | Bitwise AND | No              |
| `\|`     | Bitwise OR  | No              |

**Short-circuit evaluation** is important:
```java
int x = 0;
if (x != 0 && (10 / x) > 1) {  // safe — second condition never evaluated if first is false
    System.out.println("safe");
}

if (x != 0 & (10 / x) > 1) {   // DANGER — & evaluates BOTH sides → ArithmeticException!
    System.out.println("unsafe");
}
```

Always prefer `&&` and `||` over `&` and `|` for boolean logic.

### Bitwise Operators (Important for Interviews)

Operate on individual bits of integer types:

| Operator | Meaning        | Example         | Result |
|----------|----------------|-----------------|--------|
| `&`      | AND            | `5 & 3`         | `1`    |
| `\|`     | OR             | `5 \| 3`        | `7`    |
| `^`      | XOR            | `5 ^ 3`         | `6`    |
| `~`      | NOT (complement)| `~5`           | `-6`   |
| `<<`     | Left shift     | `5 << 1`        | `10`   |
| `>>`     | Right shift (signed) | `5 >> 1`  | `2`    |
| `>>>`    | Right shift (unsigned) | `-1 >>> 1`| large positive |

```
5 in binary:  00000101
3 in binary:  00000011

5 & 3:        00000001  = 1   (both bits must be 1)
5 | 3:        00000111  = 7   (either bit must be 1)
5 ^ 3:        00000110  = 6   (bits must be different)
```

**Real-world use:** Bit manipulation is used in flags, permissions, compression, encryption,
and performance-critical code. A common interview trick:

```java
// Check if a number is even or odd using bitwise AND
int n = 7;
System.out.println((n & 1) == 0 ? "Even" : "Odd");  // Odd (last bit is 1 for odd numbers)

// Multiply by 2 using left shift
int x = 5;
System.out.println(x << 1);  // 10 — faster than multiplication in some low-level contexts
```

### Ternary Operator

A compact one-line if-else:
```java
int age = 20;
String status = (age >= 18) ? "Adult" : "Minor";
System.out.println(status);  // Adult
```

**Syntax:** `condition ? valueIfTrue : valueIfFalse`

### instanceof Operator

Checks if an object is an instance of a particular class (covered more in OOP phase):
```java
String s = "hello";
System.out.println(s instanceof String);  // true
```

---

## 11. Operator Precedence (Execution Order)

When multiple operators appear in one expression, Java uses precedence rules:

```
Highest → Lowest Priority
1.  Postfix          x++  x--
2.  Prefix / Unary   ++x  --x  ~  !
3.  Multiplicative   *  /  %
4.  Additive         +  -
5.  Shift            <<  >>  >>>
6.  Relational       <  >  <=  >=  instanceof
7.  Equality         ==  !=
8.  Bitwise AND      &
9.  Bitwise XOR      ^
10. Bitwise OR       |
11. Logical AND      &&
12. Logical OR       ||
13. Ternary          ?:
14. Assignment       =  +=  -=  *=  /=  %=
```

**Interview trap:**
```java
int a = 5, b = 3;
int result = a++ + ++b;
// Step 1: a++ → uses 5, then a becomes 6
// Step 2: ++b → b becomes 4, uses 4
// Step 3: 5 + 4 = 9
System.out.println(result);  // 9
System.out.println(a);       // 6
System.out.println(b);       // 4
```

---

## 12. Common Mistakes Beginners Make

| Mistake                             | Problem                                       | Fix                                          |
|-------------------------------------|-----------------------------------------------|----------------------------------------------|
| `float f = 3.14;`                   | `3.14` is a `double` literal                  | Use `3.14f`                                  |
| `long l = 9999999999;`              | Too large for `int` literal                   | Use `9999999999L`                            |
| Using `==` to compare Strings       | Compares addresses, not content               | Use `.equals()`                              |
| Reading uninitialized local variable| Compile error                                 | Always initialize before use                 |
| `int result = 5 / 2;`               | Integer division drops decimal                | Cast: `(double) 5 / 2`                       |
| Ignoring integer overflow           | Silent data corruption                        | Use `long` or `Math.addExact()`              |
| Using `double` for currency         | Precision errors                              | Use `BigDecimal`                             |
| `b = b + 1` vs `b += 1` for `byte` | Former causes compile error                   | Use compound assignment or explicit cast     |

---

## 13. Best Practices

1. **Use `int` as your default integer type.** Only use `byte` or `short` if memory is extremely constrained. The JVM often promotes them to `int` internally anyway.
2. **Use `long` for IDs, timestamps, and counters** that could exceed 2 billion.
3. **Never use `float` or `double` for financial calculations.** Use `BigDecimal`.
4. **Always initialize local variables** immediately when declaring them.
5. **Prefer `&&` and `||`** over `&` and `|` for boolean conditions to leverage short-circuit evaluation.
6. **Add underscores to large numeric literals for readability** (Java 7+):
   ```java
   long population = 1_400_000_000L;  // much more readable than 1400000000L
   ```

---

## 14. Real-World Use Cases

- **`byte`** → Reading binary file data, network packet processing, image pixel manipulation
- **`int`** → Loop counters, array indices, general-purpose numbers
- **`long`** → Unix timestamps (`System.currentTimeMillis()`), database primary keys, file sizes
- **`double`** → Scientific calculations, coordinates, measurements
- **`BigDecimal`** → Banking, billing, tax calculations (any money-related code)
- **`char`** → Text processing, parsing, encoding conversion
- **`boolean`** → Feature flags, state tracking, condition results
- **Bitwise operators** → Permission systems (Unix file permissions use bit flags), network masks

---

## 15. Common Interview Questions

**Q1: What is the difference between `int` and `Integer`?**
> `int` is a primitive type — it stores the actual value directly on the Stack, has no methods,
> and cannot be null. `Integer` is a wrapper class — it is an object on the Heap that wraps an
> `int` value and provides utility methods. `Integer` can be null. (We cover wrapper classes in depth later.)

**Q2: What is the output of `System.out.println(1 + 2 + "3")`?**
> `"33"`. Operators are evaluated left to right. `1 + 2 = 3` (integer addition), then
> `3 + "3" = "33"` (string concatenation). But `System.out.println("1" + 2 + 3)` prints `"123"`.

**Q3: Can you store a `char` in an `int`?**
> Yes — widening conversion. `char` is a 16-bit unsigned integer, and `int` is 32-bit signed.
> The Unicode code point value is preserved. `char c = 'A'; int i = c;` gives `i = 65`.

**Q4: What is integer overflow and does Java throw an exception for it?**
> Integer overflow occurs when arithmetic on integers exceeds the type's range. Java does **not**
> throw an exception — the value silently wraps around using two's complement arithmetic.
> Use `Math.addExact()`, `Math.multiplyExact()`, etc. if you need overflow detection.

---

## 16. Tricky Interview Questions

**Q: What is the output?**
```java
byte b = 127;
b++;
System.out.println(b);
```
> `-128`. `byte` max is 127. Adding 1 overflows and wraps to -128. No exception is thrown.

**Q: What is the output?**
```java
int x = 10;
int y = x++ + ++x;
System.out.println(y);
System.out.println(x);
```
> `y = 22`, `x = 12`.
> - `x++` → uses 10, x becomes 11
> - `++x` → x becomes 12, uses 12
> - `y = 10 + 12 = 22`

**Q: Why does `0.1 + 0.2 != 0.3` in Java?**
> Because `double` uses IEEE 754 binary floating-point, which cannot represent 0.1 or 0.2
> exactly in binary. The stored values are the closest binary approximations, and adding two
> approximations produces a result that differs slightly from the exact decimal value 0.3.

**Q: What is the output of `System.out.println('a' + 'b')`?**
> `195`. `char` values are promoted to `int` before arithmetic. `'a'` = 97, `'b'` = 98.
> `97 + 98 = 195`. To concatenate as strings, use `"" + 'a' + 'b'` which gives `"ab"`.

**Q: Does compound assignment `+=` do a hidden cast?**
> Yes. `byte b = 5; b += 3;` compiles fine even though `b + 3` produces an `int`.
> The compound assignment operator includes an implicit narrowing cast: `b = (byte)(b + 3)`.
> This is why `b = b + 3` is a compile error but `b += 3` is not.

---

## 17. Small Coding Exercises

1. Declare variables of all 8 primitive types with appropriate values and print them.

2. What is the output of the following? Explain why:
   ```java
   System.out.println(5 / 2);
   System.out.println(5.0 / 2);
   System.out.println((double) 5 / 2);
   System.out.println(5 / 2.0);
   ```

3. Predict the output before running:
   ```java
   int a = Integer.MAX_VALUE;
   System.out.println(a + 1);
   ```

4. Without running the code, what does this print?
   ```java
   int x = 5;
   int y = ++x * x++;
   System.out.println(x);
   System.out.println(y);
   ```

5. Why does this compile but produce a surprising result?
   ```java
   double d = 0.1 + 0.2;
   System.out.println(d == 0.3);
   ```

6. Write a one-line expression using the ternary operator to return the absolute value
   of an integer without using `Math.abs()`.

7. Use bitwise operators to check if a given integer is a power of 2.
   (Hint: powers of 2 in binary have exactly one `1` bit.)

---

## 18. Summary and Revision Points

| Concept                    | Key Point                                                                 |
|----------------------------|---------------------------------------------------------------------------|
| 8 primitive types          | byte, short, int, long, float, double, char, boolean                      |
| Primitives on Stack        | Value stored directly; no heap allocation                                 |
| References on Heap         | Variable holds address; object lives on Heap                              |
| `==` on references         | Compares memory addresses, not content — use `.equals()` for content      |
| Local variables            | No default value — must initialize before reading                         |
| Instance variables         | Get default values (0, false, null)                                       |
| Widening cast              | Automatic; smaller type → larger type; no data loss                       |
| Narrowing cast             | Explicit required; larger type → smaller type; data loss possible         |
| Integer overflow           | Silent wrap-around using two's complement; no exception thrown            |
| Floating-point precision   | `double` cannot represent 0.1 exactly; use `BigDecimal` for money         |
| Short-circuit evaluation   | `&&` and `\|\|` skip evaluation of right side when result is determined   |
| Compound assignment cast   | `b += 3` hides an implicit narrowing cast; `b = b + 3` does not          |
| `long` literal             | Requires `L` suffix: `99L`                                               |
| `float` literal            | Requires `f` suffix: `3.14f`                                             |

---

## What's Coming in Phase 3

Phase 3 covers:
- **Control Statements** — `if-else`, `switch`, `for`, `while`, `do-while`, `break`, `continue`
- How the JVM executes branching and looping at the bytecode level
- Enhanced `for` loops and how they work internally
- Switch expressions (Java 14+) and pattern matching preview
- Common loop traps and infinite loop scenarios

**Before moving to Phase 3:**
Work through the 7 exercises in Section 17. They directly test the trickiest parts of this
phase — operator precedence, overflow, and casting. Share your answers when ready.
