# ING Retail Tech PH — Backend Engineer Interview Guide
## Wednesday 10:00 AM – 12:00 PM (2 Hours)

> Complete Q&A with model answers, live coding templates, and time-block strategy.
> Read this Tuesday night. Scan the Quick Recall section Wednesday morning.

---

## Table of Contents

1. [Interview Time Map](#1-interview-time-map)
2. [Your 2-Minute Introduction](#2-your-2-minute-introduction)
3. [Java & Spring Boot Q&A](#3-java--spring-boot-qa)
4. [REST API Design Q&A](#4-rest-api-design-qa)
5. [Testing & TDD Q&A](#5-testing--tdd-qa)
6. [Database & JPA Q&A](#6-database--jpa-qa)
7. [CI/CD & DevOps Q&A](#7-cicd--devops-qa)
8. [Security Q&A](#8-security-qa)
9. [Microservices Q&A](#9-microservices-qa)
10. [Agile & Squad Q&A](#10-agile--squad-qa)
11. [Behavioral Q&A](#11-behavioral-qa)
12. [Live Coding — Transfer Feature](#12-live-coding--transfer-feature)
13. [Questions to Ask Them](#13-questions-to-ask-them)
14. [Tuesday Night Checklist](#14-tuesday-night-checklist)
15. [Wednesday Morning Checklist](#15-wednesday-morning-checklist)
16. [Quick Recall — One Page](#16-quick-recall--one-page)

---

## 1. Interview Time Map

```
10:00 – 10:15   (15 min)   Introductions & your background
10:15 – 10:45   (30 min)   Technical Q&A — Java, Spring Boot, REST, Testing
10:45 – 11:15   (30 min)   Live coding or system design
11:15 – 11:40   (25 min)   Behavioral / Agile / squad collaboration
11:40 – 12:00   (20 min)   Your questions to them + wrap up
```

**Mental model for the 2 hours:**
- First hour = prove you can build it correctly
- Second hour = prove you're someone they want to work with daily

---

## 2. Your 2-Minute Introduction

**Say this. Practice it out loud tonight.**

```
"I'm Francis, a backend Java developer with 12 years of experience.
I started as a Senior Java Developer at TELUS International Philippines
and have grown into a full-stack role, with my core strength firmly
on the backend — Java, Spring Boot, microservices, and event-driven
architecture with Kafka.

Most recently I've been the primary maintainer of our legacy backend
applications while also picking up frontend delivery responsibilities
when our frontend team was rolled off the project — which I covered
using modern tooling including AI-assisted development. That experience
taught me a lot about owning outcomes end to end, not just my lane.

What draws me to ING Retail Tech specifically is the squad model and
the opportunity to work on consumer-facing systems at real scale,
where reliability and correctness genuinely matter. I'm looking for
an environment where I can contribute at a senior level — both in
delivery and in helping the team grow."
```

**Why this works:**
- Leads with experience and strength
- Reframes frontend exposure as adaptability and ownership
- Shows you researched ING's squad model specifically
- Ends with contribution, not just "I want a job"

---

## 3. Java & Spring Boot Q&A

---

**Q: What Java version are you most comfortable with and what features do you use daily?**

A: "Java 17 is my primary working version. The features I reach for most in production code are records for immutable DTOs — they eliminate a lot of boilerplate without Lombok for simple data carriers. Pattern matching for instanceof cleaned up a lot of defensive casting code. Text blocks made SQL and JSON in tests much more readable. And switch expressions with arrow syntax replaced a lot of verbose switch-case blocks.

At the foundation though, the Java 8 features are still what I use most day to day — streams, lambdas, Optional, and CompletableFuture for async work. Those are in almost every method I write."

```java
// Features I use daily — Java 17
public record TransferRequest(
    Long fromAccountId,
    Long toAccountId,
    BigDecimal amount
) {}

// Pattern matching instanceof
if (exception instanceof InsufficientFundsException ife) {
    log.warn("Insufficient funds: available={}", ife.getAvailable());
}

// Text block for test data
String requestBody = """
    {
      "fromAccountId": 1,
      "toAccountId": 2,
      "amount": 100.00
    }
    """;

// Switch expression
String label = switch (account.getStatus()) {
    case ACTIVE   -> "Active";
    case FROZEN   -> "Frozen";
    case CLOSED   -> "Closed";
};
```

---

**Q: How does Spring Boot auto-configuration work?**

A: "Spring Boot scans the classpath at startup and automatically configures beans based on what's present — that's the 'convention over configuration' principle. For example, if H2 is on the classpath, Spring Boot auto-configures an in-memory DataSource. If Spring Web is present, it sets up an embedded Tomcat.

Under the hood it uses `@Conditional` annotations — `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty` — to decide whether each auto-configuration applies. You can always override any auto-configured bean by declaring your own `@Bean` of the same type, and Spring backs off automatically. The list of auto-configurations is in `spring.factories` or `AutoConfiguration.imports` in Boot 3.x."

---

**Q: Explain `@Transactional` — what does it actually do under the hood?**

A: "Spring creates an AOP proxy around the bean. When an external caller invokes a `@Transactional` method, the proxy intercepts the call, opens a database transaction, runs the actual method, then commits or rolls back based on outcome.

The key word is 'external' — if you call a `@Transactional` method from another method in the same class, the call goes directly to `this`, not through the proxy, so the annotation is silently ignored. That's the self-invocation problem and it's the most common `@Transactional` bug I've seen in production.

By default it rolls back on RuntimeException and Error, but not on checked exceptions — you need `rollbackFor = IOException.class` explicitly for those. And `readOnly = true` tells Hibernate to skip dirty checking, which gives a meaningful performance improvement on read-heavy paths."

```java
// What I always do in a service class:
@Service
@Transactional(readOnly = true)     // default for all methods
public class AccountService {

    @Transactional                  // overrides to read-write for mutations
    public Account create(CreateAccountRequest req) {
        return repo.save(new Account(req));
    }

    public Optional<Account> findById(Long id) {
        return repo.findById(id);   // inherits readOnly = true
    }
}
```

---

**Q: What is the difference between `@Bean`, `@Component`, `@Service`, and `@Repository`?**

A: "`@Bean` is method-level inside a `@Configuration` class — you control object construction explicitly, useful for third-party classes you can't annotate. The others are class-level and work through component scanning.

`@Component` is the base annotation. `@Service` and `@Repository` are semantic specialisations — Spring treats them identically for scanning, but `@Repository` adds one extra behaviour: it enables automatic translation of database exceptions into Spring's `DataAccessException` hierarchy, so you don't have to deal with raw `SQLException` in your service code. I use `@Service` for business logic and `@Repository` on anything that touches the database."

---

**Q: How does Spring Boot handle application configuration across environments?**

A: "Spring Boot uses a layered property system. I typically structure it as `application.yml` for shared defaults, then `application-dev.yml`, `application-staging.yml`, `application-prod.yml` for environment-specific overrides. The active profile is set via the `SPRING_PROFILES_ACTIVE` environment variable — never hardcoded.

For secrets specifically — database passwords, API keys — I never put them in any properties file. In an Azure environment like ING's, those come from Azure Key Vault via a variable group in the pipeline, injected as environment variables at runtime. The application just reads `${db.password}` and doesn't care where it came from."

```yaml
# application.yml — shared defaults
spring:
  application:
    name: retail-account-service
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

# application-dev.yml — dev overrides
spring:
  datasource:
    url: jdbc:h2:mem:testdb
  h2:
    console:
      enabled: true
  jpa:
    show-sql: true

# application-prod.yml — production
spring:
  datasource:
    url: ${DB_URL}          # from Key Vault / environment variable
```

---

**Q: What is Spring AOP and where do you use it?**

A: "AOP lets you separate cross-cutting concerns from business logic. Spring implements it with proxies — either JDK dynamic proxies for interfaces or CGLIB proxies for classes. You define an Aspect with advice that runs at specific join points matched by a pointcut expression.

In practice I use it for audit logging — capturing who called what with what parameters — and for performance monitoring, wrapping service methods to record execution time. `@Transactional` itself is Spring AOP under the hood, which is why self-invocation breaks it."

```java
@Aspect
@Component
@Slf4j
public class AuditAspect {

    @Around("@annotation(com.ing.annotation.Auditable)")
    public Object audit(ProceedingJoinPoint pjp) throws Throwable {
        String method = pjp.getSignature().toShortString();
        long start = System.currentTimeMillis();
        try {
            Object result = pjp.proceed();
            log.info("SUCCESS: {} completed in {}ms",
                method, System.currentTimeMillis() - start);
            return result;
        } catch (Exception e) {
            log.error("FAILED: {} threw {}", method, e.getClass().getSimpleName());
            throw e;
        }
    }
}
```

---

**Q: How do you handle exceptions globally in a Spring Boot application?**

A: "I use `@RestControllerAdvice` — a combination of `@ControllerAdvice` and `@ResponseBody`. It catches exceptions from any controller and maps them to consistent HTTP responses. I always have at least four handlers: one for entity not found mapping to 404, one for validation failures mapping to 400 with field-level error details, one for business exceptions mapping to 422, and a catch-all for unexpected exceptions mapping to 500. The catch-all always logs the full stack trace so nothing silently disappears."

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

    @ExceptionHandler(InsufficientFundsException.class)
    @ResponseStatus(HttpStatus.UNPROCESSABLE_ENTITY)
    public ErrorResponse handleFunds(InsufficientFundsException e) {
        return new ErrorResponse("INSUFFICIENT_FUNDS", e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception e) {
        log.error("Unhandled exception", e);
        return new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred");
    }
}

public record ErrorResponse(String code, String message, Instant timestamp) {
    public ErrorResponse(String code, String message) {
        this(code, message, Instant.now());
    }
}
```

---

## 4. REST API Design Q&A

---

**Q: What makes an API truly RESTful?**

A: "REST is more than just using HTTP. A truly RESTful API follows a few key constraints. Resources are identified by URIs — `/api/v1/accounts/123`, not `/getAccountById?id=123`. HTTP verbs carry semantic meaning — GET for reading, POST for creating, PUT for full update, PATCH for partial update, DELETE for removal. The API is stateless — every request is self-contained, no server-side session. And responses use proper HTTP status codes so clients can handle outcomes programmatically without parsing response bodies."

```java
@RestController
@RequestMapping("/api/v1/accounts")
public class AccountController {

    @GetMapping                          // GET /api/v1/accounts
    public Page<AccountDTO> getAll(Pageable pageable) { ... }

    @GetMapping("/{id}")                 // GET /api/v1/accounts/123
    public ResponseEntity<AccountDTO> getById(@PathVariable Long id) { ... }

    @PostMapping                         // POST /api/v1/accounts → 201
    public ResponseEntity<AccountDTO> create(@RequestBody @Valid CreateAccountRequest req) {
        AccountDTO created = service.create(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}").buildAndExpand(created.getId()).toUri();
        return ResponseEntity.created(location).body(created);
    }

    @PutMapping("/{id}")                 // PUT /api/v1/accounts/123 → 200
    public ResponseEntity<AccountDTO> update(
            @PathVariable Long id, @RequestBody @Valid UpdateAccountRequest req) {
        return ResponseEntity.ok(service.update(id, req));
    }

    @DeleteMapping("/{id}")              // DELETE /api/v1/accounts/123 → 204
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

**Q: What HTTP status code do you return when a transfer fails due to insufficient funds?**

A: "422 Unprocessable Entity. The request itself is valid — it's well-formed JSON, it passes validation, the accounts exist — but the business rule cannot be satisfied. 400 Bad Request would be wrong because the request isn't malformed. 409 Conflict is for resource state conflicts like duplicate creation. 422 is the correct semantic for 'the request is understood but the business rule failed.'"

---

**Q: How do you version a REST API without breaking existing clients?**

A: "URI versioning is the most common and explicit approach — `/api/v1/accounts` and `/api/v2/accounts` coexist, clients opt in to the new version on their own timeline. I prefer this over header-based versioning because it's visible in logs, easy to route at the API Gateway level, and simple to test with curl.

In Spring Boot I'd either use separate controller classes annotated with different `@RequestMapping` prefixes, or use a request mapping that includes the version. The old version stays live until all consumers have migrated, then it's deprecated with a `Sunset` response header giving a removal date before it's actually removed."

---

**Q: How do you document a REST API?**

A: "OpenAPI 3.0 via SpringDoc — it generates a live Swagger UI from annotations on your controllers and DTOs. I treat the OpenAPI spec as a contract, not documentation — it's generated from code so it's always accurate, and I share it with frontend colleagues early so they can develop against the contract before the backend is finished. For more mature setups I'd add Pact for consumer-driven contract testing, where the frontend defines exactly what it needs from each endpoint and the backend CI pipeline verifies it's satisfied."

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

```java
// Swagger UI available at: http://localhost:8080/swagger-ui.html
@Operation(summary = "Transfer funds between accounts")
@ApiResponses({
    @ApiResponse(responseCode = "204", description = "Transfer successful"),
    @ApiResponse(responseCode = "400", description = "Invalid request"),
    @ApiResponse(responseCode = "422", description = "Insufficient funds")
})
@PostMapping("/transfers")
public ResponseEntity<Void> transfer(@RequestBody @Valid TransferRequest req) { ... }
```

---

## 5. Testing & TDD Q&A

---

**Q: What does TDD mean to you in practice — not in theory?**

A: "In practice TDD means I write the test before I write the class. It sounds like extra work but it actually forces better design — because if a class is hard to test, it's usually because it has too many responsibilities or too many dependencies. The pain of writing the test is a signal to refactor the design.

My flow is: write a failing test that describes the behaviour I want, run it to confirm it fails for the right reason, write the minimum code to make it pass, then refactor without breaking the test. The test becomes the specification — when requirements change, the test changes first.

In a squad setting I also write tests before demoing to the PO. If the test passes, the behaviour is correct. If the PO says it's wrong, we update the test to match the correct behaviour and then fix the code."

---

**Q: What is the difference between `@WebMvcTest`, `@DataJpaTest`, and `@SpringBootTest`?**

A: "They control how much of the Spring context is loaded — and therefore how fast the test runs.

`@WebMvcTest` loads only the web layer — controllers, filters, advice. No database, no service beans — those are `@MockBean`s. Use it for testing HTTP semantics: status codes, request mapping, validation, serialization.

`@DataJpaTest` loads only the JPA layer — repositories, entities, with an in-memory H2 database. No web layer. Use it for testing repository queries and custom JPQL.

`@SpringBootTest` loads the full application context — everything. It's the most realistic but also the slowest. Use it sparingly for true end-to-end integration tests. Most tests should be one of the two slices above."

```java
// @WebMvcTest — fastest, tests HTTP layer only
@WebMvcTest(AccountController.class)
class AccountControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean AccountService service;    // service is mocked

    @Test
    void getById_returns404_whenAccountNotFound() throws Exception {
        when(service.findById(99L)).thenReturn(Optional.empty());

        mockMvc.perform(get("/api/v1/accounts/99"))
            .andExpect(status().isNotFound());
    }

    @Test
    void create_returns400_whenAmountIsNegative() throws Exception {
        String invalidBody = """
            {"fromAccountId": 1, "toAccountId": 2, "amount": -100}
            """;
        mockMvc.perform(post("/api/v1/accounts")
            .contentType(MediaType.APPLICATION_JSON)
            .content(invalidBody))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.amount").exists());
    }
}

// @DataJpaTest — tests repository queries against real H2
@DataJpaTest
class AccountRepositoryTest {
    @Autowired AccountRepository repo;

    @Test
    void findByCustomerId_returnsOnlyMatchingAccounts() {
        repo.save(Account.builder().customerId(42L).build());
        repo.save(Account.builder().customerId(99L).build());

        List<Account> results = repo.findByCustomerId(42L);

        assertThat(results).hasSize(1);
        assertThat(results.get(0).getCustomerId()).isEqualTo(42L);
    }
}
```

---

**Q: What is the difference between `@Mock` and `@MockBean`?**

A: "`@Mock` is pure Mockito — creates a mock object with no Spring involvement. Use it in unit tests annotated with `@ExtendWith(MockitoExtension.class)`. It's fast because no Spring context starts.

`@MockBean` is Spring Boot Test — creates a Mockito mock AND registers it as a bean in the Spring application context, replacing any existing bean of that type. Use it with `@WebMvcTest` or `@SpringBootTest` where Spring needs to inject it into controllers or other beans."

---

**Q: How do you test a service method that calls an external REST API?**

A: "I mock the client in the unit test with Mockito. For integration tests where I want to test the actual HTTP behavior without calling a real external service, I use WireMock — it spins up a local HTTP server that responds to configured request patterns. This gives me confidence that my HTTP client is correctly serializing/deserializing requests without requiring a real external dependency."

```java
// Unit test — mock the client
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {
    @Mock ExternalPaymentClient client;
    @InjectMocks PaymentService service;

    @Test
    void processPayment_whenGatewaySucceeds_returnsConfirmation() {
        when(client.charge(any())).thenReturn(new GatewayResponse("TXN-123", "SUCCESS"));
        PaymentConfirmation result = service.processPayment(new PaymentRequest(...));
        assertThat(result.getTransactionId()).isEqualTo("TXN-123");
    }
}

// Integration test — WireMock simulates the real HTTP server
@SpringBootTest
@AutoConfigureWireMock(port = 0)
class PaymentServiceIntegrationTest {

    @Autowired PaymentService service;

    @Test
    void processPayment_callsGatewayWithCorrectPayload() {
        stubFor(post(urlEqualTo("/gateway/charge"))
            .willReturn(okJson("""
                {"transactionId": "TXN-456", "status": "SUCCESS"}
                """)));

        PaymentConfirmation result = service.processPayment(new PaymentRequest(...));
        assertThat(result.getTransactionId()).isEqualTo("TXN-456");

        verify(postRequestedFor(urlEqualTo("/gateway/charge")));
    }
}
```

---

## 6. Database & JPA Q&A

---

**Q: What is the N+1 query problem and how do you fix it?**

A: "N+1 happens when loading N parent entities triggers N additional queries to load each one's child association — instead of fetching everything in one JOIN. At retail banking scale with thousands of customers, this kills performance.

I fix it with JOIN FETCH in JPQL for collections, `@EntityGraph` when I want to declare the fetch plan on the repository method, or DTO projections when I only need specific fields — which is the most efficient because it avoids loading entity objects at all."

```java
// PROBLEM
List<Customer> customers = repo.findAll();
customers.forEach(c -> c.getAccounts().size()); // N extra queries!

// FIX 1 — JOIN FETCH
@Query("SELECT c FROM Customer c JOIN FETCH c.accounts WHERE c.active = true")
List<Customer> findActiveWithAccounts();

// FIX 2 — @EntityGraph
@EntityGraph(attributePaths = {"accounts"})
List<Customer> findByActiveTrue();

// FIX 3 — DTO Projection (most efficient for read-only APIs)
@Query("""
    SELECT new com.ing.dto.CustomerSummary(
        c.id, c.name, COUNT(a.id)
    )
    FROM Customer c LEFT JOIN c.accounts a
    WHERE c.active = true
    GROUP BY c.id, c.name
    """)
List<CustomerSummary> findCustomerSummaries();
```

---

**Q: When would you use optimistic vs pessimistic locking?**

A: "Optimistic locking is my default for most web request transactions — the assumption is that conflicts are rare, so I don't hold a DB lock, I just detect conflicts at commit time via a `@Version` column. If another transaction committed first, I get an `OptimisticLockException` and can retry. This maximizes throughput because threads don't block each other.

Pessimistic locking I use for operations where a conflict is almost certain and the cost of retrying is high — like a balance transfer where I know two concurrent transactions on the same account are likely. `SELECT FOR UPDATE` locks the row immediately and holds it until commit, preventing any concurrent modification. The trade-off is reduced throughput and deadlock risk if access order isn't consistent."

```java
// Optimistic — @Version for typical CRUD
@Entity
public class Account {
    @Version
    private Long version;     // Hibernate checks and increments automatically
}

// Pessimistic — for balance transfers
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT a FROM Account a WHERE a.id = :id")
Account findByIdForUpdate(@Param("id") Long id);
// Always lock in consistent order to prevent deadlock:
// Long firstId = Math.min(fromId, toId); — lock lower ID first
```

---

**Q: Write a SQL query to find the top 5 customers by total balance across all accounts.**

```sql
-- Oracle syntax (ING uses Oracle)
SELECT
    c.customer_id,
    c.name,
    SUM(a.balance)    AS total_balance,
    COUNT(a.account_id) AS account_count
FROM customers c
JOIN accounts a ON c.customer_id = a.customer_id
WHERE a.status = 'ACTIVE'
GROUP BY c.customer_id, c.name
ORDER BY total_balance DESC
FETCH FIRST 5 ROWS ONLY;   -- Oracle; MySQL/Postgres: LIMIT 5

-- With window function — rank all customers, take top 5
SELECT *
FROM (
    SELECT
        c.customer_id,
        c.name,
        SUM(a.balance) AS total_balance,
        RANK() OVER (ORDER BY SUM(a.balance) DESC) AS rnk
    FROM customers c
    JOIN accounts a ON c.customer_id = a.customer_id
    WHERE a.status = 'ACTIVE'
    GROUP BY c.customer_id, c.name
)
WHERE rnk <= 5;
```

---

## 7. CI/CD & DevOps Q&A

---

**Q: Walk me through a CI/CD pipeline for a Spring Boot microservice.**

A: "The pipeline has two stages — CI and CD.

CI triggers on every push or PR: checkout the code, install Java 17, run `mvn verify` which compiles, runs unit tests, and integration tests together. Then a SonarQube scan for code quality and security. If everything passes, build a Docker image and push it to Azure Container Registry tagged with the build ID.

CD triggers after CI succeeds: pull secrets from Azure Key Vault via a variable group — never stored in the pipeline YAML. Deploy to dev automatically. Run smoke tests. Deploy to staging automatically. Run regression and performance tests. Then a manual approval gate before production. In production I'd use canary deployment — route 5% of traffic to the new version, monitor error rate and latency for 15 minutes, then gradually shift to 100% or auto-rollback if an SLO is breached."

---

**Q: What is the difference between `mvn test` and `mvn verify`?**

A: "`mvn test` runs unit tests only — classes in `src/test/java` with the `Test` suffix. `mvn verify` runs the full lifecycle including integration tests — classes named with `IT` suffix or in the `integration-test` phase. In a CI pipeline I always use `mvn verify` to make sure integration tests run, since they often catch things unit tests miss — like a Hibernate mapping that's wrong, or a repository query that doesn't work on the real schema."

---

**Q: How do you handle secrets in a CI/CD pipeline?**

A: "Secrets never go in code, properties files, or pipeline YAML — ever. In Azure DevOps I link a variable group to Azure Key Vault. The pipeline references the variable group name, and at runtime Azure pulls the secret values and injects them as pipeline variables that are masked in logs. The application itself reads them as environment variables — `${DB_PASSWORD}` resolved at startup. With Managed Identity the application authenticates to Key Vault directly without any credential stored anywhere."

---

## 8. Security Q&A

---

**Q: What security practices do you apply day-to-day as a backend developer?**

A: "I think about security at every layer. At the input layer — validate everything with Bean Validation before it reaches business logic, never trust client input. At the data layer — JPA parameterised queries by default, never string-concatenate SQL. In logging — never log PII, account numbers, card numbers, passwords, or tokens — this is a real risk in banking that I'm deliberately careful about. For secrets — nothing hardcoded, everything from Key Vault or environment variables. For HTTP — sensitive data in Authorization headers never in URL parameters because URLs end up in server logs. And at the dependency level — OWASP dependency check in the CI pipeline to catch known CVEs before they reach production."

---

**Q: How do you secure a REST API in Spring Boot?**

```java
// Spring Security 6 — SecurityFilterChain (WebSecurityConfigurerAdapter removed)
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())          // stateless API — no CSRF needed
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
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
}

// Method-level security
@GetMapping("/{id}")
@PreAuthorize("hasRole('USER') or #id == authentication.principal.subject")
public ResponseEntity<AccountDTO> getById(@PathVariable Long id) { ... }
```

---

## 9. Microservices Q&A

---

**Q: What microservices patterns do you know and when would you apply them?**

A: "The ones I reach for most in a retail banking context:

**API Gateway** — always. Single entry point for all clients, handles auth, routing, rate limiting. Clients should never talk directly to 20 services.

**Circuit Breaker** — whenever I call an external or downstream service. If that service gets slow, the Circuit Breaker fails fast instead of letting slow calls exhaust my thread pool and cascade the failure. I use Resilience4j with Spring Boot.

**Saga pattern** — when a business transaction spans multiple services and I can't use a single database transaction. For a retail bank a payment that touches account service, notification service, and ledger service is a classic Saga. I prefer orchestration over choreography for money movement because there's one auditable place to see the full transaction state.

**Outbox Pattern** — for reliable event publishing to Kafka. Write to the outbox table in the same transaction as the business data, then a relay publishes it. This prevents the common bug where the DB write succeeds but the Kafka publish fails, leaving the two systems inconsistent."

---

**Q: What is the difference between synchronous and asynchronous communication between microservices?**

A: "Synchronous — one service calls another over HTTP and waits for the response. Simple, easy to debug, immediate feedback. The cost is tight coupling in availability — if the downstream service is slow or down, the caller is blocked. Good for: user-facing reads where you need the data right now.

Asynchronous — services communicate via events through a message broker like Kafka. The producer publishes and moves on without waiting. The consumer processes when it's ready. Looser coupling — the downstream being slow doesn't block the producer. The cost is eventual consistency — you can't read your own write immediately. Good for: side effects, notifications, audit trails, anything that doesn't need to be synchronous to satisfy the user."

---

## 10. Agile & Squad Q&A

---

**Q: How do you work in an Agile squad as a backend engineer?**

A: "I try to contribute beyond just my ticket queue. In sprint planning I help break down backend stories into tasks with realistic estimates, and I flag dependencies early — if my story needs an API from another squad, I raise that in planning, not mid-sprint. During standup I'm specific: not 'working on the transfer feature' but 'finished the service layer, hitting a database locking issue with concurrent test cases, expect to need another half day.' In sprint review I demo against the acceptance criteria, not just show that the code works.

For the Definition of Done I apply: tests written and passing, no new SonarQube issues, code reviewed and approved, deployed to dev, and if there's a frontend dependency — the OpenAPI spec is shared and confirmed."

---

**Q: How do you handle a story that's bigger than estimated mid-sprint?**

A: "I raise it in standup as soon as I know — ideally within the first day of picking it up. I give a specific reason: 'This story has a Kafka consumer dependency I didn't account for in planning, it'll take an extra two days.' Then the squad lead and PO can make an informed decision: descope part of the story, split it into two tickets, or reprioritize something else in the sprint.

What I don't do is stay quiet and hope I can catch up by the end. Surprises at the demo are almost always avoidable if you flag early."

---

**Q: How do you collaborate with frontend developers on a new feature?**

A: "API-first. Before either side writes a line of code, we agree on the OpenAPI contract — the endpoint URL, request body, response shape, and error responses. Both teams can then work in parallel. Frontend mocks the backend with the contract, backend implements against it. When we integrate, there are no surprises because we already agreed on the interface.

I share the Swagger UI as soon as the endpoints are deployed to dev so frontend can test against real data. If the team is mature enough, I'd suggest Pact for consumer-driven contract testing — frontend defines exactly what it needs, and CI verifies the backend satisfies it."

---

**Q: How do you approach mentoring junior developers?**

A: "Pair programming on their first complex story rather than just reviewing code after they've finished — that way I can share context and reasoning in real time, not just leave comments. When I do code review I always explain the why behind a comment, not just 'change this to that.' And I try to let them drive the solution even if I could do it faster, because the learning matters more than the velocity in that moment.

The other thing I do is write down tribal knowledge — things about the system that aren't documented anywhere. If I have to explain something twice, it should be in the wiki, not in my head."

---

## 11. Behavioral Q&A

---

**Q: Tell me about a time you delivered a feature under pressure.**

Structure: Situation → Task → Action → Result. Use this framework but make it sound natural.

```
Situation: "When our frontend developers were rolled off the project,
           I was left as the only person covering both backend and
           frontend delivery for an ongoing sprint."

Task:      "The features were already committed to stakeholders and
           the timeline wasn't changing."

Action:    "I triaged what could be handled on the backend alone versus
           what genuinely needed frontend work. For the frontend parts,
           I used AI tooling to accelerate development in areas outside
           my primary expertise — leveraging my backend knowledge to
           evaluate the output and integrate it correctly. I also
           communicated daily with the PM on progress so there were
           no surprises."

Result:    "We delivered the sprint commitments on time. The experience
           also pushed me to understand the full stack more deeply than
           I would have if I'd stayed in my lane — which is part of
           why a squad model like ING's appeals to me."
```

---

**Q: Tell me about a time something went wrong and what you did.**

```
Pick something real where YOU had agency. Frame it around:
- What the problem was specifically (not vague)
- What YOU did specifically (not "we")
- What changed permanently afterward (not "we were more careful")

Example structure:
"We had a production incident where [specific thing] happened.
I took ownership of [specific action] — diagnosing via thread dump /
query analysis / log grep. The immediate fix was [X]. The root cause
was [Y]. After the incident I [added a timeout / wrote a test that
would have caught this / added a Prometheus alert] so the same
failure mode couldn't recur silently."
```

---

**Q: How do you handle a disagreement with a colleague on a technical approach?**

A: "I try to make it about the trade-offs rather than about who's right. If I disagree with an approach, I'll say 'I have a concern about this — can I walk through it?' and then frame it in terms of risk or cost: 'If we go this way, we'll have a problem with X when Y happens, and my estimate is that Y will happen fairly regularly given our traffic pattern.' Then I listen to their reasoning — often there's context I don't have.

If we still disagree, I'd suggest a small proof of concept or a load test to let the data decide rather than have a prolonged debate. And if the decision isn't mine to make, I'll state my concern clearly once, make sure it's recorded, and then commit to whichever direction the team chooses — partial commitment after a decision is made is worse than losing the argument."

---

**Q: How do you keep up with new technology?**

A: "A few concrete things: I follow the Spring Blog and Josh Long's content for Spring ecosystem updates. I read release notes for Java and Spring Boot major versions — not just the headline features but the migration guides, because that's where the practical gotchas live. I maintain a small personal project where I try new things before using them at work — it's how I got comfortable with virtual threads and Spring AI before they became production discussions.

I also learn a lot from debugging production issues — understanding WHY something failed is often more educational than any article about how it works."

---

**Q: Why ING, and why this role specifically?**

A: "A few specific reasons. ING's squad model is exactly the environment I want to work in — full ownership of a product slice from code to production, collaborating with a cross-functional team rather than throwing tickets over a wall to ops or QA. That matches how I work best.

The Retail Banking domain is interesting to me because the scale and reliability requirements are real — you're not building a demo, you're handling people's money, which means the engineering standards are high and the consequences of getting it wrong matter. I want that kind of environment.

And practically — I've been building toward this kind of role. The technical depth I've developed in Java microservices, event-driven architecture, and CI/CD is directly aligned with what this JD asks for. I see this as a natural next step, not a stretch."

---

## 12. Live Coding — Transfer Feature

**Most likely prompt:** *"Write a REST endpoint to transfer funds between two accounts. Include validation and a unit test."*

**Your approach — say this out loud before coding:**

```
"Let me make sure I understand the requirements:
- Two accounts identified by ID
- An amount to transfer
- Validate that funds are sufficient
- The operation should be atomic — both debit and credit succeed or both fail
- Return 204 on success, 422 if insufficient funds, 404 if account not found

I'll start with the service layer since that's where the business logic
lives, then wire up the controller, then write the unit test.
I'll use BigDecimal for the amount — for financial values you never use
double because of floating point precision loss."
```

**Full implementation:**

```java
// 1. Request DTO — write this first
public record TransferRequest(
    @NotNull(message = "Source account is required")
    Long fromAccountId,

    @NotNull(message = "Destination account is required")
    Long toAccountId,

    @NotNull
    @Positive(message = "Amount must be positive")
    @DecimalMin(value = "0.01", message = "Minimum transfer is 0.01")
    BigDecimal amount
) {}

// 2. Custom exceptions
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resource, Long id) {
        super(resource + " not found with id: " + id);
    }
}

public class InsufficientFundsException extends RuntimeException {
    private final BigDecimal available;
    private final BigDecimal required;

    public InsufficientFundsException(BigDecimal available, BigDecimal required) {
        super(String.format("Insufficient funds: available=%.2f, required=%.2f",
            available, required));
        this.available = available;
        this.required  = required;
    }
    public BigDecimal getAvailable() { return available; }
}

// 3. Service — business logic lives here
@Service
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository repo;

    @Transactional
    public void transfer(TransferRequest req) {
        // Always lock in consistent order to prevent deadlock
        Long firstId  = Math.min(req.fromAccountId(), req.toAccountId());
        Long secondId = Math.max(req.fromAccountId(), req.toAccountId());

        Account first  = repo.findById(firstId)
            .orElseThrow(() -> new ResourceNotFoundException("Account", firstId));
        Account second = repo.findById(secondId)
            .orElseThrow(() -> new ResourceNotFoundException("Account", secondId));

        Account from = req.fromAccountId().equals(firstId) ? first : second;
        Account to   = req.fromAccountId().equals(firstId) ? second : first;

        if (from.getBalance().compareTo(req.amount()) < 0) {
            throw new InsufficientFundsException(from.getBalance(), req.amount());
        }

        from.setBalance(from.getBalance().subtract(req.amount()));
        to.setBalance(to.getBalance().add(req.amount()));
        // Hibernate dirty checking flushes at commit — explicit save optional but clear
    }
}

// 4. Controller — thin layer, no business logic here
@RestController
@RequestMapping("/api/v1/transfers")
@RequiredArgsConstructor
public class TransferController {

    private final TransferService service;

    @PostMapping
    public ResponseEntity<Void> transfer(@RequestBody @Valid TransferRequest req) {
        service.transfer(req);
        return ResponseEntity.noContent().build();  // 204
    }
}

// 5. Global exception handler
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(ResourceNotFoundException e) {
        return new ErrorResponse("NOT_FOUND", e.getMessage());
    }

    @ExceptionHandler(InsufficientFundsException.class)
    @ResponseStatus(HttpStatus.UNPROCESSABLE_ENTITY)
    public ErrorResponse handleFunds(InsufficientFundsException e) {
        return new ErrorResponse("INSUFFICIENT_FUNDS", e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException e) {
        Map<String, String> errors = new LinkedHashMap<>();
        e.getBindingResult().getFieldErrors()
            .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
        return errors;
    }
}

// 6. Unit tests — TDD style, write BEFORE implementation in a real TDD flow
@ExtendWith(MockitoExtension.class)
class TransferServiceTest {

    @Mock
    private AccountRepository repo;

    @InjectMocks
    private TransferService service;

    private Account accountWith(Long id, BigDecimal balance) {
        Account a = new Account();
        a.setId(id);
        a.setBalance(balance);
        return a;
    }

    @Test
    void transfer_whenInsufficientFunds_throwsException() {
        Account from = accountWith(1L, new BigDecimal("50.00"));
        Account to   = accountWith(2L, new BigDecimal("100.00"));
        when(repo.findById(1L)).thenReturn(Optional.of(from));
        when(repo.findById(2L)).thenReturn(Optional.of(to));

        TransferRequest req = new TransferRequest(1L, 2L, new BigDecimal("200.00"));

        InsufficientFundsException ex = assertThrows(
            InsufficientFundsException.class, () -> service.transfer(req));

        assertThat(ex.getAvailable()).isEqualByComparingTo("50.00");
        verify(repo, never()).save(any());   // nothing should be persisted
    }

    @Test
    void transfer_whenFundsAvailable_updatesBalancesCorrectly() {
        Account from = accountWith(1L, new BigDecimal("500.00"));
        Account to   = accountWith(2L, new BigDecimal("100.00"));
        when(repo.findById(1L)).thenReturn(Optional.of(from));
        when(repo.findById(2L)).thenReturn(Optional.of(to));

        service.transfer(new TransferRequest(1L, 2L, new BigDecimal("200.00")));

        assertThat(from.getBalance()).isEqualByComparingTo("300.00");
        assertThat(to.getBalance()).isEqualByComparingTo("300.00");
    }

    @Test
    void transfer_whenAccountNotFound_throwsNotFoundException() {
        when(repo.findById(any())).thenReturn(Optional.empty());

        assertThrows(ResourceNotFoundException.class,
            () -> service.transfer(new TransferRequest(1L, 99L, BigDecimal.TEN)));
    }
}
```

**Things to say proactively during live coding:**

```
"I'm using BigDecimal, not double — for financial amounts floating
 point precision loss is unacceptable."

"I'm locking accounts in consistent order — lower ID first — to prevent
 deadlocks on concurrent transfers in opposite directions."

"The @Transactional here ensures both the debit and credit are atomic —
 if the credit fails, the debit rolls back automatically."

"I'd normally also add @Version for optimistic locking on the Account
 entity — want me to add that?"

"The controller is deliberately thin — no business logic here, that all
 lives in the service."

"I wrote the test to check the balance values using isEqualByComparingTo
 rather than equals — BigDecimal equality is scale-sensitive."
```

---

## 13. Questions to Ask Them

Ask 3–4 of these. Let the conversation guide which ones feel most natural.

```
1. "What does the squad's Definition of Done look like — what does
    a story need before it's considered complete?"

2. "How does the team handle technical debt alongside feature
    delivery — is there dedicated time, or is it worked in
    opportunistically?"

3. "What's the biggest technical challenge the squad is currently
    working through?"

4. "How closely does the backend team collaborate with frontend
    during story refinement — is the API contract agreed before
    both sides start coding?"

5. "What does growth look like for a backend engineer here —
    is there a technical track alongside a management track?"

6. "How does the squad handle production incidents — is there
    an on-call rotation, and how are postmortems run?"
```

---

## 14. Tuesday Night Checklist

```
□  Read the JD one more time — map each bullet to a story or code example
□  Practice your 2-minute introduction out loud (not memorized, just once)
□  Write your 3 anchor stories in STAR format:
     Story 1: Technical challenge I solved
     Story 2: Cross-functional collaboration under pressure (frontend story)
     Story 3: Something I improved proactively (mentoring, process, tech debt)
□  Open your IDE — type a simple Spring Boot controller from memory
     (warms up your fingers, confirms environment works)
□  Check camera, audio, internet connection
□  Have your prep files open in a second window (not your primary screen)
□  Sleep before midnight
```

---

## 15. Wednesday Morning Checklist

```
09:00   Light breakfast — no heavy food
09:15   Scan the Quick Recall section below — not deep study
09:30   Open IDE, type a Callable/CompletableFuture example from memory
         to warm up — 5 minutes only
09:45   Close all prep material
09:50   Log in to the call platform early — test camera and audio
09:55   Glass of water on desk, notepad and pen ready
10:00   You are ready
```

---

## 16. Quick Recall — One Page

**Scan this Wednesday morning. Nothing else.**

```
ROLE:           ING Retail Tech — squad-based, own it end to end
JAVA:           17 in practice (JD says 11+), jakarta.* not javax.*
SPRING BOOT:    Boot 3.x, SecurityFilterChain not WebSecurityConfigurerAdapter
TRANSACTIONAL:  AOP proxy, self-invocation bypasses it, readOnly skips dirty check
                rollback: RuntimeException YES, checked Exception NO (use rollbackFor)
TDD:            Write test FIRST — red green refactor — be ready to demo live
TEST SLICES:    WebMvcTest=web only, DataJpaTest=DB only, SpringBootTest=everything
BIGDECIMAL:     ALWAYS for money — never double/float
DEADLOCK PREVENTION: lock accounts in consistent order (Math.min/max on IDs)
HTTP CODES:     201=created, 204=no content, 400=bad request, 404=not found
                409=conflict, 422=insufficient funds / business rule fail, 500=server error
N+1 FIX:        JOIN FETCH, @EntityGraph, DTO projection
CIRCUIT BREAKER: CLOSED→OPEN→HALF_OPEN, Resilience4j, fallback method
OUTBOX PATTERN: DB write + event in same tx, relay publishes to Kafka
SAGA:           distributed transaction across services, choreography or orchestration
AGILE:          raise blockers early, API-first with frontend, Definition of Done
SECURITY:       validate input, no PII in logs, no secrets in code, headers not URLs
CI/CD:          mvn verify in CI, Key Vault for secrets, canary for prod deploy
GIT:            Conventional Commits (feat/fix/refactor/test/chore)
LIVE CODING:    read fully → repeat back → ask one question → state approach → think out loud

YOUR STORY:     12 yrs backend Java + absorbed frontend under pressure using AI tooling
                = adaptability + full ownership = squad mindset

REMEMBER:       BigDecimal for money. Lock order prevents deadlock.
                Test first if they mention TDD. Say the trade-off, not just the answer.
                Raise what you'd add next — @Version, timeout, Circuit Breaker.
```

---

*ING Retail Tech PH — Backend Engineer Interview*
*Wednesday 10:00 AM – 12:00 PM*
*You've prepared well. Walk in with confidence.*
