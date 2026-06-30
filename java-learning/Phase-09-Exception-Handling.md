# Phase 9: Exception Handling — Errors, Exceptions, and Robust Code

---

## Why This Phase Matters

Every real program encounters unexpected situations — a file that doesn't exist, a network
that drops, a user who enters letters where numbers are expected, a database that goes down.

Exception handling is how Java lets your program **respond gracefully** to these situations
instead of crashing. But most developers only learn the syntax — `try-catch` — without
understanding:

- Why Java has two categories of exceptions and the design philosophy behind them
- What the JVM does when an exception is thrown (unwinding the call stack)
- Why `finally` is guaranteed to run even after a `return` statement
- Why swallowing exceptions is one of the most dangerous things you can do
- How `try-with-resources` eliminates an entire class of resource-leak bugs
- How to design custom exceptions that carry meaningful context

These are the things interviewers probe and the things that separate robust production
code from fragile code that silently loses data.

---

## 1. Goal of This Phase

By the end of Phase 9, you will be able to:

- Describe the complete exception class hierarchy
- Distinguish checked from unchecked exceptions and justify which to use
- Use `try`, `catch`, `finally`, `throw`, and `throws` correctly
- Explain exactly how the JVM unwinds the call stack during exception propagation
- Use `try-with-resources` and the `AutoCloseable` interface
- Write custom exceptions with proper context
- Use multi-catch, exception chaining, and rethrowing
- Identify and fix the most common exception anti-patterns

---

## 2. The Exception Hierarchy

All exceptional events in Java are represented as objects. The hierarchy:

```
java.lang.Throwable
      │
      ├── java.lang.Error
      │       ├── OutOfMemoryError
      │       ├── StackOverflowError
      │       ├── VirtualMachineError
      │       └── ... (JVM internal failures)
      │
      └── java.lang.Exception
              │
              ├── IOException              ← checked
              ├── SQLException             ← checked
              ├── ClassNotFoundException   ← checked
              ├── CloneNotSupportedException ← checked
              │
              └── java.lang.RuntimeException  ← unchecked
                      ├── NullPointerException
                      ├── ArrayIndexOutOfBoundsException
                      ├── ClassCastException
                      ├── IllegalArgumentException
                      ├── IllegalStateException
                      ├── NumberFormatException
                      ├── ArithmeticException
                      └── UnsupportedOperationException
```

### Three Categories

**Errors (`Error`):**
- Represent **JVM-level failures** — the JVM itself is broken
- You cannot and should not try to recover from them
- Examples: `OutOfMemoryError` (heap full), `StackOverflowError` (too deep recursion)
- Do NOT catch `Error` — your program cannot meaningfully continue

**Checked Exceptions (`Exception` minus `RuntimeException`):**
- Represent **foreseeable external failures** — things outside your code
- The compiler **forces** you to handle or declare them
- Examples: file not found, network timeout, database connection failure

**Unchecked Exceptions (`RuntimeException` and its subclasses):**
- Represent **programming mistakes** — bugs in your code
- The compiler does NOT force you to handle them
- Examples: null pointer, out-of-bounds index, invalid cast, divide by zero

---

## 3. Checked vs Unchecked — The Design Philosophy

This is one of the most debated topics in Java and a key interview discussion.

### Checked Exceptions — "You Must Deal With This"

```java
public void readFile(String path) throws IOException {  // declares the checked exception
    FileReader reader = new FileReader(path);           // might throw FileNotFoundException
    // ...
}
```

The compiler forces callers to either:
1. Handle it with `try-catch`
2. Declare it with `throws` to pass responsibility up

**The intent:** Checked exceptions represent conditions that a well-written program
should anticipate and recover from. File not found? Show the user an error message and
let them choose another file. Network timeout? Retry or show a message.

### Unchecked Exceptions — "Fix Your Code"

```java
int[] arr = new int[5];
arr[10] = 42;   // ArrayIndexOutOfBoundsException — this is a programming bug
```

`ArrayIndexOutOfBoundsException` is unchecked because the compiler shouldn't force you
to wrap every array access in a try-catch — that would be absurd. Instead, fix the bug:
check your bounds.

**The intent:** Unchecked exceptions represent programming errors that should be fixed
in code, not caught and handled at runtime.

### The Modern View

Many modern Java developers (and frameworks like Spring) prefer unchecked exceptions
for most application-level errors because:
- Checked exceptions add boilerplate (try-catch or `throws` everywhere)
- They are often caught and either ignored or rethrown anyway
- They pollute method signatures up the call stack

**Rule of thumb:**
- Use checked exceptions when the caller can **meaningfully recover**
- Use unchecked exceptions when the problem is a **programming error** or the
  caller cannot reasonably recover

---

## 4. try-catch-finally — Syntax and Execution Flow

### Basic Structure

```java
try {
    // code that might throw an exception
    int result = 10 / 0;
} catch (ArithmeticException e) {
    // handle the exception
    System.out.println("Cannot divide by zero: " + e.getMessage());
} finally {
    // ALWAYS runs — whether exception occurred or not
    System.out.println("This always executes");
}
```

### Multiple catch Blocks

```java
public void processFile(String path) {
    try {
        FileReader file   = new FileReader(path);
        int         data  = file.read();
        int         value = Integer.parseInt(String.valueOf((char) data));
    } catch (FileNotFoundException e) {
        System.out.println("File not found: " + path);
    } catch (IOException e) {
        System.out.println("Error reading file: " + e.getMessage());
    } catch (NumberFormatException e) {
        System.out.println("File content is not a number");
    }
}
```

**Rule:** Catch blocks are evaluated **top to bottom**. Place more specific exceptions
before more general ones. The compiler enforces this for checked exceptions in the same
hierarchy — catching a parent before a child is a compile error.

```java
// COMPILE ERROR — Exception catches everything before IOException gets a chance
try {
    // ...
} catch (Exception e) {
    // ...
} catch (IOException e) {   // unreachable — compiler error
    // ...
}
```

### Multi-catch (Java 7+)

When multiple exception types should be handled the same way:

```java
try {
    // ...
} catch (IOException | SQLException e) {   // handle both the same way
    log.error("Data access error", e);
    throw new ServiceException("Failed to access data", e);
}
```

The variable `e` is implicitly `final` in a multi-catch block — you cannot reassign it.

---

## 5. How the JVM Propagates Exceptions — Stack Unwinding

This is what interviewers want when they ask "what happens internally when an exception
is thrown?"

```java
public static void main(String[] args) {
    methodA();
}

public static void methodA() {
    methodB();
}

public static void methodB() {
    int result = 10 / 0;   // ArithmeticException thrown here
}
```

**Step-by-step JVM behavior:**

```
1. methodB() throws ArithmeticException
   → JVM looks for a catch block in methodB()
   → None found → methodB()'s stack frame is POPPED (unwound)

2. Exception propagates to methodA()
   → JVM looks for a catch block in methodA()
   → None found → methodA()'s stack frame is POPPED (unwound)

3. Exception propagates to main()
   → JVM looks for a catch block in main()
   → None found → main()'s stack frame is POPPED

4. Exception reaches the Thread's uncaught exception handler
   → JVM prints the stack trace and terminates the thread
```

```
Call Stack (before exception):      After unwinding:
┌─────────────────┐
│  methodB()      │  ← exception thrown here
├─────────────────┤
│  methodA()      │
├─────────────────┤
│  main()         │
└─────────────────┘

Each frame is popped as the exception propagates up
until a matching catch block is found or the stack is empty.
```

**The stack trace you see in the console is a snapshot of this call stack at the moment
the exception was thrown** — read it bottom-up to trace the call path.

---

## 6. throw vs throws

### `throw` — Manually Throwing an Exception

```java
public void setAge(int age) {
    if (age < 0 || age > 150) {
        throw new IllegalArgumentException("Invalid age: " + age);
        // execution stops here — the exception begins propagating
    }
    this.age = age;
}
```

`throw` is a statement — it creates and throws an exception object immediately.

### `throws` — Declaring a Checked Exception

```java
public void readFile(String path) throws IOException, FileNotFoundException {
    // this method might throw these checked exceptions
    // callers are warned and must handle or redeclare them
}
```

`throws` is part of a method signature — it declares that this method may throw
the listed checked exceptions. It is a warning to callers.

### The Difference

| `throw`                           | `throws`                                    |
|-----------------------------------|---------------------------------------------|
| Statement inside method body      | Part of method signature (declaration)      |
| Used to actually throw an exception| Used to declare possible exceptions         |
| Followed by an exception instance | Followed by exception class names           |
| One exception per `throw`         | Multiple exceptions can be listed           |

---

## 7. finally — The Guarantee

`finally` is guaranteed to run after the `try` block completes — whether it completes
normally, via exception, or even via `return`.

```java
public int divide(int a, int b) {
    try {
        return a / b;        // if b==0, exception thrown; if OK, return fires
    } catch (ArithmeticException e) {
        System.out.println("Division by zero");
        return -1;           // this return fires on exception
    } finally {
        System.out.println("finally runs");   // ALWAYS runs, before any return exits
    }
}
```

**`finally` runs even when `return` is in the `try` or `catch` block.**

### The `finally` Override Trap

```java
public int test() {
    try {
        return 1;     // would return 1
    } finally {
        return 2;     // OVERRIDES the try's return — method returns 2!
    }
}
System.out.println(test());  // 2
```

A `return` (or `throw`) in `finally` overrides whatever was happening in `try` or `catch`.
**Never put `return`, `break`, `continue`, or `throw` in `finally`** — it suppresses the
original exception or return value and causes very confusing behavior.

### When Does `finally` NOT Run?

- `System.exit()` is called — JVM terminates immediately
- The JVM crashes (`OutOfMemoryError` crashing the JVM itself)
- The thread is killed externally

---

## 8. try-with-resources (Java 7+) — Automatic Resource Management

Before Java 7, closing resources (files, DB connections, streams) required verbose
and error-prone patterns:

```java
// Before Java 7 — verbose and still leaks if close() throws
FileReader reader = null;
try {
    reader = new FileReader("file.txt");
    // use reader
} catch (IOException e) {
    e.printStackTrace();
} finally {
    if (reader != null) {
        try {
            reader.close();   // close() itself could throw IOException!
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### With try-with-resources

```java
// Java 7+ — clean, guaranteed close(), no leaks
try (FileReader reader = new FileReader("file.txt")) {
    // use reader
} catch (IOException e) {
    e.printStackTrace();
}
// reader.close() is AUTOMATICALLY called at end of try block — always, even on exception
```

### How It Works — The `AutoCloseable` Interface

Any class that implements `AutoCloseable` (or its subinterface `Closeable`) can be
used in try-with-resources:

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

The compiler transforms `try (Resource r = new Resource())` into a `try-finally` that
calls `r.close()` in the `finally` block — but with proper handling of exceptions from
`close()` itself (suppressed exceptions).

### Multiple Resources

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {

    while (rs.next()) {
        // process results
    }
} catch (SQLException e) {
    // handle
}
// rs, ps, conn all closed in reverse order automatically
```

Resources are closed in **reverse order** of declaration (last opened, first closed).

### Custom AutoCloseable

```java
public class DatabaseConnection implements AutoCloseable {
    public DatabaseConnection(String url) {
        System.out.println("Connection opened");
    }

    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }

    @Override
    public void close() {
        System.out.println("Connection closed");   // auto-called by try-with-resources
    }
}

try (DatabaseConnection conn = new DatabaseConnection("jdbc:...")) {
    conn.query("SELECT * FROM users");
}
// Output:
// Connection opened
// Executing: SELECT * FROM users
// Connection closed
```

---

## 9. Exception Information Methods

```java
try {
    int[] arr = new int[5];
    arr[10] = 1;
} catch (ArrayIndexOutOfBoundsException e) {
    e.getMessage()       // "Index 10 out of bounds for length 5"
    e.toString()         // "java.lang.ArrayIndexOutOfBoundsException: Index 10..."
    e.printStackTrace()  // prints full stack trace to stderr
    e.getCause()         // the exception that caused this one (null if none)
    e.getClass().getName() // "java.lang.ArrayIndexOutOfBoundsException"
}
```

---

## 10. Custom Exceptions

Create custom exceptions when you want to:
- Carry domain-specific context (not just a message)
- Distinguish your application's errors from Java's standard ones
- Provide a meaningful exception hierarchy for your domain

### Creating a Custom Exception

```java
// Custom checked exception
public class InsufficientFundsException extends Exception {
    private final double amount;
    private final double balance;

    public InsufficientFundsException(double amount, double balance) {
        super(String.format(
            "Cannot withdraw %.2f. Available balance: %.2f", amount, balance));
        this.amount  = amount;
        this.balance = balance;
    }

    public double getAmount()  { return amount; }
    public double getBalance() { return balance; }
}

// Custom unchecked exception
public class UserNotFoundException extends RuntimeException {
    private final long userId;

    public UserNotFoundException(long userId) {
        super("User not found with id: " + userId);
        this.userId = userId;
    }

    public long getUserId() { return userId; }
}
```

### Using Custom Exceptions

```java
public class BankAccount {
    private double balance;

    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(amount, balance);
        }
        balance -= amount;
    }
}

try {
    account.withdraw(500.0);
} catch (InsufficientFundsException e) {
    System.out.println(e.getMessage());
    System.out.printf("Shortfall: %.2f%n", e.getAmount() - e.getBalance());
}
```

---

## 11. Exception Chaining — Preserving the Root Cause

When you catch one exception and throw another, always pass the original as the cause.
Without this, the root cause is lost and debugging becomes a nightmare.

```java
// BAD — root cause is lost
public User findUser(long id) {
    try {
        return database.query("SELECT * FROM users WHERE id = " + id);
    } catch (SQLException e) {
        throw new UserNotFoundException(id);   // e is swallowed — lost forever
    }
}

// GOOD — root cause is preserved
public User findUser(long id) {
    try {
        return database.query("SELECT * FROM users WHERE id = " + id);
    } catch (SQLException e) {
        throw new UserNotFoundException(id, e);  // e is chained as the cause
    }
}

// Custom exception accepting cause:
public UserNotFoundException(long userId, Throwable cause) {
    super("User not found with id: " + userId, cause);
    this.userId = userId;
}
```

When you call `e.getCause()` on the `UserNotFoundException`, you get back the original
`SQLException` with its full context.

---

## 12. Exception Anti-Patterns — What NOT to Do

### Anti-Pattern 1: Swallowing Exceptions (Most Dangerous)

```java
// TERRIBLE — exception silently disappears, program continues in wrong state
try {
    processPayment(order);
} catch (Exception e) {
    // do nothing
}
```

This is the single most dangerous thing you can do. The error is hidden, the program
continues in an invalid state, and debugging becomes impossible. If you cannot handle an
exception, at minimum log it.

### Anti-Pattern 2: Catching `Exception` or `Throwable`

```java
// BAD — catches too broadly, including programming errors you should fix
try {
    // ...
} catch (Exception e) {
    log.error("Something went wrong", e);
}
```

Catching `Exception` catches `RuntimeException`s — which are bugs. You are hiding
bugs instead of fixing them. Catch the specific exception type you expect.

### Anti-Pattern 3: Using Exceptions for Flow Control

```java
// BAD — exceptions are slow, this is an abuse of the mechanism
try {
    int value = Integer.parseInt(input);
} catch (NumberFormatException e) {
    value = 0;   // using exception as an if-else — terrible practice
}

// GOOD — check first, parse after
if (input != null && input.matches("-?\\d+")) {
    int value = Integer.parseInt(input);
} else {
    int value = 0;
}
```

Exception creation captures a full stack trace — it is expensive. Use exceptions for
exceptional situations, not for normal conditional logic.

### Anti-Pattern 4: Losing the Stack Trace

```java
// BAD — rethrows but loses original stack trace location
catch (SQLException e) {
    throw new RuntimeException(e.getMessage());  // stack trace shows THIS line, not the SQL line
}

// GOOD — wraps and preserves full chain
catch (SQLException e) {
    throw new RuntimeException("Database error during user lookup", e);  // full chain preserved
}
```

### Anti-Pattern 5: Empty finally with return

```java
// BAD — finally return suppresses exception from try block
try {
    throw new RuntimeException("Error");
} finally {
    return;   // exception is SWALLOWED — calling code never knows it happened
}
```

---

## 13. Common Mistakes Beginners Make

| Mistake                                   | Problem                                             | Fix                                                |
|-------------------------------------------|-----------------------------------------------------|----------------------------------------------------|
| Empty catch block                         | Exception silently swallowed                        | At minimum log the exception                       |
| Catch `Exception` too broadly             | Hides programming bugs                              | Catch specific exception types                     |
| `return` in finally                       | Overrides try/catch return, suppresses exceptions   | Never return/throw from finally                    |
| Not closing resources manually            | Resource leak (file handles, DB connections)        | Use try-with-resources                             |
| Losing root cause when rethrowing         | Can't debug the original problem                    | Always pass original exception as cause            |
| `throws Exception` on all methods         | Forces callers to handle the most general type      | Declare specific exception types                   |
| Catching then rethrowing same exception   | Pointless wrapping, double stack trace              | Either handle it or let it propagate               |
| Using exceptions for flow control         | Slow, semantically wrong                            | Use if-else, Optional, or validation first         |

---

## 14. Best Practices

1. **Catch specific exceptions**, not `Exception` or `Throwable`. The more specific, the better.

2. **Always log or handle** — never swallow with an empty catch block.

3. **Use try-with-resources** for anything that implements `AutoCloseable` — no exceptions
   (pun intended). This eliminates resource leaks entirely.

4. **Preserve the cause chain** when wrapping exceptions. Pass the original exception
   as the cause constructor argument.

5. **Custom exceptions should extend `RuntimeException`** for application errors that
   callers typically cannot recover from. Extend `Exception` only when recovery is
   genuinely expected.

6. **Include context in exception messages.** `"User not found: id=42"` is infinitely
   more useful than `"User not found"` when debugging at 2am.

7. **Fail fast.** Validate inputs early with `IllegalArgumentException` or
   `NullPointerException`. Don't let bad data flow deep into the system before failing.

8. **Never catch `Error`.** `OutOfMemoryError`, `StackOverflowError` — these are JVM
   failures. Catching them gives false hope that you can recover. You can't.

---

## 15. Real-World Use Cases

- **Checked exceptions** → File I/O (`IOException`), JDBC (`SQLException`), network
- **Unchecked exceptions** → Validation failure, null checks, state violations
- **try-with-resources** → Database connections, file readers/writers, HTTP clients
- **Custom exceptions** → Domain exceptions in Spring services (`OrderNotFoundException`,
  `PaymentFailedException`, `InvalidTokenException`)
- **Exception chaining** → Service layer catching infrastructure exceptions and wrapping
  in domain exceptions
- **`finally`** → Releasing locks, clearing thread-local state, metrics recording

---

## 16. Common Interview Questions

**Q1: What is the difference between checked and unchecked exceptions?**
> Checked exceptions extend `Exception` (not `RuntimeException`) and the compiler forces
> you to handle or declare them. They represent foreseeable external failures where recovery
> is possible (I/O, network, database). Unchecked exceptions extend `RuntimeException` and
> represent programming errors that should be fixed in code, not caught at runtime.

**Q2: What is the difference between `throw` and `throws`?**
> `throw` is a statement inside a method body that actually throws an exception instance.
> `throws` is a keyword in a method signature that declares the checked exceptions a method
> may throw, warning callers to handle them.

**Q3: Is `finally` always executed?**
> Almost always. `finally` runs after `try`/`catch` completes regardless of whether an
> exception occurred or a `return` was hit. The only exceptions are: `System.exit()` is
> called, the JVM itself crashes, or the thread is forcibly killed.

**Q4: What is try-with-resources and what interface does it require?**
> A Java 7+ feature that automatically closes resources at the end of the `try` block.
> The resource class must implement `AutoCloseable` (or `Closeable`). The compiler
> generates a `finally` block that calls `close()` — even if an exception occurs.

**Q5: What happens if both `try` and `finally` throw exceptions?**
> The exception from `finally` **replaces** the exception from `try`. The original
> exception is lost (suppressed). This is one reason you should never throw from `finally`.
> In try-with-resources, the `close()` exception is added as a suppressed exception
> (accessible via `getSuppressed()`) and the original exception propagates.

---

## 17. Tricky Interview Questions

**Q: What is the output?**
```java
public static int test() {
    try {
        return 1;
    } finally {
        return 2;
    }
}
System.out.println(test());
```
> `2`. The `finally` block runs before the `return 1` actually exits the method.
> Since `finally` contains its own `return 2`, it overrides the `return 1`.

**Q: What is the output?**
```java
try {
    System.out.println("try");
    throw new RuntimeException();
} catch (RuntimeException e) {
    System.out.println("catch");
    throw e;
} finally {
    System.out.println("finally");
}
```
> `try`, `catch`, `finally` — then the exception propagates to the caller.
> `finally` always runs, even when `catch` rethrows.

**Q: Can a catch block throw an exception?**
> Yes. A `catch` block can throw the same exception (rethrowing), a different exception
> (wrapping), or a new exception entirely. If it throws, the `finally` block still runs,
> then the new exception propagates up.

**Q: What is a suppressed exception?**
> In try-with-resources, if the `try` block throws AND `close()` also throws, the `close()`
> exception is added to the primary exception as a suppressed exception (not lost).
> You retrieve suppressed exceptions via `e.getSuppressed()`. This is superior to plain
> `try-finally` where the `finally` exception silently replaces the original.

**Q: Is it good practice to catch `NullPointerException`?**
> Almost never. `NullPointerException` is an unchecked exception indicating a programming
> bug — a null reference was used where an object was expected. The correct fix is to
> eliminate the null (use `Optional`, validate inputs, initialize properly) — not to
> catch and hide the bug. The rare valid exception: calling external code you don't control
> that poorly documents its null behavior.

---

## 18. Small Coding Exercises

1. Write a method `divide(int a, int b)` that:
   - Catches `ArithmeticException` if b is 0
   - Returns -1 and prints a message in that case
   - Uses `finally` to print "operation complete" regardless

2. Write a method `readFirstLine(String path)` that:
   - Uses try-with-resources with `BufferedReader`
   - Returns the first line of the file
   - Declares `throws IOException` properly
   - Add a catch for `FileNotFoundException` with a specific message

3. Create a custom unchecked exception `InvalidAgeException` with:
   - A field storing the invalid age value
   - A message like `"Age must be between 0 and 150, got: 200"`
   - Use it in a `Person` class `setAge()` method

4. Demonstrate exception chaining:
   - Method A calls Method B
   - Method B throws a `SQLException` (simulate with `new SQLException("DB down")`)
   - Method A catches it and wraps it in a custom `ServiceException`
   - In `main`, catch `ServiceException` and print both the message and the cause

5. Demonstrate the swallowing anti-pattern — then fix it:
   ```java
   // Buggy version
   try {
       String s = null;
       s.length();
   } catch (Exception e) {
       // nothing
   }
   System.out.println("Program continues with wrong state");
   ```

6. Write a method that reads an integer from a String safely:
   - If valid, return the parsed integer
   - If null or blank, throw `IllegalArgumentException`
   - If not a number, throw `IllegalArgumentException` with the original
     `NumberFormatException` as the cause

7. Show the `finally` return trap:
   - Write a method with `return 10` in `try` and `return 20` in `finally`
   - Predict the output, run it, and explain why

---

## 19. Summary and Revision Points

| Concept                        | Key Point                                                                        |
|--------------------------------|----------------------------------------------------------------------------------|
| `Error`                        | JVM failures — never catch; cannot recover                                       |
| Checked exception              | Compiler-enforced; external failures; must handle or declare with `throws`       |
| Unchecked exception            | Programming bugs; extend `RuntimeException`; compiler does not enforce           |
| `throw`                        | Statement that throws an exception instance from method body                     |
| `throws`                       | Method signature declaration of checked exceptions callers must handle           |
| catch order                    | More specific before more general — compiler error if parent catches child first |
| Multi-catch (Java 7+)          | `catch (A \| B e)` — variable is implicitly final                                |
| `finally` guarantee            | Runs after try/catch always — except System.exit() or JVM crash                 |
| `return` in finally            | Overrides try/catch return — NEVER do this                                       |
| try-with-resources             | Auto-calls `close()` on `AutoCloseable`; resources closed in reverse order       |
| Suppressed exceptions          | try-with-resources preserves both exceptions via `getSuppressed()`               |
| Exception chaining             | Pass original as cause: `new MyException("msg", cause)`                          |
| Swallowing exceptions          | Empty catch block — single most dangerous anti-pattern                           |
| Custom exception fields        | Add fields for domain context beyond just the message string                     |
| Fail fast                      | Validate early, throw immediately — don't let bad state propagate deep           |

---

## What's Coming in Phase 10

Phase 10 covers **Generics** — one of the most powerful and most confusing Java features:
- Why generics exist — the pre-generics nightmare with raw types and casting
- Type parameters, bounded wildcards (`? extends`, `? super`)
- Generic methods and generic classes
- Type erasure — what generics compile to and why it matters
- The PECS principle (`Producer Extends, Consumer Super`)
- Common generics pitfalls — why `List<Dog>` is NOT a `List<Animal>`

**Before moving to Phase 10:**
Complete the 7 exercises in Section 18. Exercise 4 (exception chaining) and
Exercise 6 (safe integer parsing) are the most production-relevant.
Share your answers when ready.
