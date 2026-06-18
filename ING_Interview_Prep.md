# ING Philippines — Java Developer Interview Prep

> Personal reviewer covering: Java Streams, `@Transactional`, Spring Boot REST setup, H2 database, microservices patterns, Kafka, CI/CD, and testing.

---

## Table of Contents

1. [Spring Boot Project Setup (Java 17)](#1-spring-boot-project-setup-java-17)
2. [Project Structure & REST API](#2-project-structure--rest-api)
3. [Java Streams — Core Operations](#3-java-streams--core-operations)
4. [Java Streams — Collectors](#4-java-streams--collectors)
5. [Java Streams — Optional](#5-java-streams--optional)
6. [Java Streams — Interview Patterns](#6-java-streams--interview-patterns)
7. [@Transactional — How It Works](#7-transactional--how-it-works)
8. [@Transactional — Pitfalls](#8-transactional--pitfalls)
9. [@Transactional — Rollback Rules](#9-transactional--rollback-rules)
10. [Propagation Types](#10-propagation-types)
11. [Isolation Levels](#11-isolation-levels)
12. [Microservices Design Patterns](#12-microservices-design-patterns)
13. [Kafka — Architecture & Spring Integration](#13-kafka--architecture--spring-integration)
14. [Application Security — OAuth2 & Spring Security](#14-application-security--oauth2--spring-security)
15. [Database — Hibernate, SQL, Liquibase](#15-database--hibernate-sql-liquibase)
16. [Testing — JUnit 5, Mockito, Testcontainers](#16-testing--junit-5-mockito-testcontainers)
17. [CI/CD — Azure DevOps](#17-cicd--azure-devops)
18. [Quick-Reference Cheat Sheet](#18-quick-reference-cheat-sheet)

---

## 1. Spring Boot Project Setup (Java 17)

### start.spring.io settings

| Field | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | **3.2.x** (requires Java 17 minimum) |
| Group | com.ing |
| Artifact | demo |
| Packaging | Jar |
| Java | **17** |

### Required dependencies

| Dependency | Purpose |
|---|---|
| Spring Web | Embedded Tomcat + `@RestController` |
| Spring Data JPA | Hibernate ORM, `JpaRepository` |
| H2 Database | In-memory DB, no install needed |
| Spring Boot DevTools | Hot reload (dev only) |
| Lombok | `@Data`, `@Builder`, `@RequiredArgsConstructor` |

### pom.xml key sections

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.2.6</version>
</parent>

<properties>
  <java.version>17</java.version>  <!-- MUST be 17 -->
</properties>

<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
  </dependency>
  <dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
  </dependency>
  <dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

> **Critical:** Spring Boot 3.x uses `jakarta.persistence.*` not `javax.persistence.*`. This is the #1 compile error when migrating from Boot 2.x.

```java
// WRONG — Boot 2.x / Java EE
import javax.persistence.Entity;

// CORRECT — Boot 3.x / Jakarta EE
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.validation.constraints.NotNull;
```

### application.properties (H2 + JPA)

```properties
# H2 datasource
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# H2 browser console — http://localhost:8080/h2-console
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# JPA / Hibernate
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Boot 3 quirk: run data.sql AFTER schema creation
spring.jpa.defer-datasource-initialization=true
```

### data.sql (seed data)

```sql
-- src/main/resources/data.sql
INSERT INTO product (name, category, price, active) VALUES
  ('Laptop Pro',     'Electronics', 1299.99, true),
  ('Wireless Mouse', 'Electronics',   29.99, true),
  ('Standing Desk',  'Furniture',    499.00, true),
  ('Office Chair',   'Furniture',    349.00, false),
  ('Java Book',      'Books',         54.99, true),
  ('Notebook Pack',  'Stationery',    12.50, true);
```

---

## 2. Project Structure & REST API

### Package layout

```
com.ing.demo/
├── DemoApplication.java          ← main class (generated)
├── model/
│   └── Product.java              ← @Entity
├── repository/
│   └── ProductRepository.java    ← extends JpaRepository
├── service/
│   └── ProductService.java       ← business logic + streams
└── controller/
    └── ProductController.java    ← @RestController
```

### Model — Product.java

```java
package com.ing.demo.model;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "product")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private String category;
    private Double price;
    private boolean active;
}
```

### Repository — ProductRepository.java

```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {

    // Spring Data derives SQL from method name
    List<Product> findByNameContainingIgnoreCase(String name);
    List<Product> findByCategoryAndActiveTrue(String category);

    // Custom JPQL
    @Query("SELECT p FROM Product p WHERE p.price < :maxPrice ORDER BY p.price ASC")
    List<Product> findCheaperThan(double maxPrice);
}
```

### Service — ProductService.java

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository repo;

    @Transactional(readOnly = true)
    public List<Product> getAll() { return repo.findAll(); }

    @Transactional(readOnly = true)
    public Optional<Product> getById(Long id) { return repo.findById(id); }

    @Transactional
    public Product create(Product product) { return repo.save(product); }

    @Transactional
    public Product update(Long id, Product updated) {
        return repo.findById(id).map(existing -> {
            existing.setName(updated.getName());
            existing.setCategory(updated.getCategory());
            existing.setPrice(updated.getPrice());
            existing.setActive(updated.isActive());
            return repo.save(existing);
        }).orElseThrow(() -> new RuntimeException("Product not found: " + id));
    }

    @Transactional
    public void delete(Long id) { repo.deleteById(id); }

    // Stream examples
    @Transactional(readOnly = true)
    public List<Product> getActiveByCategory(String category) {
        return repo.findAll().stream()
            .filter(p -> p.getCategory().equalsIgnoreCase(category))
            .filter(Product::isActive)
            .sorted(Comparator.comparingDouble(Product::getPrice))
            .collect(Collectors.toList());
    }

    @Transactional(readOnly = true)
    public Map<String, List<Product>> groupByCategory() {
        return repo.findAll().stream()
            .collect(Collectors.groupingBy(Product::getCategory));
    }

    @Transactional(readOnly = true)
    public Map<String, Double> avgPriceByCategory() {
        return repo.findAll().stream()
            .collect(Collectors.groupingBy(
                Product::getCategory,
                Collectors.averagingDouble(Product::getPrice)
            ));
    }

    @Transactional(readOnly = true)
    public double totalValue() {
        return repo.findAll().stream()
            .mapToDouble(Product::getPrice)
            .sum();
    }
}
```

### Controller — ProductController.java

```java
@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService service;

    @GetMapping
    public List<Product> getAll() { return service.getAll(); }

    @GetMapping("/{id}")
    public ResponseEntity<Product> getById(@PathVariable Long id) {
        return service.getById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public ResponseEntity<Product> create(@RequestBody Product product) {
        return ResponseEntity.status(HttpStatus.CREATED).body(service.create(product));
    }

    @PutMapping("/{id}")
    public ResponseEntity<Product> update(@PathVariable Long id, @RequestBody Product p) {
        try {
            return ResponseEntity.ok(service.update(id, p));
        } catch (RuntimeException e) {
            return ResponseEntity.notFound().build();
        }
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }

    @GetMapping("/category/{category}")
    public List<Product> byCategory(@PathVariable String category) {
        return service.getActiveByCategory(category);
    }

    @GetMapping("/grouped")
    public Map<String, List<Product>> grouped() { return service.groupByCategory(); }

    @GetMapping("/stats/avg-price")
    public Map<String, Double> avgPrice() { return service.avgPriceByCategory(); }
}
```

### Test with curl

```bash
# List all
curl http://localhost:8080/api/products

# Create
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Keyboard","category":"Electronics","price":89.99,"active":true}'

# Update
curl -X PUT http://localhost:8080/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop Ultra","category":"Electronics","price":1499.99,"active":true}'

# Delete
curl -X DELETE http://localhost:8080/api/products/1

# Stream endpoints
curl http://localhost:8080/api/products/category/Electronics
curl http://localhost:8080/api/products/grouped
curl http://localhost:8080/api/products/stats/avg-price
```

---

## 3. Java Streams — Core Operations

> Streams are **lazy pipelines**: source → intermediate ops → one terminal op. Nothing executes until the terminal op is called.

### Pipeline anatomy

```
source → filter() → map() → sorted() → limit() → collect()
  ↑           ↑ intermediate (lazy) ↑              ↑ terminal (triggers execution)
```

### Core intermediate operations

```java
List<Product> products = repo.findAll();

// filter — keep matching elements
List<Product> active = products.stream()
    .filter(Product::isActive)                    // method reference
    .filter(p -> p.getPrice() > 50)               // lambda
    .filter(Predicate.not(p -> p.getName().isBlank()))  // Java 11+ negation
    .collect(Collectors.toList());

// map — 1-to-1 transform (same count in/out)
List<String> names = products.stream()
    .map(Product::getName)
    .map(String::toUpperCase)
    .collect(Collectors.toList());

// flatMap — 1-to-many, flattens nested streams
// e.g. each Product has List<String> tags
List<String> allTags = products.stream()
    .flatMap(p -> p.getTags().stream())
    .distinct()
    .sorted()
    .collect(Collectors.toList());

// sorted
List<Product> byPrice = products.stream()
    .sorted(Comparator.comparingDouble(Product::getPrice))
    .collect(Collectors.toList());

List<Product> byPriceDesc = products.stream()
    .sorted(Comparator.comparingDouble(Product::getPrice).reversed())
    .collect(Collectors.toList());

// limit / skip
List<Product> top3 = products.stream()
    .sorted(Comparator.comparingDouble(Product::getPrice).reversed())
    .limit(3)
    .collect(Collectors.toList());

// Pagination: skip + limit
List<Product> page2 = products.stream()
    .sorted(Comparator.comparing(Product::getName))
    .skip(10)   // skip first page
    .limit(10)  // take second page
    .collect(Collectors.toList());

// peek — side effect for debugging (intermediate, doesn't consume)
List<Product> result = products.stream()
    .filter(Product::isActive)
    .peek(p -> log.debug("Processing: {}", p.getName()))
    .collect(Collectors.toList());
```

### Terminal operations

```java
// count
long activeCount = products.stream().filter(Product::isActive).count();

// reduce — fold into single value
double total = products.stream()
    .map(Product::getPrice)
    .reduce(0.0, Double::sum);

// findFirst / findAny — returns Optional, short-circuits
Optional<Product> first = products.stream()
    .filter(p -> p.getCategory().equals("Electronics"))
    .findFirst();

// anyMatch / allMatch / noneMatch — short-circuit booleans
boolean hasExpensive  = products.stream().anyMatch(p -> p.getPrice() > 1000);
boolean allActive     = products.stream().allMatch(Product::isActive);
boolean noneExpired   = products.stream().noneMatch(Product::isExpired);

// min / max
Optional<Product> cheapest = products.stream()
    .min(Comparator.comparingDouble(Product::getPrice));

Optional<Product> priciest = products.stream()
    .max(Comparator.comparingDouble(Product::getPrice));

// forEach — side effect terminal
products.stream().filter(Product::isActive).forEach(System.out::println);
```

### Primitive streams (avoid boxing overhead)

```java
// mapToDouble / mapToInt / mapToLong
double sum  = products.stream().mapToDouble(Product::getPrice).sum();
double avg  = products.stream().mapToDouble(Product::getPrice).average().orElse(0);
double max  = products.stream().mapToDouble(Product::getPrice).max().orElse(0);

// summaryStatistics — all in one pass
DoubleSummaryStatistics stats = products.stream()
    .mapToDouble(Product::getPrice)
    .summaryStatistics();
// stats.getSum() / .getAverage() / .getMin() / .getMax() / .getCount()

// IntStream.range / rangeClosed
IntStream.range(0, 5).forEach(System.out::println);      // 0,1,2,3,4
int sum2 = IntStream.rangeClosed(1, 100).sum();           // Gauss: 5050

// boxed() — back to Stream<T> when needed
List<Double> prices = products.stream()
    .mapToDouble(Product::getPrice)
    .boxed()
    .collect(Collectors.toList());
```

---

## 4. Java Streams — Collectors

### groupingBy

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

// Downstream: sum
Map<String, Double> totalPerCat = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.summingDouble(Product::getPrice)
    ));

// Downstream: average
Map<String, Double> avgPerCat = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.averagingDouble(Product::getPrice)
    ));

// Downstream: max per group
Map<String, Optional<Product>> maxPerCat = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.maxBy(Comparator.comparingDouble(Product::getPrice))
    ));

// Downstream: extract names only
Map<String, List<String>> namesByCat = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.mapping(Product::getName, Collectors.toList())
    ));

// Multi-level grouping
Map<String, Map<Boolean, List<Product>>> nested = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.groupingBy(Product::isActive)
    ));
```

### partitioningBy

```java
// Split into true/false — Map<Boolean, List<Product>>
Map<Boolean, List<Product>> split = products.stream()
    .collect(Collectors.partitioningBy(Product::isActive));
List<Product> active   = split.get(true);
List<Product> inactive = split.get(false);

// With downstream
Map<Boolean, Long> counts = products.stream()
    .collect(Collectors.partitioningBy(
        Product::isActive,
        Collectors.counting()
    ));

// Rule of thumb:
// partitioningBy  → when classifier is boolean (2 groups)
// groupingBy      → when there are 3+ possible groups
```

### toMap

```java
// Basic (throws on duplicate key!)
Map<Long, Product> byId = products.stream()
    .collect(Collectors.toMap(Product::getId, p -> p));

// With merge function — always add for safety
Map<String, Product> byName = products.stream()
    .collect(Collectors.toMap(
        Product::getName,
        p -> p,
        (existing, replacement) -> existing   // keep first on collision
    ));

// With specific map implementation
Map<Long, String> idToName = products.stream()
    .collect(Collectors.toMap(
        Product::getId,
        Product::getName,
        (a, b) -> a,
        LinkedHashMap::new    // insertion-ordered
    ));
```

> **Warning:** Forgetting the merge function when duplicates are possible throws `IllegalStateException: Duplicate key` at runtime.

### joining, counting, summarizing

```java
// joining
String csv     = products.stream().map(Product::getName).collect(Collectors.joining(", "));
String wrapped = products.stream().map(Product::getName).collect(Collectors.joining(", ", "[", "]"));

// counting
long total = products.stream().collect(Collectors.counting());

// summingDouble
double totalPrice = products.stream().collect(Collectors.summingDouble(Product::getPrice));

// averagingDouble
double avgPrice = products.stream().collect(Collectors.averagingDouble(Product::getPrice));

// summarizingDouble
DoubleSummaryStatistics stats = products.stream()
    .collect(Collectors.summarizingDouble(Product::getPrice));

// Unmodifiable list (Java 10+)
List<Product> immutable = products.stream()
    .filter(Product::isActive)
    .collect(Collectors.toUnmodifiableList());

// Stream.toList() shorthand (Java 16+) — also unmodifiable
List<Product> shorthand = products.stream().filter(Product::isActive).toList();
```

### teeing (Java 12+)

```java
// Two collectors in one pass — very efficient
record MinMax(Optional<Product> min, Optional<Product> max) {}

MinMax result = products.stream()
    .collect(Collectors.teeing(
        Collectors.minBy(Comparator.comparingDouble(Product::getPrice)),
        Collectors.maxBy(Comparator.comparingDouble(Product::getPrice)),
        MinMax::new
    ));

// Count active vs total in one pass
record Stats(long active, long total) {}
Stats stats = products.stream()
    .collect(Collectors.teeing(
        Collectors.filtering(Product::isActive, Collectors.counting()),
        Collectors.counting(),
        Stats::new
    ));
```

---

## 5. Java Streams — Optional

```java
Optional<Product> opt = repo.findById(1L);

// orElse — always evaluates default value
Product p1 = opt.orElse(new Product());

// orElseGet — lazy supplier, preferred when default is expensive
Product p2 = opt.orElseGet(() -> repo.findDefault());

// orElseThrow — most common in service layer
Product p3 = opt.orElseThrow(() -> new RuntimeException("Product not found"));

// map — transform if present
Optional<String> name = opt.map(Product::getName);

// flatMap — when mapper itself returns Optional
Optional<String> cat = opt.flatMap(p -> Optional.ofNullable(p.getCategory()));

// filter — keep only if condition met
Optional<Product> activeOpt = opt.filter(Product::isActive);

// ifPresent / ifPresentOrElse (Java 9+)
opt.ifPresent(p -> System.out.println("Found: " + p.getName()));
opt.ifPresentOrElse(
    p  -> System.out.println("Found: " + p.getName()),
    () -> System.out.println("Not found")
);

// Creating Optionals
Optional<String> a = Optional.of("value");           // NPE if null
Optional<String> b = Optional.ofNullable(maybeNull); // safe
Optional<String> c = Optional.empty();

// Null-safe chain in controller
return service.getById(id)
    .map(ResponseEntity::ok)
    .orElse(ResponseEntity.notFound().build());
```

---

## 6. Java Streams — Interview Patterns

```java
// Distinct by a specific field (built-in distinct() uses full object equals)
public static <T> Predicate<T> distinctByKey(Function<? super T, ?> keyExtractor) {
    Set<Object> seen = ConcurrentHashMap.newKeySet();
    return t -> seen.add(keyExtractor.apply(t));
}
List<Product> uniqueByCategory = products.stream()
    .filter(distinctByKey(Product::getCategory))
    .collect(Collectors.toList());

// Second most expensive
Optional<Product> second = products.stream()
    .sorted(Comparator.comparingDouble(Product::getPrice).reversed())
    .skip(1)
    .findFirst();

// Most expensive per category
Map<String, Optional<Product>> mostExpensive = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.maxBy(Comparator.comparingDouble(Product::getPrice))
    ));

// Flatten nested lists
List<String> allTags = products.stream()
    .flatMap(p -> p.getTags().stream())
    .distinct()
    .sorted()
    .collect(Collectors.toList());

// toMap with duplicate key merge
Map<String, Product> byName = products.stream()
    .collect(Collectors.toMap(
        Product::getName,
        p -> p,
        (existing, replacement) -> existing
    ));

// Partition then count each side
Map<Boolean, Long> activeCounts = products.stream()
    .collect(Collectors.partitioningBy(Product::isActive, Collectors.counting()));

// parallelStream — only for CPU-bound ops on large datasets (>10k elements)
// Avoid for: DB calls, I/O, stateful ops, or small collections
long count = products.parallelStream()
    .filter(p -> heavyCpuCheck(p))
    .count();
```

---

## 7. @Transactional — How It Works

Spring wraps your bean in an **AOP proxy**. External calls hit the proxy, which opens a transaction, runs your method, then commits or rolls back.

```java
// Basic usage on a service method
@Service
public class OrderService {

    @Transactional   // default: REQUIRED propagation, rollback on RuntimeException
    public Order placeOrder(OrderRequest req) {
        Order order = orderRepo.save(new Order(req));     // write 1
        paymentRepo.save(new Payment(order.getId()));     // write 2
        // If either throws RuntimeException → BOTH roll back
        return order;
    }

    @Transactional(readOnly = true)   // no dirty checking, faster
    public List<Order> getOrders(Long userId) {
        return orderRepo.findByUserId(userId);
    }
}

// Best practice: class-level readOnly, override for writes
@Service
@Transactional(readOnly = true)    // default for all methods
public class ProductService {

    @Transactional                 // overrides to read-write
    public Product create(Product p) { return repo.save(p); }

    public List<Product> getAll() { return repo.findAll(); } // inherits readOnly
}

// @Modifying on repository mutations
public interface ProductRepository extends JpaRepository<Product, Long> {

    @Modifying
    @Transactional
    @Query("UPDATE Product p SET p.active = false WHERE p.category = :cat")
    int deactivateCategory(String category);
}
```

---

## 8. @Transactional — Pitfalls

### Pitfall 1: Self-invocation (most common bug)

```java
@Service
public class ProductService {

    @Transactional
    public void createBatch(List<Product> products) {
        products.forEach(p -> create(p));  // calls THIS.create — bypasses proxy!
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void create(Product p) {
        repo.save(p);  // REQUIRES_NEW is IGNORED — no proxy interception
    }
}

// Fix option 1: extract to a separate Spring bean
// Fix option 2: self-inject the service
@Service
public class ProductService {
    @Autowired
    private ProductService self;  // injects the proxy, not 'this'

    public void createBatch(List<Product> products) {
        products.forEach(p -> self.create(p));  // proxy is now involved
    }
}
```

### Pitfall 2: @Transactional on private methods — ignored

```java
@Service
public class OrderService {

    @Transactional          // NO EFFECT — proxy can't intercept private methods
    private void doSomething() { ... }
}
// Fix: make the method public (or protected)
```

### Pitfall 3: Swallowing exceptions suppresses rollback

```java
@Transactional
public void transfer(Long from, Long to, double amount) {
    try {
        debit(from, amount);
        credit(to, amount);         // throws RuntimeException
    } catch (Exception e) {
        log.error("Transfer failed", e);
        // Exception swallowed → Spring never sees it → transaction COMMITS
    }
}

// Fix option 1: rethrow
} catch (Exception e) {
    log.error("Transfer failed", e);
    throw e;
}

// Fix option 2: mark rollback-only without throwing
} catch (Exception e) {
    log.error("Transfer failed", e);
    TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
}
```

---

## 9. @Transactional — Rollback Rules

```java
// DEFAULT: rollback on RuntimeException (unchecked) and Error
// NO rollback on checked exceptions

@Transactional
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("file missing");  // NOT rolled back by default!
}

// Force rollback on checked exception
@Transactional(rollbackFor = IOException.class)
public void process() throws IOException {
    repo.save(entity);
    throw new IOException("file missing");  // NOW rolled back
}

// Rollback on any exception
@Transactional(rollbackFor = Exception.class)
public void process() throws Exception { ... }

// No rollback for specific RuntimeException (e.g. log failed attempt to DB)
@Transactional(noRollbackFor = InsufficientFundsException.class)
public void transfer() {
    // InsufficientFundsException thrown here → COMMITS, does not rollback
}

// Manual rollback from inside the method
@Transactional
public void conditionalRollback(boolean condition) {
    repo.save(something);
    if (condition) {
        TransactionAspectSupport
            .currentTransactionStatus()
            .setRollbackOnly();
    }
}
```

---

## 10. Propagation Types

| Propagation | Existing tx? | Behaviour |
|---|---|---|
| `REQUIRED` ★ | Yes / No | Join existing, or create new. **Default.** |
| `REQUIRES_NEW` | Yes | Suspend existing, start brand new independent tx. |
| `NESTED` | Yes | Savepoint inside existing tx. Rolls back independently. |
| `MANDATORY` | No | Throws if no active tx exists. |
| `NEVER` | Yes | Throws if active tx exists. |
| `NOT_SUPPORTED` | Yes | Suspend existing, run without tx. |
| `SUPPORTS` | Yes / No | Join if exists, run without if not. |

```java
// REQUIRED (default) — most common
@Transactional(propagation = Propagation.REQUIRED)
public void outerMethod() {
    innerMethod();  // joins outer transaction
}

// REQUIRES_NEW — independent transaction
// Use case: audit log must persist even if outer tx rolls back
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void saveAuditLog(AuditEvent event) {
    auditRepo.save(event);  // committed independently
}

@Transactional
public void placeOrder(Order order) {
    orderRepo.save(order);
    auditService.saveAuditLog(new AuditEvent("ORDER_PLACED"));  // REQUIRES_NEW
    throw new RuntimeException("payment failed");
    // order is ROLLED BACK, but audit log is COMMITTED
}

// NESTED — savepoint-based
@Transactional(propagation = Propagation.NESTED)
public void optionalStep() {
    // if this throws, only rolls back to savepoint — outer tx still commits
}

// MANDATORY — caller must already have a transaction
@Transactional(propagation = Propagation.MANDATORY)
public void criticalWrite() {
    // Throws IllegalTransactionStateException if called outside a tx
}
```

---

## 11. Isolation Levels

| Isolation | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| `READ_UNCOMMITTED` | possible | possible | possible |
| `READ_COMMITTED` ★ | prevented | possible | possible |
| `REPEATABLE_READ` | prevented | prevented | possible |
| `SERIALIZABLE` | prevented | prevented | prevented |

```java
// READ_COMMITTED — Oracle default, recommended for banking
@Transactional(isolation = Isolation.READ_COMMITTED)
public BigDecimal getBalance(Long accountId) {
    return accountRepo.findBalance(accountId);
}

// REPEATABLE_READ — MySQL InnoDB default
// Same row read twice returns same data within one transaction
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void processReport() {
    List<Order> first  = orderRepo.findAll();  // snapshot taken
    doWork();
    List<Order> second = orderRepo.findAll();  // same snapshot guaranteed
}

// SERIALIZABLE — strictest, use for critical financial reports
@Transactional(isolation = Isolation.SERIALIZABLE)
public void generateAuditReport() { ... }

// Combining all attributes
@Transactional(
    readOnly    = false,
    propagation = Propagation.REQUIRED,
    isolation   = Isolation.READ_COMMITTED,
    rollbackFor = Exception.class,
    timeout     = 10    // seconds
)
public Order placeOrder(OrderRequest req) { ... }
```

> **For ING / banking:** default to `READ_COMMITTED`. Use `REPEATABLE_READ` or `SERIALIZABLE` only for batch reports or balance calculations.

---

## 12. Microservices Design Patterns

### Core patterns

| Pattern | Purpose | When to use |
|---|---|---|
| API Gateway | Single entry point, auth, routing, rate limiting | Always in microservices |
| Circuit Breaker | Stop cascading failures | External service calls |
| Saga | Distributed transactions without 2PC | Multi-service writes |
| CQRS | Separate read/write models | High-read or high-write load |
| Event Sourcing | Store events not state | Audit trail required (banking!) |
| Outbox Pattern | Atomic DB write + event publish | Reliable Kafka publishing |
| Strangler Fig | Migrate monolith incrementally | Legacy modernisation |

### Circuit Breaker (Resilience4j)

```java
// States: CLOSED (normal) → OPEN (failing) → HALF_OPEN (testing recovery)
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
# application.yml
resilience4j.circuitbreaker.instances.paymentService:
  sliding-window-size: 10
  failure-rate-threshold: 50
  wait-duration-in-open-state: 10s
  permitted-number-of-calls-in-half-open-state: 3
```

### Outbox Pattern (reliable event publishing)

```java
@Transactional
public Order placeOrder(OrderRequest req) {
    Order order = orderRepo.save(new Order(req));

    // Write event to outbox IN THE SAME TRANSACTION
    OutboxEvent event = new OutboxEvent("ORDER_PLACED", toJson(order));
    outboxRepo.save(event);

    // A separate relay process (Debezium / scheduler) publishes to Kafka
    // If Kafka is down, the outbox record stays until relay succeeds
    return order;
}
```

### Saga pattern

```java
// Choreography-based Saga via Kafka events
@KafkaListener(topics = "order-created")
public void onOrderCreated(OrderCreatedEvent event) {
    try {
        paymentService.reserve(event.getOrderId(), event.getAmount());
        kafkaTemplate.send("payment-reserved", new PaymentReservedEvent(event.getOrderId()));
    } catch (InsufficientFundsException e) {
        kafkaTemplate.send("payment-failed", new PaymentFailedEvent(event.getOrderId()));
        // Triggers compensating transaction in order service
    }
}
```

---

## 13. Kafka — Architecture & Spring Integration

### Key concepts

| Concept | Description |
|---|---|
| Topic | Logical channel for messages |
| Partition | Subdivision of a topic; unit of parallelism |
| Offset | Position of a message within a partition |
| Consumer Group | Partitions distributed across consumers in group |
| Replication Factor | Copies of each partition across brokers |
| Producer | Writes messages to topics |
| Consumer | Reads messages from topics |

### application.yml

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all                     # wait for all replicas
      enable-idempotence: true      # exactly-once at producer level
    consumer:
      group-id: my-service-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      isolation-level: read_committed   # for exactly-once semantics
```

### Producer

```java
@Service
@RequiredArgsConstructor
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void publishOrderCreated(Order order) {
        OrderEvent event = new OrderEvent(order.getId(), "ORDER_CREATED", order);
        kafkaTemplate.send("orders", order.getId().toString(), event)
            .whenComplete((result, ex) -> {
                if (ex != null) log.error("Failed to publish", ex);
                else log.info("Published to partition {}", result.getRecordMetadata().partition());
            });
    }
}
```

### Consumer

```java
@Component
@RequiredArgsConstructor
public class OrderEventConsumer {

    @KafkaListener(
        topics = "orders",
        groupId = "payment-service-group",
        concurrency = "3"   // 3 consumer threads (≤ partition count)
    )
    public void onOrderCreated(
            @Payload OrderEvent event,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            @Header(KafkaHeaders.OFFSET) long offset) {

        log.info("Received order {} from partition {} offset {}", event.getOrderId(), partition, offset);
        paymentService.processPayment(event);
    }
}
```

### Dead Letter Topic (DLT) error handling

```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<?, ?> kafkaTemplate) {
    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(kafkaTemplate);  // publishes to orders.DLT

    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
    backOff.setInitialInterval(1000);
    backOff.setMultiplier(2.0);

    return new DefaultErrorHandler(recoverer, backOff);
}
```

### Exactly-once semantics

| Level | Config | Description |
|---|---|---|
| At-most-once | `acks=0` | Fire and forget, may lose messages |
| At-least-once | `acks=all` + retry | Retries on failure, may duplicate |
| Exactly-once | `enable.idempotence=true` + `transactional.id` | No loss, no duplicates |

```java
// Exactly-once producer
@Bean
public KafkaTemplate<String, Object> exactlyOnceTemplate(
        ProducerFactory<String, Object> pf) {
    ((DefaultKafkaProducerFactory<?, ?>) pf).setTransactionIdPrefix("order-tx-");
    return new KafkaTemplate<>(pf);
}
```

---

## 14. Application Security — OAuth2 & Spring Security

### Spring Security 6 configuration (Boot 3.x)

```java
// WebSecurityConfigurerAdapter is REMOVED in Spring Security 6
// Use SecurityFilterChain bean instead

@Configuration
@EnableWebSecurity
@EnableMethodSecurity   // enables @PreAuthorize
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
            .sessionManagement(session -> session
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

### Method-level security

```java
@RestController
public class OrderController {

    @GetMapping("/api/orders/{id}")
    @PreAuthorize("hasRole('USER') or hasRole('ADMIN')")
    public Order getOrder(@PathVariable Long id) { ... }

    @DeleteMapping("/api/orders/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public void deleteOrder(@PathVariable Long id) { ... }

    @GetMapping("/api/orders/my")
    @PreAuthorize("#userId == authentication.principal.subject")
    public List<Order> myOrders(@RequestParam String userId) { ... }
}
```

### OAuth2 flows

| Flow | Use case |
|---|---|
| Authorization Code + PKCE | User-facing web/mobile apps |
| Client Credentials | Service-to-service (no user) |
| Device Code | CLI tools, smart devices |

### Azure Key Vault integration

```yaml
# application.yml — never hardcode secrets
spring:
  cloud:
    azure:
      keyvault:
        secret:
          endpoint: https://my-vault.vault.azure.net/
          # Uses Managed Identity — no credentials stored in config
```

```java
// Reference Key Vault secret like a normal Spring property
@Value("${db-password}")       // resolved from Key Vault at startup
private String dbPassword;
```

---

## 15. Database — Hibernate, SQL, Liquibase

### N+1 problem and solutions

```java
// PROBLEM: N+1 — 1 query for orders, N queries for each customer
List<Order> orders = orderRepo.findAll();
orders.forEach(o -> System.out.println(o.getCustomer().getName())); // N extra queries!

// FIX 1: JOIN FETCH in JPQL
@Query("SELECT o FROM Order o JOIN FETCH o.customer")
List<Order> findAllWithCustomer();

// FIX 2: @EntityGraph
@EntityGraph(attributePaths = {"customer", "items"})
List<Order> findAll();

// FIX 3: Batch fetching
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.LAZY)
    @BatchSize(size = 20)   // fetch 20 customers per query instead of 1
    private Customer customer;
}

// FIX 4: DTO projection (most efficient — no entity overhead)
@Query("SELECT new com.ing.demo.dto.OrderSummary(o.id, c.name) " +
       "FROM Order o JOIN o.customer c")
List<OrderSummary> findOrderSummaries();
```

### Useful SQL (Oracle syntax)

```sql
-- Top 5 customers by transaction amount in last 30 days
SELECT c.customer_id, c.name, SUM(t.amount) AS total
FROM customers c
JOIN transactions t ON c.customer_id = t.customer_id
WHERE t.txn_date >= SYSDATE - 30
GROUP BY c.customer_id, c.name
ORDER BY total DESC
FETCH FIRST 5 ROWS ONLY;   -- Oracle uses FETCH FIRST, not LIMIT

-- Window function: rank customers by spend per region
SELECT
    customer_id,
    region,
    total_spend,
    RANK() OVER (PARTITION BY region ORDER BY total_spend DESC) AS region_rank
FROM customer_stats;

-- CTE for readability
WITH monthly_totals AS (
    SELECT customer_id, SUM(amount) AS total
    FROM transactions
    WHERE EXTRACT(MONTH FROM txn_date) = EXTRACT(MONTH FROM SYSDATE)
    GROUP BY customer_id
)
SELECT c.name, mt.total
FROM customers c
JOIN monthly_totals mt ON c.customer_id = mt.customer_id
ORDER BY mt.total DESC;
```

### Liquibase

```yaml
# src/main/resources/db/changelog/db.changelog-master.yaml
databaseChangeLog:
  - include:
      file: db/changelog/changes/001-create-product-table.yaml
  - include:
      file: db/changelog/changes/002-add-sku-column.yaml
```

```yaml
# 001-create-product-table.yaml
databaseChangeLog:
  - changeSet:
      id: 001
      author: dev-team
      changes:
        - createTable:
            tableName: product
            columns:
              - column:
                  name: id
                  type: BIGINT
                  autoIncrement: true
                  constraints:
                    primaryKey: true
              - column:
                  name: name
                  type: VARCHAR(255)
                  constraints:
                    nullable: false
              - column:
                  name: price
                  type: DECIMAL(10,2)
              - column:
                  name: active
                  type: BOOLEAN
                  defaultValueBoolean: true
```

```properties
# application.properties
spring.liquibase.change-log=classpath:db/changelog/db.changelog-master.yaml
spring.jpa.hibernate.ddl-auto=validate   # let Liquibase manage schema, not Hibernate
```

> **Rule:** Never modify a changeSet after it has been deployed. Add a new one instead.

---

## 16. Testing — JUnit 5, Mockito, Testcontainers

### Unit test with Mockito

```java
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock
    private ProductRepository repo;

    @InjectMocks
    private ProductService service;

    @Test
    void getActiveByCategory_returnsOnlySortedActiveProducts() {
        List<Product> mockData = List.of(
            Product.builder().name("Laptop").category("Electronics")
                   .price(999.0).active(true).build(),
            Product.builder().name("Mouse").category("Electronics")
                   .price(29.0).active(false).build(),
            Product.builder().name("Keyboard").category("Electronics")
                   .price(89.0).active(true).build()
        );
        when(repo.findAll()).thenReturn(mockData);

        List<Product> result = service.getActiveByCategory("Electronics");

        assertThat(result).hasSize(2);
        assertThat(result.get(0).getName()).isEqualTo("Keyboard"); // sorted by price asc
        assertThat(result.get(1).getName()).isEqualTo("Laptop");
        verify(repo, times(1)).findAll();
    }

    @Test
    void getById_whenNotFound_returnsEmpty() {
        when(repo.findById(99L)).thenReturn(Optional.empty());

        Optional<Product> result = service.getById(99L);

        assertThat(result).isEmpty();
    }

    @Test
    void update_whenProductNotFound_throwsException() {
        when(repo.findById(1L)).thenReturn(Optional.empty());

        assertThrows(RuntimeException.class,
            () -> service.update(1L, new Product()));
    }
}
```

### Controller slice test

```java
@WebMvcTest(ProductController.class)
class ProductControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private ProductService service;

    @Test
    void getAll_returns200WithList() throws Exception {
        when(service.getAll()).thenReturn(List.of(
            Product.builder().id(1L).name("Laptop").price(999.0).active(true).build()
        ));

        mockMvc.perform(get("/api/products"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$[0].name").value("Laptop"))
            .andExpect(jsonPath("$[0].price").value(999.0));
    }

    @Test
    void getById_whenNotFound_returns404() throws Exception {
        when(service.getById(99L)).thenReturn(Optional.empty());

        mockMvc.perform(get("/api/products/99"))
            .andExpect(status().isNotFound());
    }
}
```

### Integration test with Testcontainers

```java
@SpringBootTest
@Testcontainers
class ProductRepositoryIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
        .withDatabaseName("testdb");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private ProductRepository repo;

    @Test
    void save_andFindById_works() {
        Product saved = repo.save(Product.builder()
            .name("Test").category("Test").price(9.99).active(true).build());

        Optional<Product> found = repo.findById(saved.getId());
        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("Test");
    }
}
```

### Test pyramid

```
       /\         ← E2E / Contract tests (fewest, slowest)
      /  \           Pact, Cucumber, RestAssured
     /----\
    /      \      ← Integration tests (middle)
   /        \       @SpringBootTest, Testcontainers, @DataJpaTest
  /----------\
 /            \   ← Unit tests (most, fastest)
/              \    JUnit 5 + Mockito, no Spring context
```

---

## 17. CI/CD — Azure DevOps

### Typical pipeline flow

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include: [main, develop]
  paths:
    exclude: ['*.md']

pool:
  vmImage: 'ubuntu-latest'

stages:
  - stage: CI
    jobs:
      - job: Build
        steps:
          - task: JavaToolInstaller@0
            inputs:
              versionSpec: '17'
              jdkArchitectureOption: 'x64'

          - task: Maven@3
            displayName: 'Build & Test'
            inputs:
              mavenPomFile: 'pom.xml'
              goals: 'verify'
              options: '-Dmaven.test.failure.ignore=false'

          - task: SonarQubePrepare@5
            inputs:
              SonarQube: 'SonarQube'
              scannerMode: 'Other'

          - task: Docker@2
            displayName: 'Build & Push Docker image'
            inputs:
              command: buildAndPush
              repository: 'my-service'
              dockerfile: 'Dockerfile'
              containerRegistry: 'ACR-connection'
              tags: '$(Build.BuildId)'

  - stage: Deploy_Dev
    dependsOn: CI
    jobs:
      - deployment: DeployDev
        environment: 'development'
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureKeyVault@2
                  inputs:
                    azureSubscription: 'Azure-SP'
                    KeyVaultName: 'my-keyvault'
                    SecretsFilter: 'db-password,kafka-password'

                - task: KubernetesManifest@0
                  inputs:
                    action: deploy
                    manifests: 'k8s/deployment.yml'
```

### Key Azure DevOps concepts

| Concept | Purpose |
|---|---|
| Pipeline | YAML-defined CI/CD workflow |
| Stage | Major phase (CI, Deploy Dev, Deploy Prod) |
| Job | Unit of work running on an agent |
| Step / Task | Individual action (Maven, Docker, etc.) |
| Variable Group | Shared variables across pipelines |
| Key Vault link | Link variable group to Azure Key Vault for secrets |
| Environment | Named deployment target with approvals/gates |
| Service Connection | Auth to Azure, Docker registry, Kubernetes |

### Dockerfile (multi-stage, Java 17)

```dockerfile
# Stage 1: Build
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn package -DskipTests

# Stage 2: Runtime (slim image)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser                          # never run as root
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## 18. Quick-Reference Cheat Sheet

### Stream pipeline — lazy until terminal op

```
source       → list.stream(), Stream.of(), Arrays.stream()
intermediate → filter, map, flatMap, sorted, limit, skip, distinct, peek
terminal     → collect, count, reduce, findFirst, anyMatch, forEach, min, max
```

### Most-used Collectors

| Collector | Returns |
|---|---|
| `toList()` | `List<T>` (modifiable) |
| `toList()` (Java 16 method) | `List<T>` (unmodifiable) |
| `toSet()` | `Set<T>` |
| `toMap(k, v)` | `Map<K,V>` (throws on dup key) |
| `toMap(k, v, merge)` | `Map<K,V>` (safe) |
| `groupingBy(fn)` | `Map<K, List<V>>` |
| `groupingBy(fn, downstream)` | `Map<K, R>` |
| `partitioningBy(pred)` | `Map<Boolean, List<V>>` |
| `joining(delim)` | `String` |
| `counting()` | `Long` |
| `averagingDouble(fn)` | `Double` |
| `summingDouble(fn)` | `Double` |
| `summarizingDouble(fn)` | `DoubleSummaryStatistics` |
| `teeing(c1, c2, merge)` | `R` (Java 12+) |

### @Transactional quick reference

| Attribute | Default | Common override |
|---|---|---|
| `propagation` | `REQUIRED` | `REQUIRES_NEW` for audit logs |
| `isolation` | DB default | `READ_COMMITTED` for banking |
| `readOnly` | `false` | `true` for all read methods |
| `rollbackFor` | `RuntimeException` | `Exception.class` to catch all |
| `noRollbackFor` | none | Custom business exceptions |
| `timeout` | -1 (no limit) | `5` to `30` seconds |

### Propagation decision tree

```
Need a transaction?
├── Yes, join existing or create → REQUIRED (default)
├── Yes, must be brand new       → REQUIRES_NEW
├── Yes, savepoint only          → NESTED
├── Caller MUST have one         → MANDATORY
├── Must NOT have one            → NEVER
├── Run without if exists        → NOT_SUPPORTED
└── Optional                     → SUPPORTS
```

### Rollback rule

```
@Transactional rolls back on:     RuntimeException, Error
Does NOT roll back on:            checked Exception (by default)
Override with:                    rollbackFor = IOException.class
Suppress rollback with:           noRollbackFor = MyBusinessException.class
```

### Spring Security 6 changes from 5

| Spring Security 5 (Boot 2.x) | Spring Security 6 (Boot 3.x) |
|---|---|
| Extend `WebSecurityConfigurerAdapter` | Use `SecurityFilterChain` bean |
| `http.authorizeRequests()` | `http.authorizeHttpRequests()` |
| `antMatchers()` | `requestMatchers()` |
| Lambda DSL optional | Lambda DSL mandatory |
| `javax.servlet` | `jakarta.servlet` |

### Interview talking points

- Always use constructor injection (`@RequiredArgsConstructor`) over field injection
- `@Transactional` only works via proxy — self-invocation bypasses it
- `readOnly = true` tells Hibernate to skip dirty checking
- `REQUIRES_NEW` is ideal for audit logs that must survive rollback
- Kafka consumer groups: each partition goes to exactly one consumer per group
- Outbox pattern = atomic DB write + reliable event delivery without 2PC
- Saga pattern replaces distributed transactions in microservices
- N+1 problem: fix with `JOIN FETCH`, `@EntityGraph`, or DTO projections
- Spring Boot 3.x minimum is Java 17; all imports changed to `jakarta.*`

---

*Generated for ING Philippines technical interview preparation*
