# Java Exceptions — Checked vs Unchecked Reviewer

> Personal reviewer for ING Philippines interview preparation.
> Covers: exception hierarchy, checked vs unchecked rules, common exceptions, Spring Boot handling, `@Transactional` rollback, custom exceptions, and interview Q&A.

---

## Table of Contents

1. [The Exception Hierarchy](#1-the-exception-hierarchy)
2. [Checked vs Unchecked — The Core Rules](#2-checked-vs-unchecked--the-core-rules)
3. [Unchecked Exceptions (RuntimeException)](#3-unchecked-exceptions-runtimeexception)
4. [Checked Exceptions](#4-checked-exceptions)
5. [Errors — Do Not Catch](#5-errors--do-not-catch)
6. [Spring & JPA Exceptions](#6-spring--jpa-exceptions)
7. [Exception Handling in Spring Boot](#7-exception-handling-in-spring-boot)
8. [@Transactional Rollback Rules](#8-transactional-rollback-rules)
9. [Custom Exceptions — Best Practice Pattern](#9-custom-exceptions--best-practice-pattern)
10. [try-with-resources](#10-try-with-resources)
11. [Common Mistakes & Pitfalls](#11-common-mistakes--pitfalls)
12. [Interview Q&A](#12-interview-qa)
13. [Quick-Reference Cheat Sheet](#13-quick-reference-cheat-sheet)

---

## 1. The Exception Hierarchy

```
Throwable                          ← root of all exceptions
├── Error                          ← JVM-level, do NOT catch
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   ├── NoClassDefFoundError
│   └── AssertionError
│
└── Exception                      ← base of all catchable exceptions
    │
    ├── IOException                ← CHECKED
    │   ├── FileNotFoundException
    │   └── SocketException
    ├── SQLException               ← CHECKED
    ├── ClassNotFoundException     ← CHECKED
    ├── InterruptedException       ← CHECKED
    │
    └── RuntimeException           ← UNCHECKED (no compile-time enforcement)
        ├── NullPointerException
        ├── IllegalArgumentException
        ├── IllegalStateException
        ├── IndexOutOfBoundsException
        │   └── ArrayIndexOutOfBoundsException
        ├── ClassCastException
        ├── ArithmeticException
        ├── UnsupportedOperationException
        ├── ConcurrentModificationException
        ├── NumberFormatException
        └── (Spring subclasses...)
            ├── DataAccessException
            ├── EntityNotFoundException
            └── HttpClientErrorException
```

**Memory rule:**
- `RuntimeException` and its subclasses → **unchecked**
- Everything else under `Exception` → **checked**
- `Error` subclasses → **neither** (don't catch them)

---

## 2. Checked vs Unchecked — The Core Rules

| Feature | Checked | Unchecked |
|---|---|---|
| Base class | `Exception` (not RuntimeException) | `RuntimeException` |
| Compiler enforces? | **Yes** — must declare or catch | **No** — optional |
| Must use `throws`? | Yes, if not caught | No |
| `@Transactional` auto-rollback? | **No** — must use `rollbackFor` | **Yes** — automatic |
| Typical cause | External resource failure (IO, DB, network) | Programming error or invalid state |
| Examples | `IOException`, `SQLException`, `InterruptedException` | `NullPointerException`, `IllegalArgumentException` |

### Checked exception — compiler enforces handling

```java
// OPTION 1: declare with throws — let the caller deal with it
public void readFile(String path) throws IOException {
    BufferedReader br = new BufferedReader(new FileReader(path));
    br.readLine();
}

// OPTION 2: catch it yourself
public void readFile(String path) {
    try {
        BufferedReader br = new BufferedReader(new FileReader(path));
        br.readLine();
    } catch (IOException e) {
        log.error("Failed to read file: {}", path, e);
        throw new ServiceException("File read failed", e);
    }
}
```

### Unchecked exception — compiler stays silent, you choose whether to catch

```java
// No throws declaration needed — compiles fine
public Product getById(Long id) {
    return repo.findById(id)
        .orElseThrow(() -> new RuntimeException("Not found: " + id));
}

// But you can still catch unchecked exceptions when needed
public int divide(int a, int b) {
    if (b == 0) {
        throw new ArithmeticException("Cannot divide by zero");
    }
    return a / b;
}
```

---

## 3. Unchecked Exceptions (RuntimeException)

### NullPointerException

**Cause:** Accessing a method or field on a `null` reference.

```java
// Triggers NPE
String s = null;
s.length();        // NullPointerException
s.toUpperCase();   // NullPointerException

// Java 17 improved NPE messages — tells you exactly what was null:
// Cannot invoke "String.length()" because "s" is null

// Prevention strategies:
// 1. Optional
Optional.ofNullable(product)
    .map(Product::getName)
    .orElse("Unknown");

// 2. Objects.requireNonNull — fail fast with a clear message
public void process(Product p) {
    Objects.requireNonNull(p, "product must not be null");
    Objects.requireNonNull(p.getName(), "product name must not be null");
}

// 3. @NotNull / @NonNull annotations (Lombok or Jakarta)
public void save(@NotNull Product product) { ... }
```

---

### IllegalArgumentException

**Cause:** A method receives an invalid argument.

```java
// Manually thrown for validation
public void setPrice(double price) {
    if (price < 0) {
        throw new IllegalArgumentException("Price cannot be negative: " + price);
    }
    this.price = price;
}

// Spring's Assert utility — same effect, cleaner code
Assert.notNull(userId, "userId must not be null");
Assert.isTrue(amount > 0, "amount must be positive");
Assert.hasText(name, "name must not be blank");

// Common in service layer input validation
public Order createOrder(OrderRequest req) {
    if (req.getItems() == null || req.getItems().isEmpty()) {
        throw new IllegalArgumentException("Order must contain at least one item");
    }
    return orderRepo.save(new Order(req));
}
```

---

### IllegalStateException

**Cause:** Object is not in a valid state for the requested operation.

```java
// Built-in example — Iterator
Iterator<String> it = list.iterator();
it.remove(); // IllegalStateException — must call next() first

// Spring example — MANDATORY propagation
@Transactional(propagation = Propagation.MANDATORY)
public void criticalWrite() {
    // throws IllegalTransactionStateException (subclass) if no active tx
}

// Custom state guard
public void ship(Order order) {
    if (order.getStatus() != OrderStatus.PAID) {
        throw new IllegalStateException(
            "Order cannot be shipped in status: " + order.getStatus());
    }
    order.setStatus(OrderStatus.SHIPPED);
}
```

---

### IndexOutOfBoundsException

**Cause:** Index outside valid range of a list, array, or string.

```java
// List
List<String> list = List.of("a", "b");
list.get(5);        // IndexOutOfBoundsException: Index 5 out of bounds for length 2

// Array
int[] arr = new int[3];
arr[5] = 1;         // ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 3

// String
"hello".charAt(10); // StringIndexOutOfBoundsException: Range [10, 11) out of bounds for length 5

// Prevention
if (index >= 0 && index < list.size()) {
    return list.get(index);
}
return null;
```

---

### ClassCastException

**Cause:** Invalid type cast between incompatible types at runtime.

```java
Object obj = "hello";
Integer n = (Integer) obj; // ClassCastException: class String cannot be cast to Integer

// Prevention — instanceof check before casting
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.toUpperCase());
}

// Java 16 pattern matching — cleaner
if (obj instanceof String s) {
    System.out.println(s.toUpperCase());  // s is already typed
}
```

---

### ArithmeticException

**Cause:** Arithmetic error, most commonly divide by zero.

```java
int result = 10 / 0;      // ArithmeticException: / by zero

// Note: double/float division does NOT throw — returns Infinity
double d = 10.0 / 0.0;   // Infinity (no exception)
double nan = 0.0 / 0.0;  // NaN (no exception)

// Prevention
if (divisor != 0) {
    result = numerator / divisor;
}

// For financial calculations, use BigDecimal with explicit scale
BigDecimal result = new BigDecimal("10.00")
    .divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP); // = 3.33
```

---

### UnsupportedOperationException

**Cause:** Calling a mutating method on an immutable collection or unimplemented method.

```java
// List.of() / Map.of() — immutable, throws on mutation
List<String> immutable = List.of("a", "b");
immutable.add("c");    // UnsupportedOperationException

// Stream.toList() (Java 16+) — also unmodifiable
List<String> result = stream.filter(...).toList();
result.add("x");       // UnsupportedOperationException

// Collections.unmodifiableList
List<String> wrapped = Collections.unmodifiableList(mutableList);
wrapped.remove(0);     // UnsupportedOperationException

// Stub pattern — explicitly mark unimplemented methods
@Override
public void delete(Long id) {
    throw new UnsupportedOperationException("Delete not supported for archived records");
}
```

---

### ConcurrentModificationException

**Cause:** A collection is structurally modified while being iterated.

```java
// WRONG — throws ConcurrentModificationException
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("b")) {
        list.remove(s); // modifying while iterating!
    }
}

// FIX 1 — use Iterator.remove()
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) {
        it.remove(); // safe
    }
}

// FIX 2 — removeIf (Java 8+, cleanest)
list.removeIf(s -> s.equals("b"));

// FIX 3 — filter to a new list
List<String> filtered = list.stream()
    .filter(s -> !s.equals("b"))
    .collect(Collectors.toList());

// FIX 4 — thread-safe collection for concurrent access
List<String> safe = new CopyOnWriteArrayList<>(list);
for (String s : safe) {
    safe.remove(s); // no exception — iterates a snapshot
}
```

---

### NumberFormatException

**Cause:** String cannot be parsed to a numeric type.

```java
Integer.parseInt("abc");     // NumberFormatException
Double.parseDouble("12.x");  // NumberFormatException
Integer.parseInt("12.5");    // NumberFormatException (not an integer)

// Prevention — wrap in try-catch
try {
    int n = Integer.parseInt(input);
    process(n);
} catch (NumberFormatException e) {
    log.warn("Invalid number input: {}", input);
    return ResponseEntity.badRequest().body("Invalid number format");
}

// In Spring controllers — use @PathVariable with type
@GetMapping("/products/{id}")
public Product getById(@PathVariable Long id) {
    // Spring auto-converts and throws MethodArgumentTypeMismatchException
    // if id is not a valid Long — handle in @ControllerAdvice
    return service.getById(id);
}
```

---

### StackOverflowError

**Cause:** Infinite recursion exhausts the call stack. Also caused by circular Lombok `@Data` on JPA entities.

```java
// Missing base case in recursion
public int factorial(int n) {
    return n * factorial(n - 1); // never stops! StackOverflowError
}

// Fixed
public int factorial(int n) {
    if (n <= 1) return 1;        // base case
    return n * factorial(n - 1);
}

// Very common with Lombok @Data + JPA bidirectional relationships
@Entity
@Data   // generates toString() that calls customer.toString()
public class Order {
    @ManyToOne
    private Customer customer; // Customer has @Data too, calls order.toString()
    // → infinite loop → StackOverflowError
}

// Fix: exclude the circular reference from toString
@Entity
@Data
@ToString(exclude = "customer")  // break the cycle
public class Order {
    @ManyToOne
    private Customer customer;
}
```

---

## 4. Checked Exceptions

### IOException

**Cause:** General I/O failure — file, stream, socket, or network.

```java
// Must declare throws or catch
public String readFile(String path) throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader(path))) {
        return br.lines().collect(Collectors.joining("\n"));
    }
}

// With @Transactional — does NOT auto-rollback by default
@Transactional
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("network failed"); // COMMITS — no rollback!
}

// Fix: specify rollbackFor
@Transactional(rollbackFor = IOException.class)
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("network failed"); // NOW rolls back
}
```

---

### FileNotFoundException

**Cause:** Subclass of `IOException` — the specified file path does not exist.

```java
try {
    FileReader fr = new FileReader("/missing/file.txt");
} catch (FileNotFoundException e) {
    log.error("Config file missing: {}", e.getMessage());
    throw new ServiceException("Required config file not found", e);
}

// Modern approach — use Files API (Java 7+)
Path path = Paths.get("/some/file.txt");
if (Files.exists(path)) {
    String content = Files.readString(path); // throws IOException
}
```

---

### SQLException

**Cause:** Low-level JDBC database error. Rarely seen directly in Spring — Spring wraps it in `DataAccessException`.

```java
// Raw JDBC (rarely used in Spring):
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setLong(1, id);
    ps.executeUpdate();
} catch (SQLException e) {
    // Spring's JdbcTemplate wraps this automatically
    throw new DataAccessException("DB operation failed", e);
}

// In Spring Boot — you catch DataAccessException, not SQLException
try {
    repo.save(product);
} catch (DuplicateKeyException e) { // subclass of DataAccessException
    throw new ConflictException("Product SKU already exists");
}
```

---

### InterruptedException

**Cause:** Thread is interrupted while sleeping or waiting.

```java
// Must handle — compiler enforces
public void waitForResult() throws InterruptedException {
    Thread.sleep(1000);
}

// Best practice — always restore the interrupt flag
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // IMPORTANT: restore the flag
    log.warn("Thread was interrupted");
    return;
}

// WRONG — swallowing silently loses the interrupt signal
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    // empty catch — antipattern! other code won't know thread was interrupted
}
```

---

### ClassNotFoundException

**Cause:** `Class.forName()` cannot find the class on the classpath at runtime.

```java
// Reflection-based loading
try {
    Class<?> clazz = Class.forName("com.example.plugin.MyPlugin");
    Object instance = clazz.getDeclaredConstructor().newInstance();
} catch (ClassNotFoundException e) {
    log.error("Plugin class not found: {}", e.getMessage());
}

// Old-style JDBC driver loading (pre-Spring)
try {
    Class.forName("oracle.jdbc.OracleDriver"); // needs ojdbc jar on classpath
} catch (ClassNotFoundException e) {
    throw new IllegalStateException("Oracle JDBC driver not on classpath", e);
}
```

---

## 5. Errors — Do Not Catch

Errors signal JVM-level conditions that generally cannot be recovered from. Spring rolls back `@Transactional` on `Error` just like `RuntimeException`.

```java
// OutOfMemoryError — heap exhausted
// Causes: memory leaks, too-large collections, improper caching
// Fix: increase -Xmx, use profiler (VisualVM, JProfiler), fix leaks

// StackOverflowError — infinite recursion
// Causes: missing base case, circular Lombok toString on @Entity classes
// Fix: add base case, use @ToString(exclude = "...")

// NoClassDefFoundError — class existed at compile time, missing at runtime
// Causes: missing jar in runtime classpath, shading/packaging issue
// Fix: check pom.xml runtime scope dependencies

// AssertionError — assert statement failed
// Note: assertions are DISABLED in production JVMs by default
// Enable with: java -ea MyApp

// Rule: never catch Error in business code
try {
    process();
} catch (Error e) {  // DO NOT DO THIS
    // you can't meaningfully recover — just let it propagate
}
```

---

## 6. Spring & JPA Exceptions

### DataAccessException and its subclasses

Spring wraps all `SQLException` into `DataAccessException` (unchecked), so you don't have to deal with checked `SQLException` in service code.

```java
// DataAccessException hierarchy (all unchecked):
DataAccessException
├── DuplicateKeyException          ← unique constraint violation
├── DataIntegrityViolationException ← FK, NOT NULL, check constraint
├── EmptyResultDataAccessException  ← query returned 0 rows (getForObject etc.)
├── CannotGetJdbcConnectionException ← cannot connect to DB
├── QueryTimeoutException           ← query exceeded timeout
└── TransientDataAccessException    ← may succeed on retry

// Usage in service layer
try {
    repo.save(product);
} catch (DuplicateKeyException e) {
    throw new ConflictException("Product SKU already exists");
} catch (DataIntegrityViolationException e) {
    throw new BadRequestException("Invalid reference: " + e.getMessage());
}
```

---

### EntityNotFoundException

```java
// Thrown by EntityManager.getReference() when entity doesn't exist
// Also used by convention in service layers

public Product getById(Long id) {
    return repo.findById(id)
        .orElseThrow(() -> new EntityNotFoundException(
            "Product not found with id: " + id));
}

// Map to HTTP 404 in @ControllerAdvice
@ExceptionHandler(EntityNotFoundException.class)
@ResponseStatus(HttpStatus.NOT_FOUND)
public ErrorResponse handleNotFound(EntityNotFoundException e) {
    return new ErrorResponse("NOT_FOUND", e.getMessage());
}
```

---

### MethodArgumentNotValidException

```java
// Thrown when @Valid fails on @RequestBody
@PostMapping
public ResponseEntity<Product> create(@RequestBody @Valid ProductRequest req) {
    // if req.name is @NotBlank but blank → MethodArgumentNotValidException
    return ResponseEntity.status(HttpStatus.CREATED).body(service.create(req));
}

// ProductRequest DTO with validation annotations
public record ProductRequest(
    @NotBlank(message = "Name is required") String name,
    @NotNull(message = "Category is required") String category,
    @Positive(message = "Price must be positive") Double price
) {}

// Handle in @ControllerAdvice
@ExceptionHandler(MethodArgumentNotValidException.class)
@ResponseStatus(HttpStatus.BAD_REQUEST)
public Map<String, String> handleValidation(MethodArgumentNotValidException e) {
    Map<String, String> errors = new LinkedHashMap<>();
    e.getBindingResult().getFieldErrors()
        .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
    return errors;
    // Response: {"name": "Name is required", "price": "Price must be positive"}
}
```

---

### HttpClientErrorException / HttpServerErrorException

```java
// Thrown by RestTemplate on 4xx / 5xx responses

// 4xx — client error
try {
    ResponseEntity<Product> resp = restTemplate.getForEntity(url, Product.class);
} catch (HttpClientErrorException e) {
    if (e.getStatusCode() == HttpStatus.NOT_FOUND) {
        return Optional.empty();
    }
    if (e.getStatusCode() == HttpStatus.UNAUTHORIZED) {
        throw new SecurityException("Auth token invalid or expired");
    }
    throw new ServiceException("Client error: " + e.getStatusCode(), e);
}

// 5xx — server error (combine with Circuit Breaker)
try {
    restTemplate.postForEntity(url, req, Response.class);
} catch (HttpServerErrorException e) {
    log.error("Remote server error: {} - {}", e.getStatusCode(), e.getResponseBodyAsString());
    throw new ServiceUnavailableException("Payment service unavailable");
}
```

---

### TransactionSystemException

```java
// Thrown when the transaction infrastructure itself fails
// Common cause: @Valid constraint violation surfaces at Hibernate flush time

@Transactional
public Product save(@Valid Product p) {
    return repo.save(p);
    // Hibernate flushes at commit — if @NotNull violated → ConstraintViolationException
    // wrapped in TransactionSystemException
}

// Handle in @ControllerAdvice
@ExceptionHandler(TransactionSystemException.class)
public ResponseEntity<?> handle(TransactionSystemException e) {
    Throwable cause = e.getRootCause();
    if (cause instanceof ConstraintViolationException cve) {
        Map<String, String> errors = cve.getConstraintViolations().stream()
            .collect(Collectors.toMap(
                v -> v.getPropertyPath().toString(),
                v -> v.getMessage()
            ));
        return ResponseEntity.badRequest().body(errors);
    }
    return ResponseEntity.internalServerError().body("Transaction failed");
}
```

---

## 7. Exception Handling in Spring Boot

### try-catch basics

```java
// Single exception
try {
    process();
} catch (EntityNotFoundException e) {
    log.warn("Entity not found: {}", e.getMessage());
    throw e; // rethrow
} finally {
    cleanup(); // always runs
}

// Multi-catch (Java 7+)
try {
    process();
} catch (IOException | SQLException e) {
    log.error("IO or DB error", e);
    throw new ServiceException("Operation failed", e);
}

// Exception chaining — always preserve the cause
try {
    jdbcTemplate.update(sql, params);
} catch (DataAccessException e) {
    throw new OrderProcessingException("Failed to save order", e); // e = cause
}
// Later: exception.getCause() returns the original DataAccessException
```

---

### @ControllerAdvice — global exception handler

```java
@RestControllerAdvice   // = @ControllerAdvice + @ResponseBody on all handlers
public class GlobalExceptionHandler {

    // 404
    @ExceptionHandler(EntityNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(EntityNotFoundException e) {
        return new ErrorResponse("NOT_FOUND", e.getMessage());
    }

    // 400 — bean validation
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException e) {
        Map<String, String> errors = new LinkedHashMap<>();
        e.getBindingResult().getFieldErrors()
            .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
        return errors;
    }

    // 400 — invalid argument
    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleBadArg(IllegalArgumentException e) {
        return new ErrorResponse("BAD_REQUEST", e.getMessage());
    }

    // 409 — duplicate
    @ExceptionHandler(DuplicateKeyException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public ErrorResponse handleDuplicate(DuplicateKeyException e) {
        return new ErrorResponse("CONFLICT", "Resource already exists");
    }

    // 500 — catch-all (always add this!)
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception e, WebRequest req) {
        log.error("Unexpected error on {}", req.getDescription(false), e);
        return new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred");
    }
}

// Error response DTO
public record ErrorResponse(String code, String message, Instant timestamp) {
    public ErrorResponse(String code, String message) {
        this(code, message, Instant.now());
    }
}
```

---

### ResponseStatusException — inline HTTP errors

```java
// Throw directly from controller or service — no @ControllerAdvice needed
@GetMapping("/{id}")
public Product getById(@PathVariable Long id) {
    return repo.findById(id).orElseThrow(
        () -> new ResponseStatusException(HttpStatus.NOT_FOUND,
              "Product not found: " + id)
    );
}

@PostMapping
public ResponseEntity<Product> create(@RequestBody Product p) {
    if (repo.existsByName(p.getName())) {
        throw new ResponseStatusException(HttpStatus.CONFLICT,
            "Product name already exists: " + p.getName());
    }
    return ResponseEntity.status(HttpStatus.CREATED).body(repo.save(p));
}
```

---

### HTTP status code mapping

| Exception | HTTP Status |
|---|---|
| `EntityNotFoundException` | 404 Not Found |
| `MethodArgumentNotValidException` | 400 Bad Request |
| `IllegalArgumentException` | 400 Bad Request |
| `DuplicateKeyException` | 409 Conflict |
| `DataIntegrityViolationException` | 409 Conflict |
| `InsufficientFundsException` (custom) | 422 Unprocessable Entity |
| `AccessDeniedException` | 403 Forbidden |
| `AuthenticationException` | 401 Unauthorized |
| `Exception` (catch-all) | 500 Internal Server Error |
| `ServiceUnavailableException` (custom) | 503 Service Unavailable |

---

## 8. @Transactional Rollback Rules

### What triggers automatic rollback?

| Exception type | Auto rollback? | Why |
|---|---|---|
| `RuntimeException` and subclasses | **Yes** | Unchecked — Spring default |
| `Error` and subclasses | **Yes** | Fatal JVM condition |
| Checked `Exception` and subclasses | **No** | Must use `rollbackFor` |

### Code examples

```java
// DEFAULT: rolls back on RuntimeException, NOT on checked Exception
@Transactional
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("network error"); // COMMITS — not rolled back!
}

// Force rollback on checked exception
@Transactional(rollbackFor = IOException.class)
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("network error"); // NOW rolled back
}

// Rollback on any exception
@Transactional(rollbackFor = Exception.class)
public void process() throws Exception { ... }

// No rollback for specific RuntimeException
// Use case: persist audit log of failed attempt even when business rule fails
@Transactional(noRollbackFor = InsufficientFundsException.class)
public void transfer(Long from, Long to, double amount) {
    debit(from, amount);
    auditRepo.save(new FailedTransfer(from, to, amount));
    throw new InsufficientFundsException("Not enough funds");
    // audit record and debit COMMITTED (no rollback)
}

// Swallowed exception — PITFALL
@Transactional
public void broken() {
    repo.save(something);
    try {
        riskyOperation(); // throws RuntimeException
    } catch (Exception e) {
        log.error("failed", e);
        // Spring never sees the exception → COMMITS despite error!
    }
}

// Fix: rethrow or mark rollback-only
@Transactional
public void fixed() {
    repo.save(something);
    try {
        riskyOperation();
    } catch (Exception e) {
        log.error("failed", e);
        TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
        // OR: throw e;
    }
}

// Banking pattern — rollback on everything
@Transactional(rollbackFor = Exception.class, timeout = 10)
public TransferResult transfer(TransferRequest req) throws BusinessException {
    validateFunds(req);   // may throw checked BusinessException
    debit(req.getFrom(), req.getAmount());
    credit(req.getTo(), req.getAmount());
    return TransferResult.success();
}
```

---

## 9. Custom Exceptions — Best Practice Pattern

```java
// 1. Base application exception — unchecked so Spring auto-rolls-back
public class AppException extends RuntimeException {

    private final String errorCode;

    public AppException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    // Always provide a constructor that chains the cause
    public AppException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() { return errorCode; }
}

// 2. Specific subclasses — one per domain concept
public class ResourceNotFoundException extends AppException {
    public ResourceNotFoundException(String resource, Long id) {
        super("RESOURCE_NOT_FOUND", resource + " not found with id: " + id);
    }
}

public class DuplicateResourceException extends AppException {
    public DuplicateResourceException(String field, Object value) {
        super("DUPLICATE_RESOURCE", field + " already exists: " + value);
    }
}

public class InsufficientFundsException extends AppException {
    private final double available;
    private final double required;

    public InsufficientFundsException(double available, double required) {
        super("INSUFFICIENT_FUNDS",
            String.format("Available: %.2f, Required: %.2f", available, required));
        this.available = available;
        this.required  = required;
    }
}

public class ServiceUnavailableException extends AppException {
    public ServiceUnavailableException(String service) {
        super("SERVICE_UNAVAILABLE", service + " is currently unavailable");
    }
}

// 3. Usage in service layer
public Product getById(Long id) {
    return repo.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Product", id));
}

public Product create(Product p) {
    if (repo.existsByName(p.getName())) {
        throw new DuplicateResourceException("name", p.getName());
    }
    return repo.save(p);
}

// 4. Global handler maps each type to HTTP status
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(ResourceNotFoundException e) {
        return new ErrorResponse(e.getErrorCode(), e.getMessage());
    }

    @ExceptionHandler(DuplicateResourceException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public ErrorResponse handleDuplicate(DuplicateResourceException e) {
        return new ErrorResponse(e.getErrorCode(), e.getMessage());
    }

    @ExceptionHandler(InsufficientFundsException.class)
    @ResponseStatus(HttpStatus.UNPROCESSABLE_ENTITY)  // 422
    public ErrorResponse handleFunds(InsufficientFundsException e) {
        return new ErrorResponse(e.getErrorCode(), e.getMessage());
    }

    @ExceptionHandler(AppException.class)  // catch-all for any AppException subclass
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleApp(AppException e) {
        return new ErrorResponse(e.getErrorCode(), e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception e) {
        log.error("Unhandled exception", e);
        return new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred");
    }
}

// 5. Consistent error response
public record ErrorResponse(String code, String message, Instant timestamp) {
    public ErrorResponse(String code, String message) {
        this(code, message, Instant.now());
    }
}
```

---

## 10. try-with-resources

Introduced in Java 7. Automatically closes any `AutoCloseable` resource — no `finally` block needed.

```java
// File reading — br.close() called automatically
public String readFile(String path) throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader(path))) {
        return br.lines().collect(Collectors.joining("\n"));
    }
}

// Multiple resources — closed in reverse order of declaration
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, name);
    ResultSet rs = ps.executeQuery();
    // conn and ps both closed in reverse order: ps first, then conn
}

// Custom AutoCloseable resource
public class ManagedKafkaConsumer implements AutoCloseable {
    private final KafkaConsumer<String, String> consumer;

    @Override
    public void close() {
        consumer.wakeup();
        consumer.close();
        log.info("Kafka consumer closed");
    }
}

try (ManagedKafkaConsumer consumer = new ManagedKafkaConsumer(config)) {
    consumer.consume();
}  // always closes even if exception thrown inside

// File upload — InputStream from MultipartFile
@PostMapping("/upload")
public ResponseEntity<String> upload(@RequestParam MultipartFile file)
        throws IOException {
    try (InputStream is = file.getInputStream()) {
        processStream(is);
        return ResponseEntity.ok("Upload successful");
    }
}

// vs old-style with finally (more error-prone)
BufferedReader br = null;
try {
    br = new BufferedReader(new FileReader(path));
    return br.readLine();
} catch (IOException e) {
    throw new ServiceException("Read failed", e);
} finally {
    if (br != null) {
        try { br.close(); } catch (IOException ignored) {} // ugly!
    }
}
```

---

## 11. Common Mistakes & Pitfalls

### 1. Swallowing exceptions with empty catch

```java
// WRONG — silent failure, very hard to debug
try {
    processPayment();
} catch (Exception e) {
    // nothing here — the exception disappears
}

// RIGHT — at minimum, log it
try {
    processPayment();
} catch (Exception e) {
    log.error("Payment processing failed", e); // include the exception object!
    throw new PaymentException("Payment failed", e);
}
```

---

### 2. Logging without the exception object

```java
// WRONG — loses the stack trace
log.error("Something failed: " + e.getMessage());

// RIGHT — pass the exception as the last argument
log.error("Payment failed for orderId={}", orderId, e); // full stack trace logged
```

---

### 3. Catching Exception or Throwable too broadly

```java
// WRONG — catches errors you can't recover from
try {
    process();
} catch (Throwable t) {
    log.error("Error", t);
    // catches OutOfMemoryError, StackOverflowError — bad!
}

// RIGHT — catch only what you can handle
try {
    process();
} catch (IOException e) {
    // specific, recoverable
} catch (DataAccessException e) {
    // specific, recoverable
}
```

---

### 4. Losing exception cause in wrapping

```java
// WRONG — original cause lost
try {
    repo.save(product);
} catch (DataAccessException e) {
    throw new ServiceException("DB error"); // cause not passed!
}

// RIGHT — always chain the cause
try {
    repo.save(product);
} catch (DataAccessException e) {
    throw new ServiceException("DB error", e); // e is the cause
}
```

---

### 5. Not restoring interrupt flag after InterruptedException

```java
// WRONG — swallows the interrupt, other code won't know thread was interrupted
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    log.warn("Interrupted");
    // interrupt flag is NOT restored
}

// RIGHT
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // restore flag!
    log.warn("Thread interrupted, shutting down");
    return;
}
```

---

### 6. @Transactional not rolling back on checked exceptions

```java
// WRONG — IOException does NOT trigger rollback by default
@Transactional
public void process() throws IOException {
    repo.save(entity);
    externalService.call(); // throws IOException — transaction COMMITS!
}

// RIGHT
@Transactional(rollbackFor = IOException.class)
public void process() throws IOException {
    repo.save(entity);
    externalService.call(); // NOW rolls back
}
```

---

### 7. StackOverflowError from Lombok @Data on bidirectional @Entity

```java
// WRONG — circular toString()
@Entity @Data
public class Order {
    @ManyToOne
    private Customer customer; // Customer @Data calls Order.toString() → infinite loop
}

// RIGHT
@Entity @Data
@ToString(exclude = "customer")   // break the cycle
@EqualsAndHashCode(exclude = "customer")
public class Order {
    @ManyToOne
    private Customer customer;
}
```

---

## 12. Interview Q&A

**Q: What is the difference between checked and unchecked exceptions?**

A: Checked exceptions must be declared with `throws` or caught at compile time — the compiler enforces this. They extend `Exception` but not `RuntimeException`. Examples: `IOException`, `SQLException`. Unchecked exceptions extend `RuntimeException` and are not enforced at compile time. Examples: `NullPointerException`, `IllegalArgumentException`. The key practical difference: Spring's `@Transactional` auto-rolls-back on unchecked exceptions but not on checked ones by default.

---

**Q: When would you use a checked vs unchecked exception in your own code?**

A: Use checked exceptions when the caller can reasonably be expected to recover from the failure — for example, file not found (they could try another path), or network timeout (they could retry). Use unchecked exceptions for programming errors that indicate a bug, like null being passed to a method that requires a non-null value, or an illegal state that should never happen if the code is correct. In Spring Boot it's common to use unchecked custom exceptions throughout the service layer and handle them centrally in `@ControllerAdvice`.

---

**Q: Does @Transactional roll back on IOException?**

A: No. By default `@Transactional` only rolls back on `RuntimeException` and `Error`. To roll back on a checked exception like `IOException`, you must specify: `@Transactional(rollbackFor = IOException.class)`.

---

**Q: What happens if you swallow an exception inside a @Transactional method?**

A: The transaction commits. Spring only rolls back if the exception propagates out of the transactional method. If you catch it internally and don't rethrow, Spring never sees it. Fix: either rethrow the exception, or call `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` to mark the transaction for rollback without throwing.

---

**Q: What causes ConcurrentModificationException and how do you fix it?**

A: It's thrown when a collection is structurally modified (elements added/removed) while being iterated using a for-each loop. The fix depends on context: use `Iterator.remove()` for removal during iteration, `list.removeIf(predicate)` for conditional removal, or filter to a new list using streams. For concurrent multi-threaded access, use thread-safe collections like `CopyOnWriteArrayList`.

---

**Q: What is the difference between Error and Exception?**

A: Both extend `Throwable`, but they're meant for different situations. `Error` represents serious JVM-level conditions (`OutOfMemoryError`, `StackOverflowError`) that a program generally cannot recover from and should not catch. `Exception` represents conditions that a well-written application should anticipate and handle. Spring's `@Transactional` treats `Error` like `RuntimeException` — it triggers automatic rollback.

---

**Q: How do you handle exceptions globally in Spring Boot?**

A: Use `@RestControllerAdvice` (which combines `@ControllerAdvice` and `@ResponseBody`). Define `@ExceptionHandler` methods for each exception type you want to handle, returning appropriate HTTP status codes and response bodies. Always include a catch-all `@ExceptionHandler(Exception.class)` at the bottom to handle unexpected exceptions and return 500 instead of Spring's default whitelabel error page.

---

**Q: What is try-with-resources and why is it preferred?**

A: Introduced in Java 7, try-with-resources automatically closes any `AutoCloseable` resource when the try block exits — whether normally or with an exception. It eliminates the need for a `finally` block to close resources and avoids the subtle bug where an exception thrown in `finally` during `close()` suppresses the original exception. Any class implementing `AutoCloseable` or `Closeable` can be used with it.

---

## 13. Quick-Reference Cheat Sheet

### Checked vs unchecked at a glance

```
Checked (must handle at compile time):
  IOException, FileNotFoundException, SQLException,
  InterruptedException, ClassNotFoundException

Unchecked (optional at compile time):
  NullPointerException, IllegalArgumentException, IllegalStateException,
  IndexOutOfBoundsException, ClassCastException, ArithmeticException,
  UnsupportedOperationException, ConcurrentModificationException,
  NumberFormatException, StackOverflowError (Error)

Spring (all unchecked):
  DataAccessException, DuplicateKeyException,
  DataIntegrityViolationException, EntityNotFoundException,
  HttpClientErrorException, MethodArgumentNotValidException,
  TransactionSystemException
```

### @Transactional rollback quick rule

```
RuntimeException  →  auto rollback  ✓
Error             →  auto rollback  ✓
checked Exception →  NO rollback    ✗  (use rollbackFor = X.class)
swallowed exception → NO rollback   ✗  (use rethrow or setRollbackOnly())
```

### Exception handling priority order in @ControllerAdvice

```
Most specific first → least specific last

@ExceptionHandler(ResourceNotFoundException.class)   → 404
@ExceptionHandler(DuplicateResourceException.class)  → 409
@ExceptionHandler(MethodArgumentNotValidException.class) → 400
@ExceptionHandler(IllegalArgumentException.class)    → 400
@ExceptionHandler(DataAccessException.class)         → 500
@ExceptionHandler(Exception.class)                   → 500  ← always last
```

### Custom exception hierarchy

```
AppException (extends RuntimeException)
├── ResourceNotFoundException     → 404
├── DuplicateResourceException    → 409
├── InsufficientFundsException    → 422
└── ServiceUnavailableException   → 503
```

### Common exception causes

| Exception | Most common cause | Quick fix |
|---|---|---|
| `NullPointerException` | Uninitialized field or missing null check | `Optional`, `Objects.requireNonNull()` |
| `ConcurrentModificationException` | Modifying list inside for-each | `removeIf()` or `Iterator.remove()` |
| `StackOverflowError` | Infinite recursion or Lombok circular `@Data` | Add base case, `@ToString(exclude=...)` |
| `UnsupportedOperationException` | Mutating `List.of()` or `Stream.toList()` | Use `new ArrayList<>(List.of(...))` |
| `LazyInitializationException` | Accessing lazy JPA association outside session | `JOIN FETCH`, `@EntityGraph`, or `@Transactional` |
| `DuplicateKeyException` | Inserting duplicate on unique column | Check `existsBy...` before save |
| `TransactionSystemException` | `@Valid` constraint violated at Hibernate flush | Validate before the transaction starts |

---

*Java Exceptions reviewer — ING Philippines interview preparation*
