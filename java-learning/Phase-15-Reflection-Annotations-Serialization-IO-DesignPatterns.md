# Phase 15: Reflection, Annotations, Serialization, I/O, Design Patterns & Best Practices

---

## Why This Phase Matters

This is the final phase of the Core Java roadmap. It covers the topics that separate
developers who know Java from developers who understand how Java-powered tools work:

- **Reflection** is how frameworks like Spring, Hibernate, and JUnit work internally.
  Without it, dependency injection, ORM mapping, and test discovery would be impossible.
- **Annotations** are how modern Java communicates metadata — `@Autowired`, `@Entity`,
  `@Test`, `@Override` all depend on the annotation system.
- **Serialization** is how objects travel across networks or persist to disk.
- **I/O** is how every program interacts with the world — files, streams, sockets.
- **Design Patterns** are the vocabulary of experienced developers — reusable solutions
  to recurring design problems.
- **Best Practices** are the principles that make code maintainable, testable, and robust
  under real-world conditions.

---

## 1. Goal of This Phase

By the end of Phase 15, you will be able to:

- Use reflection to inspect and manipulate classes at runtime
- Create and process custom annotations
- Serialize and deserialize objects correctly
- Use Java I/O and NIO APIs for file and stream operations
- Recognize, implement, and explain the most important design patterns
- Apply SOLID principles and clean code practices in your daily work

---

## PART A: REFLECTION

---

## 2. What Is Reflection?

Reflection is the ability of a program to **examine and modify its own structure
and behavior at runtime**. Through reflection, you can:

- Inspect class names, fields, methods, constructors, and annotations
- Instantiate objects without knowing their type at compile time
- Invoke methods by name at runtime
- Access and modify private fields

This is the foundation of:
- **Spring IoC container** — reads class structure to inject dependencies
- **Hibernate** — maps fields to database columns automatically
- **JUnit** — discovers and runs methods annotated with `@Test`
- **Jackson** — serializes/deserializes object fields to/from JSON

### 2.1 Getting the Class Object

Every loaded class has exactly one `java.lang.Class<T>` object in the JVM:

```java
// Three ways to get a Class object:

// 1. From an instance — most common
Employee emp = new Employee("Alice", 30);
Class<?> c1 = emp.getClass();

// 2. Class literal — compile-time (no object needed)
Class<Employee> c2 = Employee.class;

// 3. By name string — dynamic (useful when class name comes from config)
Class<?> c3 = Class.forName("com.company.Employee");   // throws ClassNotFoundException
```

### 2.2 Inspecting Class Structure

```java
Class<?> clazz = Employee.class;

// Basic class info
System.out.println(clazz.getName());          // "com.company.Employee"
System.out.println(clazz.getSimpleName());    // "Employee"
System.out.println(clazz.getPackageName());   // "com.company"
System.out.println(clazz.getSuperclass());    // class java.lang.Object
System.out.println(Arrays.toString(clazz.getInterfaces()));  // []

Modifier.isPublic(clazz.getModifiers());      // true
Modifier.isAbstract(clazz.getModifiers());    // false
```

### 2.3 Inspecting and Accessing Fields

```java
Class<?> clazz = Employee.class;

// getDeclaredFields() — all fields in THIS class (public + private + protected)
// getFields()         — only PUBLIC fields in this class AND superclasses
Field[] fields = clazz.getDeclaredFields();

for (Field field : fields) {
    System.out.println(field.getName() + " : " + field.getType().getSimpleName());
}
// name : String
// age  : int
// salary : double

// Accessing a private field
Field nameField = clazz.getDeclaredField("name");
nameField.setAccessible(true);   // bypass access control

Employee emp = new Employee("Alice", 30, 75000.0);
String name = (String) nameField.get(emp);         // read value: "Alice"
nameField.set(emp, "Bob");                          // write value: changes name to "Bob"
System.out.println(emp.getName());                  // "Bob"
```

**`setAccessible(true)` is powerful but dangerous.** It bypasses encapsulation.
Use only in frameworks and tools — not in normal application code.
Java 9+ module system restricts this for code in unnamed modules.

### 2.4 Inspecting and Invoking Methods

```java
Class<?> clazz = Employee.class;

// getDeclaredMethods() — all methods in THIS class
// getMethods()         — all public methods including inherited
Method[] methods = clazz.getDeclaredMethods();

for (Method method : methods) {
    System.out.println(method.getName() + "("
        + Arrays.stream(method.getParameterTypes())
                .map(Class::getSimpleName)
                .collect(Collectors.joining(", "))
        + ") → " + method.getReturnType().getSimpleName());
}

// Invoking a method by name
Method giveRaise = clazz.getDeclaredMethod("giveRaise", double.class);
giveRaise.setAccessible(true);

Employee emp = new Employee("Alice", 30, 75000.0);
giveRaise.invoke(emp, 10.0);   // calls emp.giveRaise(10.0)
System.out.println(emp.getSalary());  // 82500.0
```

### 2.5 Creating Objects Without new

```java
// Using no-arg constructor
Class<?> clazz = Class.forName("com.company.Employee");
Employee emp = (Employee) clazz.getDeclaredConstructor().newInstance();

// Using parameterized constructor
Constructor<?> ctor = clazz.getDeclaredConstructor(String.class, int.class, double.class);
Employee emp2 = (Employee) ctor.newInstance("Alice", 30, 75000.0);
```

This is exactly how Spring creates beans — it reads the class name from configuration,
loads it with `Class.forName()`, and creates an instance with `newInstance()`.

### 2.6 Real-World: Building a Mini Dependency Injector

```java
// Simple @Inject annotation processor using reflection
public class MiniContainer {

    public <T> T create(Class<T> type) throws Exception {
        T instance = type.getDeclaredConstructor().newInstance();

        for (Field field : type.getDeclaredFields()) {
            if (field.isAnnotationPresent(Inject.class)) {
                field.setAccessible(true);
                Object dependency = create(field.getType());  // recursive creation
                field.set(instance, dependency);
            }
        }
        return instance;
    }
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
@interface Inject {}

class UserRepository {
    public String findUser(long id) { return "Alice"; }
}

class UserService {
    @Inject
    private UserRepository repository;   // will be injected by MiniContainer

    public String getUser(long id) {
        return repository.findUser(id);
    }
}

UserService service = new MiniContainer().create(UserService.class);
System.out.println(service.getUser(1));   // "Alice" — repository was injected!
```

### 2.7 Performance Cost of Reflection

Reflection is significantly slower than direct code:
- Every reflective call bypasses JIT inlining
- Access checks are performed on every `invoke()` call (unless cached)
- No compile-time type safety

**Mitigation:**
- Cache `Method`, `Field`, `Constructor` objects — lookup is slow, invocation is faster
- Use `setAccessible(true)` once on the cached object
- For performance-critical paths, use MethodHandles (Java 7+) or LambdaMetafactory

---

## PART B: ANNOTATIONS

---

## 3. Annotations — Metadata on Code

Annotations add **metadata** to code elements (classes, methods, fields, parameters).
They do nothing by themselves — they are read and acted upon by:
- The **compiler** (`@Override`, `@SuppressWarnings`, `@Deprecated`)
- **Annotation processors** at compile time (Lombok, MapStruct)
- **Frameworks** at runtime via reflection (Spring, JUnit, Hibernate)

### 3.1 Built-In Java Annotations

```java
@Override              // compiler: verify this overrides a parent method
@Deprecated            // compiler: mark as obsolete, warn callers
@SuppressWarnings("unchecked")  // compiler: suppress specified warnings
@FunctionalInterface   // compiler: verify exactly one abstract method
@SafeVarargs           // compiler: suppress heap pollution warnings for varargs

// Meta-annotations (annotations on annotations):
@Retention(RetentionPolicy.RUNTIME)  // when annotation info is available
@Target(ElementType.METHOD)          // where annotation can be placed
@Documented                          // include in Javadoc
@Inherited                           // subclasses inherit the annotation
@Repeatable(Container.class)        // same annotation can appear multiple times
```

### 3.2 Retention Policies

```java
public enum RetentionPolicy {
    SOURCE,   // annotation exists only in .java file — discarded by compiler
              // example: @Override, @SuppressWarnings
    CLASS,    // annotation stored in .class file — discarded by JVM at load time
              // example: @NonNull in some tools — default if not specified
    RUNTIME   // annotation stored in .class AND available at runtime via reflection
              // example: @Autowired, @Test, @Entity
}
```

Only `RUNTIME` annotations are accessible via reflection.

### 3.3 Target Types

```java
public enum ElementType {
    TYPE,             // class, interface, enum, record
    FIELD,            // instance and static fields
    METHOD,           // methods
    PARAMETER,        // method parameters
    CONSTRUCTOR,      // constructors
    LOCAL_VARIABLE,   // local variables
    ANNOTATION_TYPE,  // other annotations
    PACKAGE,          // package declarations
    TYPE_PARAMETER,   // generic type parameters (T, E, etc.)
    TYPE_USE          // any use of a type (Java 8+)
}
```

### 3.4 Creating Custom Annotations

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)   // available at runtime for reflection
@Target({ElementType.METHOD, ElementType.TYPE})  // on methods and classes
public @interface Loggable {
    String level() default "INFO";   // element with default value
    String message() default "";     // element with default
}
```

Annotation elements look like methods but are actually values:
- Can be: primitives, `String`, `Class<?>`, enums, other annotations, or arrays of these
- Cannot be: `null` (use empty string or special constant as "no value" sentinel)

### 3.5 Processing Annotations at Runtime

```java
// Using the annotation
@Loggable(level = "DEBUG", message = "User lookup executed")
public User findUser(long id) {
    return repository.findById(id);
}

// Processing at runtime via reflection
public class LoggingAspect {
    public void processMethod(Object target, Method method, Object[] args) throws Exception {
        if (method.isAnnotationPresent(Loggable.class)) {
            Loggable log = method.getAnnotation(Loggable.class);
            System.out.printf("[%s] %s%n", log.level(), log.message());
        }
        method.invoke(target, args);
    }
}
```

### 3.6 Real-World Annotation Examples

```java
// Validation annotation (like Bean Validation)
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface NotBlank {
    String message() default "Field must not be blank";
}

// Validator using reflection
public class Validator {
    public List<String> validate(Object obj) throws Exception {
        List<String> errors = new ArrayList<>();
        for (Field field : obj.getClass().getDeclaredFields()) {
            field.setAccessible(true);
            if (field.isAnnotationPresent(NotBlank.class)) {
                Object value = field.get(obj);
                if (value == null || value.toString().isBlank()) {
                    errors.add(field.getName() + ": "
                        + field.getAnnotation(NotBlank.class).message());
                }
            }
        }
        return errors;
    }
}

// Usage
class UserForm {
    @NotBlank
    private String username;
    @NotBlank(message = "Email is required")
    private String email;
}
```

---

## PART C: SERIALIZATION

---

## 4. Serialization — Objects to Bytes and Back

Serialization converts a Java object into a byte stream.
Deserialization reconstructs the object from the byte stream.

**Use cases:** Persisting objects to disk, sending objects over a network (RMI),
caching objects in distributed caches.

### 4.1 Java Built-in Serialization

```java
import java.io.*;

public class Employee implements Serializable {
    private static final long serialVersionUID = 1L;  // version ID — CRITICAL
    private String name;
    private int age;
    private transient String password;  // transient — NOT serialized
    private static int count = 0;       // static — NOT serialized (belongs to class)
}

// Serializing (object → file)
Employee emp = new Employee("Alice", 30);
try (ObjectOutputStream oos = new ObjectOutputStream(
        new FileOutputStream("employee.ser"))) {
    oos.writeObject(emp);
}

// Deserializing (file → object)
try (ObjectInputStream ois = new ObjectInputStream(
        new FileInputStream("employee.ser"))) {
    Employee restored = (Employee) ois.readObject();
    System.out.println(restored.getName());  // "Alice"
    System.out.println(restored.getPassword()); // null — transient was not saved
}
```

### 4.2 `serialVersionUID` — The Version Contract

```java
private static final long serialVersionUID = 1L;
```

**What it is:** A version identifier for the serialized form of a class.

**What happens if you don't declare it:** The JVM generates one automatically from
the class structure. Any change to the class (add a field, change a method signature)
generates a different UID — causing `InvalidClassException` when deserializing old data.

**Best practice:** Always declare it explicitly. Increment it consciously when making
incompatible changes.

```java
// Version 1 — serialized to disk
public class Config implements Serializable {
    private static final long serialVersionUID = 1L;
    private String host;
}

// Version 2 — added a field
public class Config implements Serializable {
    private static final long serialVersionUID = 1L;  // keep same if backward compatible
    private String host;
    private int port = 8080;  // old serialized data will use default (0) for this field
}
```

### 4.3 `transient` — Excluding Fields

Fields marked `transient` are excluded from serialization:
- Passwords, security tokens
- Derived/computed values (recalculate on deserialization)
- Non-serializable fields (streams, threads, connections)
- Large data that can be reconstructed

```java
public class Session implements Serializable {
    private static final long serialVersionUID = 1L;
    private String userId;
    private transient String authToken;     // sensitive — exclude
    private transient Connection dbConn;    // non-serializable — must exclude
    private transient int cachedHash;       // computed — exclude, recalculate later
}
```

### 4.4 Customizing Serialization

```java
public class Employee implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private String encryptedSalary;  // store encrypted, not raw

    // Custom serialization
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();  // write all non-transient fields normally
        // additional custom logic
    }

    // Custom deserialization
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();    // read all non-transient fields normally
        // validate, decrypt, compute derived fields
        if (name == null) throw new InvalidObjectException("name cannot be null");
    }
}
```

### 4.5 Java Serialization vs JSON/Binary Formats

| Aspect           | Java Serialization    | JSON (Jackson/Gson)      | Protocol Buffers / Avro  |
|------------------|-----------------------|--------------------------|--------------------------|
| Format           | Binary (JVM-specific) | Text (human-readable)    | Binary (schema-driven)   |
| Language         | Java only             | Any language             | Any language             |
| Performance      | Slow                  | Medium                   | Fast                     |
| Security         | Risky (RCE attacks)   | Safe                     | Safe                     |
| Versioning       | Manual (`serialVersionUID`) | Flexible (optional fields) | Schema-enforced      |
| Use in production| Avoid for new code    | REST APIs, configs       | Microservices, Kafka      |

**Java's built-in serialization has serious security vulnerabilities** (deserialization
attacks can achieve Remote Code Execution). In modern production code, use JSON
(Jackson/Gson) or a binary format (Protobuf, Avro) instead.

---

## PART D: I/O AND NIO

---

## 5. Java I/O — Reading and Writing Data

### 5.1 The I/O Stream Hierarchy

```
Byte Streams (raw binary data):
InputStream  → FileInputStream, BufferedInputStream, ObjectInputStream
OutputStream → FileOutputStream, BufferedOutputStream, ObjectOutputStream

Character Streams (text data — handles encoding):
Reader → FileReader, BufferedReader, InputStreamReader
Writer → FileWriter, BufferedWriter, PrintWriter, OutputStreamWriter
```

**Rule:** Use character streams (`Reader`/`Writer`) for text. Use byte streams
(`InputStream`/`OutputStream`) for binary data (images, audio, serialized objects).

### 5.2 Reading Files — Classic I/O

```java
// Reading a text file line by line
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}  // reader.close() called automatically

// Writing to a text file
try (BufferedWriter writer = new BufferedWriter(new FileWriter("output.txt"))) {
    writer.write("Line 1");
    writer.newLine();
    writer.write("Line 2");
}

// Appending to a file
try (FileWriter writer = new FileWriter("log.txt", true)) {  // true = append mode
    writer.write("New log entry\n");
}
```

**Always use `BufferedReader`/`BufferedWriter`** — they buffer I/O in memory, drastically
reducing the number of system calls (reading one line at a time vs one byte at a time).

### 5.3 Java NIO — The Modern I/O API

`java.nio` (New I/O) was introduced in Java 1.4. `java.nio.file` (Path API) was added
in Java 7. It is the preferred API for file operations in modern Java.

```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

// Path — the modern replacement for File
Path path = Path.of("data", "employees.csv");  // cross-platform path
Path absolute = path.toAbsolutePath();
Path parent = path.getParent();               // data/
Path filename = path.getFileName();           // employees.csv
```

### 5.4 The `Files` Utility Class — Modern File Operations

```java
Path file = Path.of("data.txt");

// Reading
String content      = Files.readString(file);                          // all text at once
List<String> lines  = Files.readAllLines(file, StandardCharsets.UTF_8); // all lines
byte[] bytes        = Files.readAllBytes(file);                        // raw bytes

// Writing
Files.writeString(file, "Hello World");                               // write string
Files.write(file, List.of("line1", "line2"), StandardCharsets.UTF_8); // write lines
Files.write(file, bytes);                                              // write bytes
// Append:
Files.writeString(file, "more content", StandardOpenOption.APPEND);

// File operations
Files.copy(source, dest, StandardCopyOption.REPLACE_EXISTING);
Files.move(source, dest, StandardCopyOption.ATOMIC_MOVE);
Files.delete(path);
Files.deleteIfExists(path);

// Checking
Files.exists(path);
Files.isDirectory(path);
Files.isReadable(path);
Files.size(path);           // in bytes

// Creating
Files.createFile(path);
Files.createDirectory(path);
Files.createDirectories(path);   // creates parent directories too

// Streaming content (lazy — good for large files)
try (Stream<String> lines = Files.lines(path)) {
    lines.filter(l -> l.contains("ERROR"))
         .forEach(System.out::println);
}

// Walking a directory tree
try (Stream<Path> paths = Files.walk(Path.of("src"))) {
    paths.filter(p -> p.toString().endsWith(".java"))
         .forEach(System.out::println);
}
```

### 5.5 NIO Channels and Buffers — High-Performance I/O

For high-throughput scenarios (large files, network I/O), NIO provides:

```java
// Reading with FileChannel and ByteBuffer
try (FileChannel channel = FileChannel.open(Path.of("large.bin"), StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(4096);  // 4KB buffer

    while (channel.read(buffer) > 0) {
        buffer.flip();         // switch from write mode to read mode
        while (buffer.hasRemaining()) {
            byte b = buffer.get();
            // process byte
        }
        buffer.clear();        // ready for next read
    }
}
```

**Key NIO concepts:**
- **Channel** — like a stream but bidirectional; can read and write
- **Buffer** — fixed-size data container; has position, limit, capacity
- **Selector** — allows one thread to monitor multiple channels (non-blocking I/O)

**Buffer modes:** `flip()` switches from write mode (filling the buffer) to read mode
(consuming the buffer). `clear()` resets for writing again.

### 5.6 File vs Path — When to Use Which

| Aspect       | `java.io.File` (legacy)          | `java.nio.file.Path` (modern)        |
|--------------|----------------------------------|--------------------------------------|
| API          | Old, limited                     | Rich, expressive                     |
| Error handling| Returns false on failure         | Throws specific exceptions           |
| Symlinks     | Poor support                     | Full support                         |
| Atomic ops   | Not supported                    | `StandardCopyOption.ATOMIC_MOVE`     |
| Streams      | Not integrated                   | Works with `Stream<Path>` (Java 8+)  |
| Use          | Legacy code, some APIs require it| All new code                         |

---

## PART E: DESIGN PATTERNS

---

## 6. Design Patterns — Reusable Solutions to Recurring Problems

Design patterns are battle-tested solutions to commonly occurring design problems.
They are not code — they are templates for structuring code. Learning them gives you:
- A shared vocabulary with other developers
- Solutions to problems you haven't encountered yet
- Better answers in system design interviews

Patterns are organized into three categories:

```
Creational  — how objects are created
Structural  — how objects are composed
Behavioral  — how objects communicate
```

---

## 7. Creational Patterns

### 7.1 Singleton — One Instance Per JVM

Ensures a class has only one instance and provides a global access point.

```java
// Thread-safe singleton with double-checked locking
public class DatabaseConnectionPool {
    private static volatile DatabaseConnectionPool instance;

    private DatabaseConnectionPool() {
        // private — prevent external instantiation
    }

    public static DatabaseConnectionPool getInstance() {
        if (instance == null) {                      // first check (no lock)
            synchronized (DatabaseConnectionPool.class) {
                if (instance == null) {              // second check (with lock)
                    instance = new DatabaseConnectionPool();
                }
            }
        }
        return instance;
    }
}
```

**Why `volatile`?** Without it, the JVM may publish a partially-constructed instance
due to instruction reordering. `volatile` prevents this by ensuring the write to
`instance` is fully flushed before it becomes visible to other threads.

**Better alternative — Enum Singleton (Bill Pugh's recommendation):**
```java
public enum AppConfig {
    INSTANCE;

    private final String dbUrl = "jdbc:mysql://localhost/mydb";

    public String getDbUrl() { return dbUrl; }
}

// Usage:
AppConfig.INSTANCE.getDbUrl();
```

Enum singletons are thread-safe by JVM guarantee, serialization-safe (enum values are
singletons by spec), and immune to reflection attacks.

### 7.2 Factory Method — Delegate Object Creation to Subclasses

```java
// Product interface
public interface Notification {
    void send(String message);
}

// Concrete products
public class EmailNotification implements Notification {
    @Override public void send(String message) {
        System.out.println("EMAIL: " + message);
    }
}

public class SmsNotification implements Notification {
    @Override public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

// Factory — creates the right type based on input
public class NotificationFactory {
    public static Notification create(String type) {
        return switch (type.toUpperCase()) {
            case "EMAIL" -> new EmailNotification();
            case "SMS"   -> new SmsNotification();
            default      -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}

// Usage — caller doesn't know or care which class is created
Notification n = NotificationFactory.create("EMAIL");
n.send("Welcome!");   // EMAIL: Welcome!
```

**Why it matters:** Callers depend on the interface (`Notification`), not the concrete
class. Adding a new notification type requires only a new class + one `case` in the factory.
No existing code changes.

### 7.3 Builder — Constructing Complex Objects Step by Step

Used when an object has many optional parameters or must be built incrementally:

```java
public class HttpRequest {
    private final String url;
    private final String method;
    private final Map<String, String> headers;
    private final String body;
    private final int timeoutMs;

    private HttpRequest(Builder builder) {
        this.url       = builder.url;
        this.method    = builder.method;
        this.headers   = Collections.unmodifiableMap(builder.headers);
        this.body      = builder.body;
        this.timeoutMs = builder.timeoutMs;
    }

    // Getters...

    public static class Builder {
        private final String url;           // required
        private String method = "GET";      // optional with default
        private Map<String, String> headers = new HashMap<>();
        private String body = null;
        private int timeoutMs = 30_000;

        public Builder(String url) {
            this.url = Objects.requireNonNull(url, "URL is required");
        }

        public Builder method(String method) {
            this.method = method;
            return this;   // return this for chaining
        }

        public Builder header(String name, String value) {
            this.headers.put(name, value);
            return this;
        }

        public Builder body(String body) {
            this.body = body;
            return this;
        }

        public Builder timeout(int ms) {
            this.timeoutMs = ms;
            return this;
        }

        public HttpRequest build() {
            // validate before building
            if ("POST".equals(method) && body == null) {
                throw new IllegalStateException("POST request requires a body");
            }
            return new HttpRequest(this);
        }
    }
}

// Usage — fluent, readable, no constructor argument confusion
HttpRequest request = new HttpRequest.Builder("https://api.example.com/users")
    .method("POST")
    .header("Content-Type", "application/json")
    .header("Authorization", "Bearer token123")
    .body("{\"name\":\"Alice\"}")
    .timeout(5000)
    .build();
```

**Why Builder over telescoping constructors?** With 6 parameters, you'd need many
constructor overloads or one constructor with unclear positional arguments. Builder
makes each parameter named and optional.

---

## 8. Structural Patterns

### 8.1 Decorator — Add Behavior Without Modifying the Class

Wraps an object to add new behavior dynamically without inheritance:

```java
// Component interface
public interface TextProcessor {
    String process(String text);
}

// Concrete component
public class PlainTextProcessor implements TextProcessor {
    @Override
    public String process(String text) { return text; }
}

// Base decorator
public abstract class TextDecorator implements TextProcessor {
    protected final TextProcessor wrapped;

    public TextDecorator(TextProcessor wrapped) {
        this.wrapped = wrapped;
    }
}

// Concrete decorators
public class TrimDecorator extends TextDecorator {
    public TrimDecorator(TextProcessor wrapped) { super(wrapped); }

    @Override
    public String process(String text) {
        return wrapped.process(text).trim();
    }
}

public class UpperCaseDecorator extends TextDecorator {
    public UpperCaseDecorator(TextProcessor wrapped) { super(wrapped); }

    @Override
    public String process(String text) {
        return wrapped.process(text).toUpperCase();
    }
}

public class CensorDecorator extends TextDecorator {
    public CensorDecorator(TextProcessor wrapped) { super(wrapped); }

    @Override
    public String process(String text) {
        return wrapped.process(text).replaceAll("bad", "***");
    }
}

// Stack decorators — order matters
TextProcessor processor = new UpperCaseDecorator(
                              new TrimDecorator(
                                  new CensorDecorator(
                                      new PlainTextProcessor())));

System.out.println(processor.process("  hello bad world  "));
// "  hello bad world  " → censor → "  hello *** world  " → trim → "hello *** world" → upper → "HELLO *** WORLD"
```

**Real-world:** Java's I/O streams are decorators!
`new BufferedReader(new InputStreamReader(new FileInputStream("file.txt")))`

### 8.2 Proxy — Controlled Access to Another Object

Provides a surrogate or placeholder to control access to an object:

```java
// Interface
public interface UserService {
    User findById(long id);
    void save(User user);
}

// Real implementation
public class UserServiceImpl implements UserService {
    @Override
    public User findById(long id) {
        return database.query(id);
    }
    @Override
    public void save(User user) { database.save(user); }
}

// Proxy — adds caching transparently
public class CachingUserServiceProxy implements UserService {
    private final UserService delegate;
    private final Map<Long, User> cache = new HashMap<>();

    public CachingUserServiceProxy(UserService delegate) {
        this.delegate = delegate;
    }

    @Override
    public User findById(long id) {
        return cache.computeIfAbsent(id, delegate::findById);  // cache miss → delegate
    }

    @Override
    public void save(User user) {
        delegate.save(user);
        cache.put(user.getId(), user);   // update cache
    }
}

// Caller uses the interface — unaware of proxy
UserService service = new CachingUserServiceProxy(new UserServiceImpl());
User user = service.findById(42);   // first call: hits database
User user2 = service.findById(42);  // second call: from cache
```

**Real-world:** Spring AOP uses dynamic proxies for `@Transactional`, `@Cacheable`.
Hibernate uses proxies for lazy-loading entity associations.

---

## 9. Behavioral Patterns

### 9.1 Observer — Notify Dependents of State Changes

Defines a one-to-many relationship: when one object (subject) changes state, all
dependents (observers) are notified automatically:

```java
// Observer interface
public interface StockObserver {
    void onPriceChange(String symbol, double newPrice);
}

// Subject
public class StockMarket {
    private final Map<String, Double> prices = new HashMap<>();
    private final List<StockObserver> observers = new ArrayList<>();

    public void subscribe(StockObserver observer) {
        observers.add(observer);
    }

    public void unsubscribe(StockObserver observer) {
        observers.remove(observer);
    }

    public void updatePrice(String symbol, double price) {
        prices.put(symbol, price);
        notifyObservers(symbol, price);
    }

    private void notifyObservers(String symbol, double price) {
        observers.forEach(obs -> obs.onPriceChange(symbol, price));
    }
}

// Concrete observers
StockMarket market = new StockMarket();

market.subscribe((symbol, price) ->
    System.out.println("Portfolio alert: " + symbol + " = " + price));

market.subscribe((symbol, price) -> {
    if (price > 200) System.out.println("SELL signal: " + symbol);
});

market.updatePrice("AAPL", 185.50);  // both observers notified
market.updatePrice("AAPL", 205.00);  // "SELL signal: AAPL"
```

**Real-world:** Event listeners in UI frameworks, Spring's `ApplicationEvent`, reactive
streams (`Publisher`/`Subscriber`).

### 9.2 Strategy — Interchangeable Algorithms

Defines a family of algorithms, encapsulates each one, and makes them interchangeable:

```java
// Strategy interface
public interface SortStrategy {
    void sort(int[] arr);
}

// Concrete strategies
public class BubbleSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] arr) { /* bubble sort */ }
}

public class QuickSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] arr) { /* quicksort */ }
}

// Context — uses a strategy
public class DataProcessor {
    private SortStrategy sortStrategy;

    public void setSortStrategy(SortStrategy strategy) {
        this.sortStrategy = strategy;
    }

    public void process(int[] data) {
        sortStrategy.sort(data);
        // further processing...
    }
}

DataProcessor processor = new DataProcessor();

// Switch strategy at runtime based on data size
if (data.length < 100) {
    processor.setSortStrategy(new BubbleSortStrategy());
} else {
    processor.setSortStrategy(new QuickSortStrategy());
}
processor.process(data);
```

**With lambdas (Java 8+), simple strategies don't need classes:**
```java
SortStrategy ascending  = arr -> Arrays.sort(arr);
SortStrategy descending = arr -> { Arrays.sort(arr);
                                    ArrayUtils.reverse(arr); };
processor.setSortStrategy(ascending);
```

### 9.3 Template Method — Define a Skeleton, Let Subclasses Fill In Steps

```java
// Abstract class defines the algorithm skeleton
public abstract class DataMigration {

    // Template method — the algorithm skeleton (final prevents override)
    public final void migrate() {
        connect();
        List<Record> data = extract();
        List<Record> transformed = transform(data);
        load(transformed);
        disconnect();
    }

    // Fixed steps
    private void connect()    { System.out.println("Connecting to source"); }
    private void disconnect() { System.out.println("Disconnecting"); }

    // Abstract steps — subclasses provide implementation
    protected abstract List<Record> extract();
    protected abstract List<Record> transform(List<Record> data);
    protected abstract void load(List<Record> data);
}

public class CsvToDbMigration extends DataMigration {
    @Override
    protected List<Record> extract() { return readFromCsv(); }

    @Override
    protected List<Record> transform(List<Record> data) {
        return data.stream().map(this::cleanAndValidate).collect(toList());
    }

    @Override
    protected void load(List<Record> data) { insertToDatabase(data); }
}
```

**Real-world:** `HttpServlet` (`service()` calls `doGet()`/`doPost()`), JUnit lifecycle
(`@BeforeEach`, `@Test`, `@AfterEach`).

---

## PART F: SOLID PRINCIPLES & BEST PRACTICES

---

## 10. SOLID Principles

SOLID is an acronym for five object-oriented design principles that produce maintainable,
extensible, and testable code.

### S — Single Responsibility Principle (SRP)

> A class should have only one reason to change.

```java
// VIOLATION — UserService does too much
public class UserService {
    public User findUser(long id) { /* DB query */ }
    public void sendWelcomeEmail(User user) { /* email logic */ }  // wrong class!
    public String generateReport(List<User> users) { /* report */ } // wrong class!
}

// CORRECT — each class has one responsibility
public class UserRepository  { public User findById(long id) { /* DB */ } }
public class EmailService     { public void sendWelcome(User u) { /* email */ } }
public class UserReportService{ public String generate(List<User> u) { /* report */ } }
```

### O — Open/Closed Principle (OCP)

> Open for extension, closed for modification.

```java
// VIOLATION — adding a new shape requires modifying AreaCalculator
public class AreaCalculator {
    public double calculate(Object shape) {
        if (shape instanceof Circle c)    return Math.PI * c.r * c.r;
        if (shape instanceof Rectangle r) return r.w * r.h;
        // adding Triangle requires modifying THIS class — violates OCP
    }
}

// CORRECT — add new shapes without touching existing code
public interface Shape { double area(); }
public class Circle    implements Shape { public double area() { return Math.PI*r*r; } }
public class Rectangle implements Shape { public double area() { return w*h; } }
public class Triangle  implements Shape { public double area() { return 0.5*b*h; } }

public class AreaCalculator {
    public double calculate(Shape shape) { return shape.area(); }  // never needs to change
}
```

### L — Liskov Substitution Principle (LSP)

> Subclasses must be substitutable for their base classes without altering correctness.

```java
// VIOLATION — Square extends Rectangle but violates the contract
public class Rectangle {
    protected int width, height;
    public void setWidth(int w)  { this.width  = w; }
    public void setHeight(int h) { this.height = h; }
    public int area() { return width * height; }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(int w)  { this.width = this.height = w; } // breaks Rectangle contract
    @Override
    public void setHeight(int h) { this.width = this.height = h; } // breaks Rectangle contract
}

// Code that worked for Rectangle breaks for Square:
Rectangle r = new Square();
r.setWidth(5);   // also sets height to 5
r.setHeight(10); // also sets width to 10
System.out.println(r.area()); // 100, expected 50 — LSP violated!

// CORRECT — don't force inheritance where LSP cannot be satisfied
// Use composition or separate interfaces instead
```

### I — Interface Segregation Principle (ISP)

> Clients should not be forced to depend on interfaces they do not use.

```java
// VIOLATION — fat interface forces Robot to implement irrelevant methods
public interface Worker {
    void work();
    void eat();    // robots don't eat!
    void sleep();  // robots don't sleep!
}

public class Robot implements Worker {
    public void work()  { /* work */ }
    public void eat()   { throw new UnsupportedOperationException(); }  // forced, useless
    public void sleep() { throw new UnsupportedOperationException(); }  // forced, useless
}

// CORRECT — split into focused interfaces
public interface Workable { void work(); }
public interface Eatable  { void eat(); }
public interface Sleepable{ void sleep(); }

public class Human implements Workable, Eatable, Sleepable { /* implements all */ }
public class Robot implements Workable { /* only implements what it needs */ }
```

### D — Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

```java
// VIOLATION — UserService directly depends on MySqlUserRepository
public class UserService {
    private MySqlUserRepository repository = new MySqlUserRepository(); // tightly coupled!

    public User findUser(long id) { return repository.findById(id); }
}
// Cannot test without a MySQL database; cannot switch to MongoDB without modifying UserService

// CORRECT — depend on abstraction
public interface UserRepository {
    User findById(long id);
}

public class UserService {
    private final UserRepository repository;  // depends on interface

    public UserService(UserRepository repository) {  // injected — DIP + DI
        this.repository = repository;
    }
}

// Now you can inject any implementation:
UserService service = new UserService(new MySqlUserRepository());
UserService testService = new UserService(new InMemoryUserRepository()); // for tests!
```

---

## 11. Clean Code Best Practices

### Naming

```java
// BAD — unclear names
int d;         // what is d? days? data?
List<Object> l = new ArrayList<>();
void proc(List l) {}

// GOOD — names that reveal intent
int elapsedDaysInSprint;
List<Employee> activeEmployees = new ArrayList<>();
void processPayroll(List<Employee> employees) {}
```

### Methods

```java
// BAD — method does too many things
public void handleUserRegistration(String name, String email, String password) {
    // validate input
    // hash password
    // save to DB
    // send welcome email
    // log the event
}

// GOOD — small, focused methods
public void registerUser(RegistrationRequest request) {
    validateRequest(request);
    User user = createUser(request);
    userRepository.save(user);
    emailService.sendWelcome(user);
    auditLog.record("USER_REGISTERED", user.getId());
}
```

### Immutability

```java
// Prefer immutable objects — thread-safe, easier to reason about
public final class Money {
    private final BigDecimal amount;
    private final Currency currency;

    public Money(BigDecimal amount, Currency currency) {
        this.amount   = Objects.requireNonNull(amount);
        this.currency = Objects.requireNonNull(currency);
    }

    // Returns new object instead of modifying this
    public Money add(Money other) {
        if (!this.currency.equals(other.currency))
            throw new IllegalArgumentException("Currency mismatch");
        return new Money(this.amount.add(other.amount), this.currency);
    }

    // No setters — object cannot change after construction
}
```

### Null Safety

```java
// BAD — returning null forces callers to remember to check
public Employee findEmployee(long id) {
    // might return null
}

// GOOD — use Optional to make absence explicit in the API
public Optional<Employee> findEmployee(long id) {
    Employee emp = database.query(id);
    return Optional.ofNullable(emp);
}

// BAD — accepting null without checking
public void process(Employee emp) {
    emp.getSalary();  // NullPointerException if emp is null
}

// GOOD — validate at the boundary
public void process(Employee emp) {
    Objects.requireNonNull(emp, "employee must not be null");
    // ... now safe to use emp
}
```

### Defensive Copying

```java
// BAD — internal state exposed and mutable
public class Department {
    private List<Employee> employees;

    public List<Employee> getEmployees() {
        return employees;  // caller can mutate the internal list!
    }
}

// GOOD — defensive copy on return
public List<Employee> getEmployees() {
    return Collections.unmodifiableList(employees);  // or new ArrayList<>(employees)
}
```

---

## 12. Common Mistakes in This Phase

| Mistake                                    | Problem                                             | Fix                                               |
|--------------------------------------------|-----------------------------------------------------|---------------------------------------------------|
| Not declaring `serialVersionUID`           | Class changes cause deserialization failures        | Always declare explicitly                         |
| Serializing sensitive fields               | Passwords, tokens written to disk/network           | Mark with `transient`                             |
| Using Java serialization for external data | Security (RCE), cross-language issues               | Use JSON or Protobuf                              |
| Reflection without caching Method/Field    | Performance degradation — reflective lookup is slow | Cache Method/Field objects after first lookup     |
| `setAccessible(true)` in app code          | Breaks encapsulation, fragile                       | Only use in frameworks/tools                      |
| Annotation without `RUNTIME` retention    | Not visible via reflection at runtime               | Add `@Retention(RetentionPolicy.RUNTIME)`         |
| Buffered I/O omitted                       | Extremely slow — one system call per character      | Always wrap in `BufferedReader`/`BufferedWriter`  |
| Using `File` API instead of `Path`         | Limited error info, poor symlink support            | Use `java.nio.file.Path` and `Files` utilities    |
| Singleton via `static` field (no volatile) | Partially-constructed instance in multithreading    | Add `volatile` or use enum singleton              |

---

## 13. Common Interview Questions

**Q1: What is reflection and what are its use cases?**
> Reflection is the ability to inspect and manipulate Java classes, methods, and fields
> at runtime. Use cases: dependency injection frameworks (Spring), ORM mapping (Hibernate),
> test runners (JUnit), serialization frameworks (Jackson), and dynamic proxies.

**Q2: What is the difference between `getFields()` and `getDeclaredFields()`?**
> `getFields()` returns only `public` fields from the class AND its superclasses.
> `getDeclaredFields()` returns ALL fields (public, protected, private) declared in
> THIS class only, excluding superclass fields.

**Q3: What is `serialVersionUID` and why is it important?**
> It is a version identifier for a serialized class. If the class changes and the UID
> doesn't match the serialized data, `InvalidClassException` is thrown on deserialization.
> Always declare it explicitly to control versioning rather than having the JVM generate
> it automatically from class structure.

**Q4: What is the difference between `transient` and `static` with respect to serialization?**
> `transient` fields are explicitly excluded from serialization — they exist per instance
> but are not saved. `static` fields belong to the class, not instances, and are never
> serialized (serialization saves instance state). After deserialization, `transient`
> fields get their default values; `static` fields retain whatever value the class has.

**Q5: Explain the SOLID principles.**
> S: Single Responsibility — one class, one reason to change.
> O: Open/Closed — extend without modifying existing code.
> L: Liskov Substitution — subclasses must be substitutable for their parent.
> I: Interface Segregation — small, focused interfaces, not one large one.
> D: Dependency Inversion — depend on abstractions, not concrete implementations.

---

## 14. Tricky Interview Questions

**Q: Can you serialize a class that has a non-serializable superclass?**
> Yes, if the non-serializable superclass has a no-arg constructor. During deserialization,
> the JVM calls the no-arg constructor of the first non-serializable superclass to initialize
> the "non-serialized" portion of the object. If that superclass has no no-arg constructor,
> deserialization throws `InvalidClassException`.

**Q: What happens when you call `Class.forName()` vs using `.class` literal?**
> Both return the `Class` object, but with a key difference: `Class.forName()` also
> **initializes** the class (runs static blocks) if it wasn't already initialized.
> The `.class` literal does NOT trigger initialization — it only loads the class.
> This matters for classes that rely on static initialization (JDBC driver registration:
> `Class.forName("com.mysql.Driver")` triggers the static block that registers the driver).

**Q: Is the Builder pattern the same as a constructor with many parameters?**
> No. Constructors with many parameters are unreadable (what does the 5th `boolean`
> argument mean?), force you to pass all values, and cannot enforce valid combinations.
> Builder makes each parameter named, optional (with defaults), allows validation before
> object creation, and can enforce constraints across parameters (e.g., POST requires body).

**Q: Can two annotations of the same type appear on one element?**
> Not by default. To allow repetition, the annotation must be marked `@Repeatable` with
> a container annotation. For example:
> ```java
> @Repeatable(Schedules.class)
> @interface Schedule { String day(); }
> @interface Schedules { Schedule[] value(); }
>
> @Schedule(day = "Monday")
> @Schedule(day = "Friday")
> public void runReport() { }
> ```

---

## 15. Small Coding Exercises

1. **Reflection inspector:** Write a method `inspect(Object obj)` that uses reflection
   to print all field names, types, and current values of any object passed to it
   (including private fields). Test with an `Employee` object.

2. **Annotation-driven validator:** Create a `@Range(min, max)` annotation for numeric
   fields and a `validate(Object obj)` method that uses reflection to check all
   `@Range`-annotated fields fall within their declared range.

3. **Serialization round-trip:** Create a `GameState` class with `Serializable`,
   a `serialVersionUID`, several fields, one `transient` field (current session token),
   and one `static` field (game version). Serialize it, then deserialize it and
   verify which fields survived.

4. **Builder pattern:** Implement a `QueryBuilder` that builds SQL SELECT statements:
   ```
   QueryBuilder.from("employees")
       .select("name", "salary")
       .where("department = 'Engineering'")
       .orderBy("salary DESC")
       .limit(10)
       .build()
   // → "SELECT name, salary FROM employees WHERE department = 'Engineering' ORDER BY salary DESC LIMIT 10"
   ```

5. **Observer pattern:** Build a simple event system:
   - `EventBus` with `subscribe(String event, Consumer<Object> handler)` and `publish(String event, Object data)`
   - Multiple handlers for the same event
   - Test with USER_LOGIN and ORDER_PLACED events

6. **Strategy pattern:** Implement a `TextCompressor` with three strategies:
   - `NoCompressionStrategy` (returns text as-is)
   - `RleCompressionStrategy` (run-length encoding: `"AAABBC"` → `"3A2B1C"`)
   - `CharCountStrategy` (returns character frequency map as string)
   Switch strategies at runtime.

7. **SOLID refactoring:** Take this violation and refactor it to follow all 5 SOLID principles:
   ```java
   public class OrderProcessor {
       public void process(Order order) {
           // validate order
           if (order.getItems().isEmpty()) throw new RuntimeException("Empty order");
           // calculate total
           double total = order.getItems().stream().mapToDouble(Item::getPrice).sum();
           // save to MySQL
           try (Connection c = DriverManager.getConnection("jdbc:mysql://...")) {
               // insert order
           } catch (SQLException e) { e.printStackTrace(); }
           // send email
           new GmailClient().sendEmail(order.getCustomerEmail(), "Order confirmed: " + total);
       }
   }
   ```

---

## 16. Summary and Revision Points

| Concept                        | Key Point                                                                            |
|--------------------------------|--------------------------------------------------------------------------------------|
| Reflection                     | Inspect/invoke class members at runtime; foundation of all Java frameworks           |
| `getDeclaredX()` vs `getX()`   | Declared: this class only, all access. Get: public, includes inherited               |
| `setAccessible(true)`          | Bypasses access control — use only in frameworks, never in application code          |
| `@Retention(RUNTIME)`          | Required for annotation to be readable via reflection at runtime                     |
| `@Target`                      | Restricts where annotation can be placed (TYPE, FIELD, METHOD, etc.)                 |
| `serialVersionUID`             | Version ID; explicit declaration prevents uncontrolled deserialization failures      |
| `transient`                    | Excludes instance field from serialization; gets default value on deserialization    |
| Static and serialization       | Static fields never serialized — they belong to the class, not the instance          |
| Java serialization vs JSON     | Java serialization: binary, Java-only, security risks; JSON: text, universal, safe   |
| `Path` and `Files`             | Modern NIO.2 API; prefer over legacy `File`; rich error info, symlink support        |
| `BufferedReader/Writer`        | Always buffer I/O — reduces system calls from one-per-byte to one-per-buffer         |
| Singleton (volatile + DCL)     | Double-checked locking needs `volatile` for safe publication in multithreading       |
| Enum singleton                 | Best singleton — thread-safe, serialization-safe, reflection-safe                    |
| Factory Method                 | Create objects via interface; swap implementations without changing callers           |
| Builder                        | Named, optional parameters; validation before build; immutable result                |
| Decorator                      | Add behavior by wrapping — Java I/O is the canonical example                         |
| Proxy                          | Controlled access — used by Spring AOP for @Transactional, @Cacheable                |
| Observer                       | One-to-many notification — event systems, reactive programming                       |
| Strategy                       | Interchangeable algorithms; lambda-friendly in Java 8+                               |
| SRP                            | One class = one responsibility = one reason to change                                |
| OCP                            | Extend via new classes/methods — don't modify existing code                          |
| LSP                            | Subclass must not break parent class contracts                                       |
| ISP                            | Many small interfaces > one large interface                                          |
| DIP                            | Depend on interfaces, not concrete classes — enables testing and flexibility          |

---

## Congratulations — You Have Completed the Core Java Roadmap!

You have now covered the complete Core Java learning journey from fundamentals to
advanced, interview-level topics:

| Phase | Topic |
|-------|-------|
| 1  | Java Introduction, JDK/JRE/JVM, Program Lifecycle |
| 2  | Data Types, Variables, Type Casting, Operators |
| 3  | Control Statements — if, switch, loops |
| 4  | Methods, Pass by Value, Overloading, Recursion |
| 5  | Arrays and Strings — Memory, Immutability, Performance |
| 6  | OOP — Classes, Objects, Constructors, Encapsulation |
| 7  | Inheritance, Polymorphism, Abstraction |
| 8  | static, final, Object class, Wrapper Classes, Enums |
| 9  | Exception Handling |
| 10 | Generics |
| 11 | Collections Framework |
| 12 | Java 8 — Lambdas, Streams, Functional Programming |
| 13 | Multithreading and Concurrency |
| 14 | JVM Architecture, Class Loading, Garbage Collection |
| 15 | Reflection, Annotations, Serialization, I/O, Design Patterns, Best Practices |

### What to Do Next

1. **Solve coding problems** using Java on LeetCode/HackerRank — apply collections,
   streams, and algorithms together
2. **Build a small project** — a REST API with Spring Boot applies nearly everything
   in this roadmap
3. **Review phases where exercises were challenging** — go back and solidify weak areas
4. **Practice interview explanations aloud** — being able to explain JVM internals,
   HashMap, and thread safety verbally is the real test

The knowledge is yours. Now build with it.
