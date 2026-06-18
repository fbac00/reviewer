# ING Philippines — Interview Q&A Reviewer

> Companion to `ING_Interview_Prep.md`.
> Format: question → concise answer → follow-up code where relevant.
> Organized by topic to match the interview flow.

---

## Table of Contents

1. [Java 17 & Core Java](#1-java-17--core-java)
2. [Spring Boot & Spring Framework](#2-spring-boot--spring-framework)
3. [Java Streams & Functional Programming](#3-java-streams--functional-programming)
4. [@Transactional & Transactions](#4-transactional--transactions)
5. [Exceptions — Checked vs Unchecked](#5-exceptions--checked-vs-unchecked)
6. [Microservices Design Patterns](#6-microservices-design-patterns)
7. [Kafka & Event-Driven Architecture](#7-kafka--event-driven-architecture)
8. [Application Security](#8-application-security)
9. [Database, Hibernate & Liquibase](#9-database-hibernate--liquibase)
10. [Testing — JUnit 5 & Mockito](#10-testing--junit-5--mockito)
11. [CI/CD — Azure DevOps](#11-cicd--azure-devops)
12. [Docker, Kubernetes & Observability](#12-docker-kubernetes--observability)
13. [Behavioural / Situational](#13-behavioural--situational)

---

## 1. Java 17 & Core Java

---

**Q: What are the major features introduced between Java 11 and Java 17?**

A: The headline features are:
- **Records** (Java 16) — immutable data carriers with auto-generated constructor, getters, `equals`, `hashCode`, `toString`. Replace simple POJOs.
- **Sealed classes** (Java 17) — restrict which classes can extend or implement a type using `permits`. Enables exhaustive pattern matching.
- **Pattern matching for `instanceof`** (Java 16) — eliminates the manual cast after an `instanceof` check.
- **Text blocks** (Java 15) — multi-line string literals with `"""`. Useful for JSON/SQL in tests.
- **Switch expressions** (Java 14) — switch can return a value; use `->` syntax.
- **`Stream.toList()`** (Java 16) — shorthand for `collect(Collectors.toUnmodifiableList())`.
- **Improved NPE messages** (Java 17) — tells you exactly which variable was null.

```java
// Record
public record Product(Long id, String name, double price) {}

// Sealed class
public sealed interface Shape permits Circle, Rectangle {}

// Pattern matching instanceof
if (obj instanceof String s) {
    System.out.println(s.toUpperCase()); // s already typed
}

// Text block
String json = """
    {
      "name": "Laptop",
      "price": 999.99
    }
    """;

// Switch expression
String label = switch (status) {
    case ACTIVE   -> "Active";
    case INACTIVE -> "Inactive";
    default       -> "Unknown";
};
```

---

**Q: What is the difference between `==` and `.equals()` in Java?**

A: `==` compares references (memory address). `.equals()` compares logical value. For `String`, `Integer` (cached -128 to 127), and other objects, always use `.equals()`. For primitives, `==` is correct.

```java
String a = new String("hello");
String b = new String("hello");
a == b;       // false — different objects
a.equals(b);  // true  — same content

Integer x = 127, y = 127;
x == y;       // true  — cached range
Integer p = 200, q = 200;
p == q;       // false — outside cache range, new objects
p.equals(q);  // true
```

---

**Q: What is autoboxing and when can it cause issues?**

A: Autoboxing is the automatic conversion between primitives (`int`, `double`) and their wrapper types (`Integer`, `Double`). Issues arise when: unboxing a `null` wrapper throws `NullPointerException`; repeated boxing in a loop causes heap pressure; using `==` on boxed types compares references not values.

```java
Integer val = null;
int n = val;         // NullPointerException — unboxing null!

// Performance issue in loop
Long sum = 0L;
for (long i = 0; i < 1_000_000; i++) {
    sum += i;        // creates a new Long object every iteration
}
// Fix: use primitive long sum = 0L;
```

---

**Q: What is the difference between `final`, `finally`, and `finalize()`?**

A: Three completely different things:
- `final` — keyword: variable cannot be reassigned, method cannot be overridden, class cannot be subclassed.
- `finally` — block in try-catch that always executes, used for cleanup.
- `finalize()` — deprecated method on `Object` called by GC before object is collected. Never rely on it; use `AutoCloseable` instead.

---

**Q: Explain the difference between `HashMap`, `LinkedHashMap`, and `TreeMap`.**

A: All implement `Map` but differ in ordering and performance:

| Map | Order | `get`/`put` | Use case |
|---|---|---|---|
| `HashMap` | None (unordered) | O(1) average | Default, fastest |
| `LinkedHashMap` | Insertion order | O(1) average | Maintain insertion order |
| `TreeMap` | Natural / Comparator sort | O(log n) | Sorted keys needed |

```java
// LinkedHashMap preserves insertion order
Map<String, Integer> linked = new LinkedHashMap<>();
linked.put("banana", 2);
linked.put("apple", 1);
// iterates: banana, apple

// TreeMap sorts by key
Map<String, Integer> tree = new TreeMap<>();
tree.put("banana", 2);
tree.put("apple", 1);
// iterates: apple, banana
```

---

**Q: What is the difference between an abstract class and an interface?**

A: In modern Java (8+) the gap has narrowed, but key differences remain:

| Feature | Abstract class | Interface |
|---|---|---|
| Instantiation | No | No |
| Multiple inheritance | No (single extends) | Yes (multiple implements) |
| Constructor | Yes | No |
| Fields | Any (state) | Only `public static final` constants |
| Default methods | Yes | Yes (Java 8+) |
| Access modifiers on methods | Any | `public` by default |

Use abstract class when sharing state or a base implementation. Use interface for defining a contract or capability.

---

**Q: What is the Java Memory Model and what is `volatile`?**

A: The JMM defines how threads interact through shared memory. Without synchronisation, threads may see stale cached values of shared variables. `volatile` guarantees visibility — a write to a `volatile` variable is immediately visible to all threads. It does NOT guarantee atomicity (e.g. `volatile int count; count++` is still a race condition).

```java
// volatile ensures all threads see the latest value
private volatile boolean running = true;

public void stop() {
    running = false;   // visible to all threads immediately
}

public void run() {
    while (running) {  // always reads from main memory
        process();
    }
}

// For atomicity, use AtomicInteger
private AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet(); // thread-safe
```

---

## 2. Spring Boot & Spring Framework

---

**Q: What changed between Spring Boot 2.x and 3.x?**

A: The biggest changes:
1. **Jakarta EE 9 namespace** — all `javax.*` imports changed to `jakarta.*` (e.g. `jakarta.persistence.Entity`). This is the #1 compile error when migrating.
2. **Java 17 minimum** — Spring Boot 3.x requires Java 17 as the baseline.
3. **Spring Security 6** — `WebSecurityConfigurerAdapter` removed; use `SecurityFilterChain` bean with lambda DSL (now mandatory).
4. **Observability** — built-in Micrometer tracing integration.
5. **AOT compilation** — support for GraalVM native images.
6. **HTTP interface clients** — declarative REST clients via `@HttpExchange`.

```java
// Boot 2.x — WRONG in Boot 3.x
import javax.persistence.Entity;

// Boot 3.x — CORRECT
import jakarta.persistence.Entity;

// Spring Security 5 (Boot 2.x)
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests().anyRequest().authenticated();
    }
}

// Spring Security 6 (Boot 3.x)
@Configuration
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
        return http.build();
    }
}
```

---

**Q: Explain the Spring Bean lifecycle.**

A: Spring manages beans through a well-defined lifecycle:
1. **Instantiation** — Spring creates the bean instance.
2. **Dependency injection** — properties and constructor args are set.
3. **`@PostConstruct`** — custom initialisation method runs.
4. **Ready** — bean is available in the application context.
5. **`@PreDestroy`** — cleanup method runs on context shutdown.

```java
@Component
public class CacheService {

    @PostConstruct
    public void init() {
        // runs after injection — load initial cache data
        loadCache();
    }

    @PreDestroy
    public void cleanup() {
        // runs on shutdown — flush / release resources
        cache.clear();
    }
}
```

---

**Q: What are the types of dependency injection and which is preferred?**

A: Three types: constructor, setter, and field injection.

```java
// Constructor injection — PREFERRED
// Immutable, testable without Spring, clear dependencies
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository repo;      // final = immutable
    private final PaymentService payment;
}

// Setter injection — use for optional dependencies
@Service
public class NotificationService {
    private EmailClient emailClient;
    @Autowired(required = false)
    public void setEmailClient(EmailClient emailClient) {
        this.emailClient = emailClient;
    }
}

// Field injection — AVOID in production code
@Service
public class ProductService {
    @Autowired                               // harder to test, hides dependencies
    private ProductRepository repo;
}
```

Constructor injection is preferred because it makes dependencies explicit, supports immutability (`final` fields), and allows unit testing without a Spring context.

---

**Q: What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?**

A: All four are specialisations of `@Component` — Spring treats them the same for component scanning. The difference is semantic and provides additional behaviour:

| Annotation | Layer | Extra behaviour |
|---|---|---|
| `@Component` | Generic | None — base annotation |
| `@Service` | Business logic | None — semantic marker |
| `@Repository` | Data access | Translates `SQLException` → `DataAccessException` |
| `@Controller` | Web layer | Handles HTTP, works with `@RequestMapping` |
| `@RestController` | Web layer | `@Controller` + `@ResponseBody` on all methods |

---

**Q: What is Spring AOP and what are common use cases?**

A: AOP (Aspect-Oriented Programming) separates cross-cutting concerns from business logic. Spring uses proxy-based AOP. Key terms:
- **Aspect** — the concern (e.g. logging, security)
- **Advice** — what runs (`@Before`, `@After`, `@Around`, `@AfterThrowing`)
- **Pointcut** — which methods to intercept
- **JoinPoint** — the specific method call being intercepted

Common use cases: `@Transactional` (transaction management), `@Cacheable` (caching), logging, audit trails, rate limiting, security checks.

```java
@Aspect
@Component
public class AuditAspect {

    @Around("@annotation(com.ing.Auditable)")
    public Object audit(ProceedingJoinPoint pjp) throws Throwable {
        String method = pjp.getSignature().getName();
        log.info("Calling: {}", method);
        try {
            Object result = pjp.proceed();
            log.info("Completed: {}", method);
            return result;
        } catch (Exception e) {
            log.error("Failed: {}", method, e);
            throw e;
        }
    }
}
```

---

**Q: What is `@SpringBootApplication` composed of?**

A: It is a convenience annotation combining three annotations:
- `@SpringBootConfiguration` — marks class as a configuration source (specialisation of `@Configuration`)
- `@EnableAutoConfiguration` — tells Spring Boot to auto-configure beans based on classpath
- `@ComponentScan` — scans the current package and sub-packages for components

```java
@SpringBootApplication   // = @Configuration + @EnableAutoConfiguration + @ComponentScan
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 3. Java Streams & Functional Programming

---

**Q: What is the difference between `map()` and `flatMap()`?**

A: `map()` transforms each element 1-to-1 — the stream count stays the same. `flatMap()` transforms each element into a stream and then flattens all streams into one — useful when each element has a nested collection.

```java
// map — Product → String (same count)
List<String> names = products.stream()
    .map(Product::getName)
    .collect(Collectors.toList());

// flatMap — Product → Stream<String> → flattened Stream<String>
// Each Product has List<String> tags
List<String> allTags = products.stream()
    .flatMap(p -> p.getTags().stream())
    .distinct()
    .collect(Collectors.toList());

// flatMap on Optional
Optional<String> category = findProduct(1L)
    .flatMap(p -> Optional.ofNullable(p.getCategory()));
```

---

**Q: When does a stream actually execute?**

A: Streams are lazy. Intermediate operations (`filter`, `map`, `sorted`, `limit`) do not execute when called — they build up a pipeline. Execution is triggered only by a terminal operation (`collect`, `count`, `findFirst`, `forEach`, `reduce`). This means if no terminal operation is called, no work is done at all.

```java
// Nothing executes here — just builds the pipeline
Stream<Product> pipeline = products.stream()
    .filter(Product::isActive)
    .map(p -> { System.out.println("mapping " + p.getName()); return p; });

// Execution starts NOW
List<Product> result = pipeline.collect(Collectors.toList());
```

---

**Q: What is the difference between `findFirst()` and `findAny()`?**

A: Both return `Optional<T>` and short-circuit the stream. `findFirst()` always returns the first element in encounter order — deterministic. `findAny()` may return any element — non-deterministic, but can be more efficient in parallel streams because threads don't need to coordinate on ordering.

```java
// Sequential — both return first match
Optional<Product> first = products.stream().filter(Product::isActive).findFirst();
Optional<Product> any   = products.stream().filter(Product::isActive).findAny();

// Parallel — findAny() is faster (no ordering constraint)
Optional<Product> fast  = products.parallelStream().filter(Product::isActive).findAny();
```

---

**Q: What does `Collectors.groupingBy()` return and how do you use a downstream collector?**

A: `groupingBy` returns `Map<K, List<V>>` — it groups elements by a classifier function. A downstream collector transforms the grouped values further.

```java
// Basic — Map<String, List<Product>>
Map<String, List<Product>> byCategory = products.stream()
    .collect(Collectors.groupingBy(Product::getCategory));

// Downstream: count per group
Map<String, Long> countPerCat = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.counting()
    ));

// Downstream: average price per group
Map<String, Double> avgPrice = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.averagingDouble(Product::getPrice)
    ));
```

---

**Q: What happens when `Collectors.toMap()` encounters a duplicate key?**

A: It throws `IllegalStateException: Duplicate key`. Always provide a merge function as the third argument when duplicates are possible.

```java
// Throws on duplicate
Map<String, Product> byName = products.stream()
    .collect(Collectors.toMap(Product::getName, p -> p));  // DANGER

// Safe — keep first on duplicate
Map<String, Product> safe = products.stream()
    .collect(Collectors.toMap(
        Product::getName,
        p -> p,
        (existing, replacement) -> existing   // merge function
    ));
```

---

**Q: What is `Optional` and when should you NOT use it?**

A: `Optional<T>` is a container that may or may not hold a non-null value. It is designed as a return type for methods that might not return a result (like `findById`), to make the absence of a value explicit.

Do NOT use `Optional` as: a method parameter (use overloads instead), a field in an entity or DTO (not serialization-friendly), or in collections (use empty collection instead).

```java
// Correct use — return type for single-result lookup
public Optional<Product> findByName(String name) {
    return repo.findByName(name);
}

// Chain operations safely
String category = findByName("Laptop")
    .map(Product::getCategory)
    .orElse("Unknown");

// orElseGet — lazy, preferred when default is expensive
Product product = findById(id)
    .orElseGet(() -> createDefaultProduct());

// orElseThrow — most common in service layer
Product product = findById(id)
    .orElseThrow(() -> new ResourceNotFoundException("Product", id));
```

---

**Q: When would you use `parallelStream()` and when should you avoid it?**

A: Use `parallelStream()` for CPU-bound operations on large datasets (typically >10,000 elements) where the work per element is significant. Avoid it for: I/O-bound operations (DB calls, HTTP), stateful operations, small collections (overhead outweighs benefit), ordered operations where order matters, or when thread safety of shared state is not guaranteed.

```java
// Good use — CPU-intensive calculation on large dataset
long count = largeList.parallelStream()
    .filter(item -> heavyCpuComputation(item))
    .count();

// BAD — DB call in parallel stream — connection pool exhaustion
List<Product> bad = ids.parallelStream()
    .map(id -> repo.findById(id).orElseThrow())  // DO NOT DO THIS
    .collect(Collectors.toList());
```

---

## 4. @Transactional & Transactions

---

**Q: How does `@Transactional` actually work under the hood?**

A: Spring creates a proxy around the bean. When an external caller invokes a `@Transactional` method, the proxy intercepts the call, begins a transaction, delegates to the actual method, then commits or rolls back based on outcome. This means `@Transactional` only works when called from outside the bean — calling it from another method in the same class bypasses the proxy entirely.

---

**Q: What is the self-invocation problem with `@Transactional`?**

A: When a method inside a class calls another `@Transactional` method in the same class, the call goes directly to `this` — not through the Spring proxy. The annotation on the inner method is completely ignored.

```java
@Service
public class OrderService {

    // self.createBatch calls create() on THIS, not the proxy
    public void createBatch(List<Order> orders) {
        orders.forEach(o -> create(o));  // PROXY BYPASSED
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void create(Order o) {
        repo.save(o);  // REQUIRES_NEW has no effect here
    }
}

// Fix — inject self or extract to a separate bean
@Service
public class OrderService {
    @Autowired
    private OrderService self;  // injects the proxy, not 'this'

    public void createBatch(List<Order> orders) {
        orders.forEach(o -> self.create(o));  // proxy now intercepts
    }
}
```

---

**Q: What is the difference between `Propagation.REQUIRED` and `Propagation.REQUIRES_NEW`?**

A: `REQUIRED` (default) — joins an existing transaction if one exists; creates a new one if not. Everything runs in one transaction. `REQUIRES_NEW` — always suspends any existing transaction and starts a completely independent one. The inner transaction commits or rolls back independently of the outer.

```java
// REQUIRES_NEW use case: audit log must persist even if outer tx rolls back
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void saveAuditLog(AuditEvent event) {
    auditRepo.save(event);  // committed independently
}

@Transactional
public void placeOrder(Order order) {
    orderRepo.save(order);
    auditService.saveAuditLog(new AuditEvent("ORDER_PLACED"));
    throw new RuntimeException("payment failed");
    // order ROLLED BACK, audit log COMMITTED — correct banking behaviour
}
```

---

**Q: What does `@Transactional(readOnly = true)` do?**

A: It gives Hibernate a hint to skip dirty checking (no snapshot comparison on loaded entities), which avoids unnecessary SQL UPDATE statements. It also signals to the JDBC driver or database that no writes will occur, which can enable routing to a read replica. It does NOT prevent writes at the database level — it is an optimisation hint.

```java
@Service
@Transactional(readOnly = true)   // default for all methods
public class ProductService {

    @Transactional                 // overrides to read-write
    public Product create(Product p) { return repo.save(p); }

    public List<Product> getAll() { return repo.findAll(); } // inherits readOnly
}
```

---

**Q: Which exception types cause `@Transactional` to roll back automatically?**

A: By default, Spring rolls back on `RuntimeException` (unchecked) and `Error`. It does NOT roll back on checked `Exception` subclasses. Use `rollbackFor` to include checked exceptions.

```java
@Transactional(rollbackFor = Exception.class)  // catches everything
public void process() throws IOException { ... }

@Transactional(noRollbackFor = InsufficientFundsException.class)
public void transfer() {
    // transaction commits even when InsufficientFundsException thrown
}
```

---

**Q: What is the difference between `REPEATABLE_READ` and `READ_COMMITTED` isolation?**

A: `READ_COMMITTED` (Oracle/PostgreSQL default) — reads only committed data, but if you read the same row twice within a transaction, you may get different values if another transaction committed a change in between (non-repeatable read). `REPEATABLE_READ` (MySQL InnoDB default) — takes a snapshot at first read; subsequent reads of the same row within the transaction return the same data regardless of concurrent commits.

For banking: default to `READ_COMMITTED`. Use `REPEATABLE_READ` or `SERIALIZABLE` only for batch reports or balance calculations requiring absolute consistency.

---

## 5. Exceptions — Checked vs Unchecked

---

**Q: What is the difference between checked and unchecked exceptions?**

A: Checked exceptions extend `Exception` but not `RuntimeException` — the compiler enforces that they are either caught or declared with `throws`. Examples: `IOException`, `SQLException`. Unchecked exceptions extend `RuntimeException` — no compiler enforcement. Examples: `NullPointerException`, `IllegalArgumentException`. The key practical difference for Spring: `@Transactional` auto-rolls-back on unchecked but not on checked exceptions.

---

**Q: Why does Spring use unchecked exceptions throughout its framework?**

A: Spring's design philosophy avoids forcing checked exceptions on callers who cannot meaningfully recover. For example, `DataAccessException` wraps `SQLException` (checked) into an unchecked hierarchy — service code doesn't need to declare `throws SQLException` everywhere, and callers choose whether to handle DB exceptions rather than being forced to.

---

**Q: How do you handle exceptions globally in Spring Boot?**

A: Use `@RestControllerAdvice` with `@ExceptionHandler` methods. More specific exceptions are matched before less specific ones. Always include a catch-all for `Exception` at the bottom.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(ResourceNotFoundException e) {
        return new ErrorResponse("NOT_FOUND", e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException e) {
        Map<String, String> errors = new LinkedHashMap<>();
        e.getBindingResult().getFieldErrors()
            .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
        return errors;
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception e) {
        log.error("Unexpected error", e);
        return new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred");
    }
}
```

---

**Q: What causes `ConcurrentModificationException` and how do you fix it?**

A: Thrown when a collection is structurally modified while being iterated with a for-each loop. The fix depends on context.

```java
// WRONG
for (String s : list) {
    if (s.equals("b")) list.remove(s);  // ConcurrentModificationException!
}

// Fix 1 — removeIf (cleanest)
list.removeIf(s -> s.equals("b"));

// Fix 2 — Iterator.remove()
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove();
}

// Fix 3 — stream to new list
List<String> filtered = list.stream()
    .filter(s -> !s.equals("b")).toList();
```

---

**Q: What causes `StackOverflowError` in a Spring Boot project?**

A: Most commonly: missing base case in recursion, or Lombok `@Data` on bidirectional JPA entities creating circular `toString()` calls.

```java
// Lombok @Data generates toString() that loops:
// Order.toString() → calls Customer.toString() → calls Order.toString() → ...

@Entity @Data
@ToString(exclude = "customer")        // break the cycle
@EqualsAndHashCode(exclude = "customer")
public class Order {
    @ManyToOne
    private Customer customer;
}
```

---

## 6. Microservices Design Patterns

---

**Q: What is the Circuit Breaker pattern and how does Resilience4j implement it?**

A: The Circuit Breaker stops cascading failures by monitoring call failures. It has three states: **CLOSED** (normal operation), **OPEN** (failure threshold exceeded — calls are rejected immediately), **HALF_OPEN** (probe state — limited calls allowed to test recovery). Transitions are based on configurable failure rate and call count thresholds.

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "fallbackPayment")
public PaymentResult processPayment(PaymentRequest req) {
    return paymentClient.process(req);
}

public PaymentResult fallbackPayment(PaymentRequest req, Exception e) {
    log.error("Payment service unavailable", e);
    return PaymentResult.queued();
}
```

```yaml
resilience4j.circuitbreaker.instances.paymentService:
  sliding-window-size: 10
  failure-rate-threshold: 50        # open after 50% failures
  wait-duration-in-open-state: 10s  # stay open for 10s
  permitted-number-of-calls-in-half-open-state: 3
```

---

**Q: What is the Saga pattern and when do you use it?**

A: Saga replaces distributed transactions (2PC) in microservices. A saga is a sequence of local transactions where each step publishes an event that triggers the next. On failure, compensating transactions undo previous steps. Two styles: **choreography** (services react to events autonomously — no central coordinator) and **orchestration** (a saga orchestrator sends commands and handles failures).

```java
// Choreography via Kafka
@KafkaListener(topics = "order-created")
public void onOrderCreated(OrderCreatedEvent event) {
    try {
        paymentService.reserve(event.getAmount());
        kafkaTemplate.send("payment-reserved", new PaymentReservedEvent(event.getOrderId()));
    } catch (InsufficientFundsException e) {
        // Compensating transaction
        kafkaTemplate.send("payment-failed", new PaymentFailedEvent(event.getOrderId()));
    }
}
```

---

**Q: What is the Outbox Pattern and why is it important for Kafka publishing?**

A: The Outbox Pattern ensures that a database write and a Kafka event are published atomically without distributed transactions. Instead of publishing directly to Kafka (which may fail), you write an event to an `outbox` table in the same local transaction as your business data. A separate relay process (Debezium CDC or a scheduler) reads the outbox and publishes to Kafka.

```java
@Transactional
public Order placeOrder(OrderRequest req) {
    Order order = orderRepo.save(new Order(req));

    // Same transaction — both succeed or both rollback
    outboxRepo.save(new OutboxEvent("ORDER_PLACED", toJson(order)));

    return order;
    // A relay reads the outbox table and publishes to Kafka
    // If Kafka is down, the outbox record stays until relay succeeds
}
```

---

**Q: What is CQRS and when would you use it?**

A: Command Query Responsibility Segregation — separate the write model (commands that change state) from the read model (queries that return data). Enables the read side to be optimised independently (denormalised, cached, different DB). Often combined with Event Sourcing where the event log is the source of truth. Use when read and write loads are very different, or when you need complex read projections that don't map cleanly to the write model.

---

**Q: What is the difference between API Gateway and Load Balancer?**

A: A Load Balancer distributes traffic across instances of the same service. An API Gateway is a higher-level pattern: it routes to different services, handles cross-cutting concerns (auth, rate limiting, SSL termination, request transformation), and provides a single entry point for clients. In microservices, you typically use both.

---

## 7. Kafka & Event-Driven Architecture

---

**Q: Explain Kafka topics, partitions, and consumer groups.**

A: A **topic** is a named channel for messages. Topics are divided into **partitions** — each partition is an ordered, immutable sequence of messages. Partitions enable parallelism. A **consumer group** is a set of consumers that together consume a topic — each partition is assigned to exactly one consumer in the group. Adding consumers in the same group scales throughput up to the partition count.

```
Topic: orders (3 partitions)
  Partition 0 → Consumer A
  Partition 1 → Consumer B
  Partition 2 → Consumer C

Adding a 4th consumer to the group → one consumer is idle (more consumers than partitions)
```

---

**Q: What are the three message delivery guarantees in Kafka?**

A: At-most-once: messages may be lost but never duplicated. At-least-once: messages are never lost but may be duplicated — consumers must be idempotent. Exactly-once: no loss, no duplicates — requires idempotent producer + transactions + `isolation.level=read_committed` on consumer.

```yaml
# Exactly-once producer config
spring.kafka.producer:
  acks: all
  enable-idempotence: true
  retries: 3

# Exactly-once consumer config
spring.kafka.consumer:
  isolation-level: read_committed
```

---

**Q: What is a Dead Letter Topic (DLT) and why is it important?**

A: When a consumer fails to process a message after all retries, instead of blocking the partition indefinitely, the message is published to a Dead Letter Topic. This unblocks the consumer and allows the failed message to be inspected, reprocessed manually, or alerted on.

```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<?, ?> kafkaTemplate) {
    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(kafkaTemplate);
    // Failed messages go to: orders.DLT

    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
    backOff.setInitialInterval(1000);
    backOff.setMultiplier(2.0);

    return new DefaultErrorHandler(recoverer, backOff);
}
```

---

**Q: What causes consumer rebalancing and how do you reduce it?**

A: Rebalancing is triggered when consumers join or leave a group, causing partitions to be reassigned. During a rebalance, consumption pauses — a significant issue for high-throughput systems. Reduce with: **cooperative sticky rebalancing** (`CooperativeStickyAssignor`) which only reassigns affected partitions; **static membership** (`group.instance.id`) which lets a consumer rejoin with the same identity after a restart without triggering a full rebalance; and increasing `session.timeout.ms` to tolerate brief GC pauses.

---

**Q: How do you consume Kafka messages in Spring Boot?**

A: Use `@KafkaListener`. Configure serializers and deserializers in `application.yml`. Handle errors with `DefaultErrorHandler`.

```java
@KafkaListener(
    topics = "orders",
    groupId = "payment-service-group",
    concurrency = "3"  // 3 consumer threads — must be <= partition count
)
public void onOrder(
        @Payload OrderEvent event,
        @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
        @Header(KafkaHeaders.OFFSET) long offset,
        Acknowledgment ack) {

    log.info("Processing order {} from partition {} offset {}", event.getOrderId(), partition, offset);
    paymentService.process(event);
    ack.acknowledge(); // manual ack if enable.auto.commit=false
}
```

---

## 8. Application Security

---

**Q: What is the difference between authentication and authorisation?**

A: **Authentication** — who are you? (verifying identity via username/password, token, certificate, MFA). **Authorisation** — what can you do? (checking permissions, roles, scopes after identity is confirmed). In Spring Security: authentication via `AuthenticationManager`; authorisation via `@PreAuthorize`, `HttpSecurity.authorizeHttpRequests()`, or method security.

---

**Q: Explain the OAuth2 Authorization Code flow.**

A: 1. User clicks "Login" — browser redirects to Auth Server with `client_id`, `redirect_uri`, `scope`, `state`. 2. User authenticates on Auth Server. 3. Auth Server redirects back with an authorization `code`. 4. Application server exchanges `code` + `client_secret` for an access token (and optionally refresh token). 5. Application uses the access token to call protected APIs. The code is short-lived and single-use. PKCE (Proof Key for Code Exchange) is added for SPAs/mobile apps where client_secret cannot be kept secret.

---

**Q: How do you configure Spring Security 6 as an OAuth2 resource server?**

A: Replace the removed `WebSecurityConfigurerAdapter` with a `SecurityFilterChain` bean.

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.decoder(jwtDecoder()))
            )
            .sessionManagement(s -> s
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            );
        return http.build();
    }

    @Bean
    public JwtDecoder jwtDecoder() {
        return NimbusJwtDecoder
            .withJwkSetUri("https://auth-server/.well-known/jwks.json")
            .build();
    }
}
```

---

**Q: How do you store secrets securely in a Spring Boot + Azure DevOps pipeline?**

A: Store secrets in **Azure Key Vault** — never in code, properties files, or pipeline YAML. Link a Key Vault to an Azure DevOps variable group. At runtime, use `azure-spring-cloud-starter-keyvault-secrets` with Managed Identity so the app retrieves secrets directly from Key Vault on startup without any credentials stored in config.

```yaml
# pipeline YAML — reference Key Vault variable group
variables:
  - group: my-keyvault-group    # linked to Azure Key Vault

# application.yml — spring property resolved from Key Vault
spring:
  cloud:
    azure:
      keyvault:
        secret:
          endpoint: https://my-vault.vault.azure.net/
```

---

## 9. Database, Hibernate & Liquibase

---

**Q: What is the N+1 query problem and how do you solve it?**

A: N+1 occurs when loading N parent entities results in N additional queries to load each child association — 1 query for the list + N queries for each item's related data. This kills performance at scale.

```java
// PROBLEM — 1 query for orders + N queries for each customer
List<Order> orders = orderRepo.findAll();
orders.forEach(o -> System.out.println(o.getCustomer().getName())); // N extra queries!

// FIX 1 — JOIN FETCH
@Query("SELECT o FROM Order o JOIN FETCH o.customer")
List<Order> findAllWithCustomer();

// FIX 2 — @EntityGraph
@EntityGraph(attributePaths = {"customer", "items"})
List<Order> findAll();

// FIX 3 — DTO projection (most efficient — no entity overhead)
@Query("SELECT new com.ing.dto.OrderSummary(o.id, c.name) FROM Order o JOIN o.customer c")
List<OrderSummary> findOrderSummaries();
```

---

**Q: What is the difference between `FetchType.LAZY` and `FetchType.EAGER`?**

A: `LAZY` — the association is not loaded from DB until you access the field. More efficient. Default for `@OneToMany` and `@ManyToMany`. `EAGER` — the association is loaded immediately with the parent entity in the same query. Default for `@ManyToOne` and `@OneToOne`. Always prefer `LAZY` as your default and fetch eagerly only when needed via `JOIN FETCH` or `@EntityGraph`.

---

**Q: What does `ddl-auto=create-drop` do and when should you use it?**

A: Hibernate drops the schema on startup, creates it fresh from entities, and drops it again on shutdown. Only suitable for development and demos. Never in production. For production: use `validate` (checks schema matches entities, throws if mismatch) combined with Liquibase to manage the actual schema.

| Value | Behaviour | Use for |
|---|---|---|
| `create-drop` | Drop + create on start, drop on stop | Dev / interviews |
| `create` | Drop + create on start, keep on stop | Dev only |
| `update` | Alter existing schema to match entities | Dev (risky) |
| `validate` | Check schema matches entities, throw if not | Production |
| `none` | Do nothing | Production with Liquibase |

---

**Q: How does Liquibase work and what is a changeset?**

A: Liquibase manages database schema changes as versioned **changesets** tracked in a `DATABASECHANGELOG` table. Each changeset has a unique `id` + `author` combination. Liquibase runs pending changesets in order on application startup. You never modify a deployed changeset — you add new ones. Spring Boot auto-runs Liquibase if the dependency is on the classpath.

```yaml
# changeset — add a column
databaseChangeLog:
  - changeSet:
      id: 002
      author: francis
      changes:
        - addColumn:
            tableName: product
            columns:
              - column:
                  name: sku
                  type: VARCHAR(50)
                  constraints:
                    nullable: false
```

---

**Q: Write a SQL query to find the top 3 categories by average product price.**

```sql
SELECT
    category,
    ROUND(AVG(price), 2) AS avg_price,
    COUNT(*)             AS product_count
FROM product
WHERE active = true
GROUP BY category
ORDER BY avg_price DESC
FETCH FIRST 3 ROWS ONLY;    -- Oracle syntax (MySQL/PostgreSQL: LIMIT 3)
```

---

**Q: What is a window function? Give an example.**

A: Window functions perform calculations across a set of rows related to the current row without collapsing them into groups. Unlike `GROUP BY`, all rows are preserved in the result.

```sql
-- Rank products by price within each category
SELECT
    name,
    category,
    price,
    RANK() OVER (PARTITION BY category ORDER BY price DESC) AS price_rank
FROM product;

-- Running total of prices ordered by price
SELECT
    name,
    price,
    SUM(price) OVER (ORDER BY price ASC) AS running_total
FROM product;
```

---

## 10. Testing — JUnit 5 & Mockito

---

**Q: What is the test pyramid and how does it apply to Spring Boot?**

A: The test pyramid is a guide for balancing test types: many fast unit tests at the base, fewer integration tests in the middle, very few slow end-to-end tests at the top.

```
        /\           E2E / contract tests (fewest, slowest)
       /  \          Pact, Cucumber, RestAssured
      /----\
     /      \        Integration tests (middle)
    /        \       @SpringBootTest, Testcontainers, @DataJpaTest
   /----------\
  /            \     Unit tests (most, fastest)
 /              \    JUnit 5 + Mockito — no Spring context
```

---

**Q: What is the difference between `@SpringBootTest`, `@WebMvcTest`, and `@DataJpaTest`?**

A: They control how much of the Spring context is loaded:

| Annotation | Context loaded | Use for |
|---|---|---|
| `@SpringBootTest` | Full application context | Full integration tests |
| `@WebMvcTest` | Web layer only (controllers, filters) | Controller tests — fast |
| `@DataJpaTest` | JPA layer only (repositories, H2) | Repository tests — fast |
| `@MockBean` | Replaces a bean with a Mockito mock | Used with slice tests |

```java
// Controller slice test — no service, no DB
@WebMvcTest(ProductController.class)
class ProductControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean  ProductService service;  // replaced with mock

    @Test
    void getById_returns404_whenNotFound() throws Exception {
        when(service.getById(99L)).thenReturn(Optional.empty());

        mockMvc.perform(get("/api/products/99"))
            .andExpect(status().isNotFound());
    }
}
```

---

**Q: What is the difference between `@Mock` and `@MockBean`?**

A: `@Mock` (Mockito) creates a mock outside the Spring context — use in pure unit tests with `@ExtendWith(MockitoExtension.class)`. `@MockBean` (Spring Boot Test) creates a mock and registers it as a Spring bean in the application context, replacing any existing bean of that type — use with `@SpringBootTest` or `@WebMvcTest`.

```java
// Pure unit test — no Spring context
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {
    @Mock           ProductRepository repo;   // Mockito mock
    @InjectMocks    ProductService service;   // injects @Mock fields
}

// Spring slice test — Spring context involved
@WebMvcTest(ProductController.class)
class ProductControllerTest {
    @MockBean       ProductService service;   // Spring-managed mock
}
```

---

**Q: How do you test that a method throws an exception?**

```java
@Test
void update_whenNotFound_throwsException() {
    when(repo.findById(99L)).thenReturn(Optional.empty());

    assertThrows(ResourceNotFoundException.class,
        () -> service.update(99L, new Product()));
}

// Also verify the message
ResourceNotFoundException ex = assertThrows(
    ResourceNotFoundException.class,
    () -> service.update(99L, new Product())
);
assertThat(ex.getMessage()).contains("99");
```

---

**Q: What is Testcontainers and when do you use it?**

A: Testcontainers is a JUnit extension that spins up real Docker containers (PostgreSQL, Oracle, Kafka, Redis) for integration tests. It eliminates "works on my machine" issues with embedded test databases that behave differently from production. Use for: repository layer tests against a real DB, Kafka consumer/producer integration tests, and full slice tests. Spring Boot 3.1+ supports `@ServiceConnection` to auto-wire container config.

```java
@SpringBootTest
@Testcontainers
class ProductRepositoryIT {

    @Container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:15");

    @DynamicPropertySource
    static void configureDataSource(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

---

## 11. CI/CD — Azure DevOps

---

**Q: Walk me through a typical CI/CD pipeline for a Spring Boot microservice.**

A: **CI stage** — triggered on PR or merge to main: checkout → Java 17 tool install → `mvn verify` (compile + unit + integration tests) → SonarQube scan → Docker image build → push to Azure Container Registry (ACR). **CD stages** — deploy to dev (auto), staging (auto + smoke tests), production (manual gate approval). Secrets are never in YAML — they come from Key Vault via variable groups. Rollback is re-deploying the previous Docker image tag.

---

**Q: What is the difference between a pipeline stage, job, and step in Azure DevOps?**

A: **Stage** — a major phase (CI, Deploy Dev, Deploy Prod). Stages can have approval gates between them. **Job** — a unit of work that runs on an agent pool. A stage can have multiple parallel jobs. **Step/Task** — an individual action within a job (Maven build, Docker push, Key Vault fetch). Steps run sequentially within a job.

---

**Q: How do you prevent secrets from being exposed in a pipeline?**

A: Never hardcode secrets in YAML or `application.properties`. Use Azure Key Vault linked to a Variable Group — secrets are injected as pipeline variables at runtime and masked in logs. At application runtime, use Azure Managed Identity so the app authenticates to Key Vault without storing any credentials at all. Rotate secrets in Key Vault without redeployment.

---

**Q: What is the difference between blue-green and canary deployment?**

A: **Blue-green** — two identical environments (blue = current, green = new). Deploy to green, run tests, then switch all traffic at the load balancer in one step. Zero downtime, instant rollback. Downside: double resource cost. **Canary** — gradually shift traffic from old to new (e.g. 5% → 25% → 100%). Monitor error rate and latency at each step. Slower but lower risk and cheaper. Automated rollback if SLO is breached.

---

## 12. Docker, Kubernetes & Observability

---

**Q: What is a multi-stage Docker build and why use it?**

A: A multi-stage build uses multiple `FROM` statements in one Dockerfile. The first stage (builder) compiles the application with full JDK tools. The second stage (runtime) starts fresh with only a slim JRE and copies the compiled artifact. The final image is much smaller and has no build-time dependencies (Maven, source code, JDK).

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser              # never run as root
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

**Q: What is the difference between a liveness probe and a readiness probe in Kubernetes?**

A: **Liveness probe** — checks if the container is alive. If it fails, Kubernetes restarts the pod. Use for deadlock detection. **Readiness probe** — checks if the container is ready to serve traffic. If it fails, Kubernetes removes the pod from the Service endpoint list (no traffic). Use for startup warm-up and dependency checks. In Spring Boot, map both to Actuator health endpoints.

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 5
```

---

**Q: What is the role of Prometheus and Grafana in a microservices setup?**

A: **Prometheus** — scrapes metrics endpoints (e.g. `/actuator/prometheus`) from services at regular intervals and stores them as time-series data. **Grafana** — visualises Prometheus data as dashboards (request rate, error rate, latency, JVM heap, Kafka consumer lag). Together they form the standard observability stack. Alert rules in Prometheus trigger on thresholds (e.g. error rate > 5%, consumer lag > 1000).

Spring Boot exposes Micrometer metrics via `spring-boot-starter-actuator` + `micrometer-registry-prometheus`.

---

## 13. Behavioural / Situational

---

**Q: Tell me about a time you encountered a difficult bug in a production system. How did you resolve it?**

A: Structure your answer with STAR (Situation, Task, Action, Result). For a Java developer, a strong example involves a concurrency issue, memory leak, N+1 query discovered in prod, or a Kafka consumer falling behind. Key things to mention: how you diagnosed it (logs, metrics, profiler, SQL execution plans), what you changed, and what you put in place to prevent recurrence (monitoring alert, unit test reproducing the bug, code review checklist).

---

**Q: How do you approach designing a new microservice?**

A: Start with the domain boundary (DDD bounded context). Define the API contract first (OpenAPI spec). Identify data ownership — what DB does this service own? Identify events — what does it publish, what does it consume? Apply patterns as needed: Circuit Breaker for downstream calls, Outbox for reliable event publishing, CQRS if read/write loads differ. Consider non-functional requirements: SLA, expected TPS, data retention. Document the ADR (Architecture Decision Record) for key choices.

---

**Q: How do you handle a situation where a service you depend on is down?**

A: Apply resilience patterns: **Circuit Breaker** to fail fast and avoid cascading; **Retry with exponential backoff** for transient failures; **Fallback** returning a degraded but usable response; **Bulkhead** to isolate failures (separate thread pool per downstream). For asynchronous flows, use **Kafka** — the event is buffered in the topic until the consumer recovers. Monitor consumer lag to detect when recovery is falling behind.

---

**Q: Why do you want to work at ING Philippines specifically?**

A: Mention: the engineering-first culture (ING is known for strong technical practices), the opportunity to work on high-volume banking systems where reliability and correctness matter, the microservices and event-driven architecture (Kafka, Spring Boot) which aligns with where you want to grow, and the chance to contribute to financial inclusion in the Philippines. Be specific — reference ING's open-source contributions or their engineering blog if you've read it.

---

**Q: How do you stay current with Java and Spring Boot developments?**

A: Mention concrete sources: the official Spring Blog, Baeldung, JetBrains Java Annotated Monthly, Josh Long's YouTube channel ("Spring Tips"), following key engineers on GitHub, attending local JUG (Java User Group) meetups, and reading Spring release notes. For ING specifically, note that you've been following the Boot 3.x migration guide because of the `jakarta.*` changes.

---

## Quick Recall — One-liners for the Interview

```
Checked vs unchecked       → checked: compiler enforces; unchecked: optional; @Transactional rolls back unchecked by default
Self-invocation            → same-class call bypasses proxy → @Transactional ignored on inner method
readOnly = true            → skips Hibernate dirty checking, performance hint for read replicas
REQUIRES_NEW               → always a new independent tx; outer tx suspended; use for audit logs
Outbox pattern             → DB write + event in one tx; relay publishes to Kafka; no 2PC needed
N+1 fix                    → JOIN FETCH, @EntityGraph, or DTO projection
Stream laziness            → nothing runs until terminal op is called
flatMap vs map             → map = 1-to-1 transform; flatMap = 1-to-many + flatten
toMap duplicate key        → IllegalStateException; always add merge function
ConcurrentModificationEx   → modifying collection during for-each; fix: removeIf() or Iterator.remove()
StackOverflowError Lombok  → @Data on bidirectional @Entity; fix: @ToString(exclude = "...")
Circuit Breaker states     → CLOSED (normal) → OPEN (failing) → HALF_OPEN (testing recovery)
Kafka consumer group       → each partition assigned to exactly one consumer in a group
Exactly-once Kafka         → enable.idempotence=true + transactional.id + isolation.level=read_committed
jakarta vs javax           → Spring Boot 3.x uses jakarta.*; javax.* will not compile
@WebMvcTest vs @SpringBootTest → WebMvcTest: web layer only; SpringBootTest: full context
@Mock vs @MockBean         → @Mock: no Spring; @MockBean: registered in Spring context
Liveness vs readiness      → liveness: is it alive (restart if fails); readiness: is it ready (remove from LB if fails)
Blue-green vs canary       → blue-green: instant switch, double cost; canary: gradual shift, lower risk
```

---

*ING Philippines interview Q&A reviewer — companion to ING_Interview_Prep.md*

