# ING Retail Tech PH — Backend Engineer Interview Prep

> Targeted preparation based on the official ING Hubs Philippines Backend Engineer JD.
> Role: Backend Engineer — ING Retail Tech PH (Squad-based, cross-functional team)
> Companion to: `ING_Interview_Prep.md`, `ING_Interview_QA.md`, `ING_Senior_Addendum.md`

---

## Understanding the Role Before You Walk In

### ING Retail Tech PH vs Wholesale Banking

Your first ING interview was likely for a **Wholesale Banking** team — large enterprise transactions, corporate clients, complex financial products. This role is **Retail Banking** — consumer-facing products (savings accounts, loans, payments) at high volume and high availability requirements. Same tech stack, different domain pressure:

| Wholesale Banking | Retail Banking (this role) |
|---|---|
| Complex transactions, lower volume | Simpler transactions, massive volume |
| Corporate clients, relationship-driven | Consumer-facing, UX matters |
| Deep financial instrument knowledge | Reliability, latency, and scale |
| Fewer but larger API consumers | Many concurrent users, mobile/web |

**Implication for your answers:** Frame everything around consumer-scale reliability. "This works correctly" is table stakes. "This works correctly for 100,000 concurrent users" is the Retail Banking lens.

---

### What "Squad-based cross-functional team" means for your interview

ING uses the **Spotify Squad Model** — small teams (6–12 people) that own a product slice end to end: backend, frontend, QA, DevOps, sometimes a PO. As a Backend Engineer in a squad:

- You own your service from code to production — not just coding, but CI/CD, monitoring, and incident response
- You collaborate daily with non-engineers (PO, designers, QA)
- You're expected to have opinions on architecture, not just implement what's handed down
- Mentoring juniors and participating in technical interviews is explicitly in the JD

**Implication:** This interview will probe whether you can operate independently and collaboratively — not just whether you know Java syntax.

---

## JD Breakdown — What Each Requirement Actually Tests

### Must Have — Java 8+, prefer Java 11+

They wrote "Java 11 or higher is preferred" which at a bank in 2024–2025 almost certainly means their codebase runs Java 17 LTS and they're being conservative with the JD language. Prepare for Java 17 as the baseline.

**Key Java features to know cold:**

```java
// Java 8 — still foundational
// Streams, lambdas, Optional, default methods, CompletableFuture
List<String> names = products.stream()
    .filter(Product::isActive)
    .map(Product::getName)
    .collect(Collectors.toList());

// Java 11 additions
// String methods: isBlank(), strip(), lines(), repeat()
"  hello  ".strip();          // like trim() but Unicode-aware
"hello\nworld".lines()        // Stream<String> of lines
"ha".repeat(3);               // "hahaha"
// Files.readString() / writeString()
String content = Files.readString(Path.of("config.properties"));
// var in lambda parameters
list.stream().filter((var s) -> !s.isBlank());

// Java 17 — what they likely actually run
// Records — immutable data carriers
public record ProductDTO(Long id, String name, double price) {}
// Sealed classes
public sealed interface PaymentMethod permits CreditCard, BankTransfer {}
// Pattern matching instanceof
if (obj instanceof String s) { System.out.println(s.toUpperCase()); }
// Text blocks
String json = """
    {"name": "test", "value": 42}
    """;
// Switch expressions
String label = switch (status) {
    case ACTIVE   -> "Active";
    case INACTIVE -> "Inactive";
    default       -> "Unknown";
};
```

---

### Must Have — Spring and Spring Boot

**Questions likely to be asked:**

**Q: What is Spring Boot auto-configuration and how does it work?**

A: Spring Boot scans the classpath and automatically configures beans based on what's present. For example, if `H2Database` is on the classpath, Spring Boot auto-configures an in-memory DataSource without you writing any `@Bean` configuration. It uses `@ConditionalOnClass`, `@ConditionalOnMissingBean` etc. to decide whether to apply each auto-configuration. You can override any auto-configured bean by declaring your own `@Bean` of the same type.

**Q: How do you externalize configuration in Spring Boot?**

```yaml
# application.yml — base config
spring:
  datasource:
    url: jdbc:h2:mem:testdb

# application-prod.yml — overrides for production
spring:
  datasource:
    url: jdbc:oracle:thin:@prod-host:1521/INGDB

# Activate profile via environment variable
# SPRING_PROFILES_ACTIVE=prod
```

```java
// Bind config to a typed class — preferred over @Value for complex config
@ConfigurationProperties(prefix = "ing.payment")
@Component
public record PaymentConfig(
    int maxRetries,
    Duration timeout,
    String gatewayUrl
) {}
```

**Q: What is the difference between `@Bean`, `@Component`, `@Service`, `@Repository`?**

A: `@Bean` is method-level in a `@Configuration` class — you control instantiation explicitly. The others are class-level annotations for component scanning. `@Service` and `@Repository` are semantic specialisations of `@Component` — Spring treats them identically for scanning, but `@Repository` also enables automatic translation of `SQLException` to Spring's `DataAccessException` hierarchy.

---

### Must Have — RESTful API Development

**Questions likely to be asked:**

**Q: What makes an API truly RESTful?**

A: REST isn't just "uses HTTP." A truly RESTful API follows:
- **Uniform interface** — resources identified by URIs, standard HTTP verbs (GET/POST/PUT/DELETE/PATCH)
- **Stateless** — every request contains all information needed; no server-side session
- **Client-server** — UI and data concerns separated
- **Cacheable** — responses indicate whether they can be cached
- **Layered system** — client doesn't know if it's talking directly to server or through a gateway

```java
// RESTful controller — proper HTTP semantics
@RestController
@RequestMapping("/api/v1/accounts")
public class AccountController {

    // GET collection
    @GetMapping
    public ResponseEntity<List<AccountDTO>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        return ResponseEntity.ok(service.findAll(page, size));
    }

    // GET single resource
    @GetMapping("/{id}")
    public ResponseEntity<AccountDTO> getById(@PathVariable Long id) {
        return service.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    // POST — create, returns 201 with Location header
    @PostMapping
    public ResponseEntity<AccountDTO> create(@RequestBody @Valid CreateAccountRequest req) {
        AccountDTO created = service.create(req);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(created.getId())
            .toUri();
        return ResponseEntity.created(location).body(created);
    }

    // PUT — full update
    @PutMapping("/{id}")
    public ResponseEntity<AccountDTO> update(
            @PathVariable Long id,
            @RequestBody @Valid UpdateAccountRequest req) {
        return ResponseEntity.ok(service.update(id, req));
    }

    // PATCH — partial update
    @PatchMapping("/{id}/status")
    public ResponseEntity<AccountDTO> updateStatus(
            @PathVariable Long id,
            @RequestBody @Valid StatusUpdateRequest req) {
        return ResponseEntity.ok(service.updateStatus(id, req.getStatus()));
    }

    // DELETE — returns 204 No Content
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

**Q: What HTTP status codes should you know for a backend role?**

| Code | Meaning | When to use |
|---|---|---|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST — resource created |
| 204 | No Content | Successful DELETE or PUT with no body |
| 400 | Bad Request | Validation failed, malformed request |
| 401 | Unauthorized | Not authenticated |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource, optimistic lock conflict |
| 422 | Unprocessable Entity | Semantically invalid (e.g. insufficient funds) |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unhandled exception |
| 503 | Service Unavailable | Circuit open, downstream down |

---

### Must Have — Git and Code Versioning

**Common interview questions:**

**Q: What is the difference between `git merge` and `git rebase`?**

A: Both integrate changes from one branch into another but with different history. `merge` preserves the full history including the merge commit — non-destructive, good for shared branches. `rebase` replays your commits on top of the target branch — creates a linear history, cleaner but rewrites commit SHAs. Rule of thumb: never rebase a branch others are working on; rebase your own feature branches before merging to keep history clean.

```bash
# Common Git workflow for a squad-based team
git checkout -b feature/SQUAD-123-payment-retry   # branch from main/develop
# ... code ...
git add -p                        # stage hunks interactively — shows intent
git commit -m "feat: add retry logic for failed payments (SQUAD-123)"
git fetch origin
git rebase origin/main            # rebase before PR — linear history
git push origin feature/SQUAD-123-payment-retry
# Open PR → review → squash and merge

# Useful commands interviewers often ask about
git log --oneline --graph         # visual branch history
git stash / git stash pop         # temporarily shelve changes
git cherry-pick <sha>             # apply a specific commit to current branch
git bisect start                  # binary search for which commit introduced a bug
git diff main...feature/my-branch # what changed relative to main
```

**Commit message convention (ING likely uses Conventional Commits):**
```
feat:     new feature
fix:      bug fix
refactor: code change with no behaviour change
test:     adding or updating tests
docs:     documentation only
chore:    build/tooling/CI changes
```

---

### Must Have — Test Automation (JUnit, Mockito)

This JD explicitly lists TDD as a core capability. Be ready to write a test live.

**Q: What is TDD and how do you apply it?**

A: Test-Driven Development — write the failing test first, then write the minimum code to make it pass, then refactor. Red → Green → Refactor. The discipline forces you to think about the interface and expected behaviour before the implementation, leading to more testable, focused code.

```java
// TDD example — writing test BEFORE the implementation

// Step 1 — RED: write the failing test
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    @Mock
    private PaymentRepository repo;

    @Mock
    private AccountService accountService;

    @InjectMocks
    private PaymentService service;

    @Test
    void processPayment_whenInsufficientFunds_throwsException() {
        // Arrange
        PaymentRequest req = new PaymentRequest(1L, 2L, new BigDecimal("1000.00"));
        when(accountService.getBalance(1L)).thenReturn(new BigDecimal("500.00"));

        // Act & Assert
        assertThrows(InsufficientFundsException.class,
            () -> service.processPayment(req));

        // Verify no payment was saved
        verify(repo, never()).save(any());
    }

    @Test
    void processPayment_whenFundsAvailable_savesAndReturnsConfirmation() {
        // Arrange
        PaymentRequest req = new PaymentRequest(1L, 2L, new BigDecimal("100.00"));
        when(accountService.getBalance(1L)).thenReturn(new BigDecimal("500.00"));
        when(repo.save(any())).thenAnswer(inv -> inv.getArgument(0));

        // Act
        PaymentConfirmation result = service.processPayment(req);

        // Assert
        assertThat(result).isNotNull();
        assertThat(result.getStatus()).isEqualTo(PaymentStatus.SUCCESS);
        verify(repo, times(1)).save(any(Payment.class));
    }
}

// Step 2 — GREEN: write minimum implementation to pass
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final PaymentRepository repo;
    private final AccountService accountService;

    @Transactional
    public PaymentConfirmation processPayment(PaymentRequest req) {
        BigDecimal balance = accountService.getBalance(req.getFromAccountId());
        if (balance.compareTo(req.getAmount()) < 0) {
            throw new InsufficientFundsException(balance, req.getAmount());
        }
        Payment payment = new Payment(req);
        repo.save(payment);
        return PaymentConfirmation.success(payment);
    }
}

// Step 3 — REFACTOR: improve without breaking tests
```

**Test slice annotations — which to use when:**

```java
// @WebMvcTest — controller layer only, no DB, service is mocked
@WebMvcTest(AccountController.class)
class AccountControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean AccountService service;

    @Test
    void getById_returns404_whenNotFound() throws Exception {
        when(service.findById(99L)).thenReturn(Optional.empty());
        mockMvc.perform(get("/api/v1/accounts/99"))
            .andExpect(status().isNotFound());
    }
}

// @DataJpaTest — repository layer with in-memory DB, no web layer
@DataJpaTest
class AccountRepositoryTest {
    @Autowired AccountRepository repo;

    @Test
    void findByCustomerId_returnsOnlyMatchingAccounts() {
        Account acc = repo.save(Account.builder()
            .customerId(42L).type(AccountType.SAVINGS).build());
        List<Account> results = repo.findByCustomerId(42L);
        assertThat(results).hasSize(1);
        assertThat(results.get(0).getId()).isEqualTo(acc.getId());
    }
}

// @SpringBootTest — full context, use sparingly, slowest
@SpringBootTest
@AutoConfigureMockMvc
class AccountIntegrationTest {
    @Autowired MockMvc mockMvc;
    // tests the full stack
}
```

---

### Good to Have — Database (SQL, JPA, Hibernate)

**Q: How do you prevent N+1 queries in a Retail Banking context?**

In retail banking you might load a customer and their accounts. N+1 is critical at scale.

```java
// PROBLEM — N+1: 1 query for customers + N queries for each customer's accounts
List<Customer> customers = customerRepo.findAll();
customers.forEach(c -> c.getAccounts().size()); // N lazy loads!

// FIX 1 — JOIN FETCH
@Query("SELECT c FROM Customer c JOIN FETCH c.accounts WHERE c.active = true")
List<Customer> findActiveWithAccounts();

// FIX 2 — @EntityGraph
@EntityGraph(attributePaths = {"accounts", "accounts.transactions"})
List<Customer> findByActiveTrue();

// FIX 3 — DTO Projection (best for read-only APIs — no entity overhead)
@Query("""
    SELECT new com.ing.dto.CustomerSummary(
        c.id, c.name, COUNT(a.id), SUM(a.balance)
    )
    FROM Customer c LEFT JOIN c.accounts a
    WHERE c.active = true
    GROUP BY c.id, c.name
    """)
List<CustomerSummary> findCustomerSummaries();
```

**Q: What is optimistic vs pessimistic locking and when do you use each in a bank?**

```java
// Optimistic — no DB lock held; detects conflict at commit via version column
// Use for: most CRUD operations, typical web requests
@Entity
public class Account {
    @Version
    private Long version;  // auto-incremented, checked on UPDATE
    // Throws OptimisticLockException if another tx committed first
    // Handle with retry
}

// Pessimistic — DB row lock held for the transaction duration
// Use for: balance transfers, anything requiring absolute consistency
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT a FROM Account a WHERE a.id = :id")
Account findByIdForUpdate(@Param("id") Long id);
// Generates: SELECT ... FOR UPDATE
```

---

### Good to Have — Microservices, Containerization, Orchestration

**Q: Walk me through how a feature goes from code to production in your ideal microservices setup.**

```
Developer pushes to feature branch
    → PR opened, pipeline triggers:
        → Unit tests (JUnit + Mockito)
        → Integration tests (Testcontainers)
        → Static analysis (SonarQube)
        → Security scan (OWASP dependency check)
    → PR approved, merged to main
    → CI pipeline: build Docker image → push to ACR
    → CD pipeline: deploy to dev (auto)
        → smoke tests
    → Deploy to staging (auto)
        → regression tests
        → performance tests (Gatling)
    → Manual approval gate
    → Deploy to production (canary 5% → 25% → 100%)
        → monitor error rate and latency at each step
        → auto-rollback if SLO breached
```

**Docker — Dockerfile for a Spring Boot service:**

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn package -DskipTests --no-transfer-progress

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+UseContainerSupport", \
  "-jar", "app.jar"]
```

---

### Good to Have — CI/CD with Azure DevOps

```yaml
# azure-pipelines.yml — minimal but production-grade
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

stages:
  - stage: CI
    jobs:
      - job: BuildAndTest
        steps:
          - task: JavaToolInstaller@0
            inputs:
              versionSpec: '17'
              jdkArchitectureOption: 'x64'

          - task: Maven@3
            displayName: 'Test and Build'
            inputs:
              goals: 'verify'
              options: '-Dmaven.test.failure.ignore=false'

          - task: Docker@2
            displayName: 'Build and Push'
            inputs:
              command: buildAndPush
              containerRegistry: 'ACR-connection'
              repository: 'ing-retail/my-service'
              tags: '$(Build.BuildId)'

  - stage: DeployDev
    dependsOn: CI
    jobs:
      - deployment: Dev
        environment: development
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureKeyVault@2
                  inputs:
                    KeyVaultName: 'ing-retail-kv'
                    SecretsFilter: 'db-password,kafka-secret'
                - task: KubernetesManifest@0
                  inputs:
                    action: deploy
                    manifests: 'k8s/deployment.yml'
```

---

## Agile / Squad Mindset Questions

These will almost certainly come up given the JD explicitly mentions Agile and collaboration.

---

**Q: How do you work in an Agile squad as a backend engineer?**

```
Strong answer covers:
✓ Attending and contributing to ceremonies — not just sitting in sprint planning
✓ Breaking down your own stories into tasks with estimates
✓ Raising blockers during standup immediately, not at the end of the sprint
✓ Definition of Done includes: tests written, code reviewed, deployed to dev, no new Sonar issues
✓ Collaborating with QA on test cases before you start coding, not after
✓ Communicating API contracts to frontend colleagues early via OpenAPI spec
✓ Being available for questions from the PO on business logic, not siloed
```

---

**Q: How do you handle it when a story is more complex than estimated mid-sprint?**

```
Wrong answer: "I just work harder to finish it."
Wrong answer: "I tell the squad lead at the end of the sprint it wasn't done."

Right answer:
"As soon as I realize a story will take longer than estimated — ideally
within the first day or two of picking it up — I flag it in standup
with a specific reason: 'This story has a dependency on the payment
gateway API that we didn't account for, it'll take an extra 2 days.'
Then the squad lead and PO can decide whether to descope part of the
story, push it to next sprint, or deprioritize something else. Surprises
at the end of a sprint are almost always avoidable if you raise the flag
early enough."
```

---

**Q: How do you collaborate with frontend developers on a new feature?**

```
Strong answer:
1. API-first design — agree on the OpenAPI/Swagger contract BEFORE
   either side starts coding. Both teams can then work in parallel.
2. Use mock servers (Wiremock, Prism) so frontend can develop against
   the contract without waiting for the real backend.
3. Consumer-Driven Contract Testing (Pact) if the team is mature enough
   — frontend defines what it needs from the API, backend verifies it
   satisfies those contracts in CI.
4. Share Postman collections or Swagger UI so frontend can test the
   actual endpoints as soon as they're deployed to dev.
```

---

## Security in Development (explicitly in JD)

**Q: What security practices do you apply as a backend developer day-to-day?**

```java
// 1. Input validation — never trust client input
@PostMapping("/api/v1/transfers")
public ResponseEntity<TransferResult> transfer(
        @RequestBody @Valid TransferRequest req) {
    // @Valid triggers Bean Validation before your code runs
}

public record TransferRequest(
    @NotNull Long fromAccountId,
    @NotNull Long toAccountId,
    @Positive @DecimalMin("0.01") BigDecimal amount
) {}

// 2. Never log sensitive data
// BAD
log.info("Processing transfer for account {} with balance {}", accountId, balance);
// GOOD
log.info("Processing transfer for accountId={}", accountId);
// Never log: account numbers, card numbers, passwords, tokens, PII

// 3. Parameterised queries — never string-concatenate SQL
// BAD — SQL injection risk
String sql = "SELECT * FROM accounts WHERE id = " + id;  // NEVER
// GOOD — JPA/Spring Data handles this automatically
accountRepo.findById(id);

// 4. Secrets never in code or properties files
// Use Azure Key Vault, environment variables, or Kubernetes secrets
@Value("${db.password}")   // resolved from Key Vault at runtime, never hardcoded

// 5. HTTPS only, no sensitive data in URL parameters
// BAD — token in URL ends up in server logs
GET /api/transfer?token=abc123
// GOOD — token in Authorization header
Authorization: Bearer abc123

// 6. Dependency scanning in CI pipeline
// OWASP Dependency Check Maven plugin catches known CVEs in dependencies
```

---

## Mentoring & Technical Interviews (in JD)

The JD explicitly calls out mentoring and participating in technical interviews. If asked:

**Q: How do you approach mentoring junior developers?**

```
Strong answer covers:
- Pair programming on complex stories rather than just reviewing code after
- Explaining the WHY behind code review comments, not just "change this"
- Letting juniors drive solutions even if you could do it faster yourself —
  the learning matters more than the velocity in the short term
- Making it safe to ask questions — never making someone feel dumb for
  asking something "basic"
- Sharing context about the system that isn't written down anywhere
  (the "tribal knowledge" problem) by writing it down as part of mentoring
```

---

## Linux/Unix — If the Interview Goes There

Since you weren't sure if Linux would come up, here are the commands most likely tested for a backend engineer role specifically.

```bash
# Application log analysis — most practically tested
tail -f /var/log/app/spring.log          # live log follow
grep "ERROR" app.log | wc -l             # count errors
grep "ERROR" app.log | awk '{print $5}' | sort | uniq -c | sort -rn  # top errors
grep -A 5 "OutOfMemoryError" app.log     # 5 lines after OOM

# Find and kill a hung Java process
jps -l                                   # list JVM processes
kill -3 <pid>                            # thread dump to stdout
kill -9 <pid>                            # force kill (last resort)

# Check if your service port is listening
ss -tlnp | grep 8080
curl -s http://localhost:8080/actuator/health | python3 -m json.tool

# Disk space — common production issue
df -h                                    # filesystem usage
du -sh /var/log/app/*                    # log directory sizes

# Check system resources
top -H -p <pid>                          # threads of a specific process
free -h                                  # memory usage
```

---

## The Five Questions to Ask Your Interviewer

These are calibrated specifically for a squad-based Retail Banking team:

1. *"What does the squad's Definition of Done look like — what does a story need before it's considered complete?"*
2. *"How does the team handle technical debt alongside feature delivery in the sprint?"*
3. *"What's the on-call rotation like for production incidents, and how does the squad handle postmortems?"*
4. *"How closely does the squad work with the PO on story refinement, and how much technical input is expected at that stage?"*
5. *"What does the learning and growth path look like for a backend engineer here — is there time allocated for technical exploration outside sprint work?"*

---

## Quick Recall — ING Retail Tech Backend Engineer

```
Role framing:       Consumer-facing, high volume, reliability-critical
Team model:         Spotify Squad — own the full lifecycle end to end
Java target:        17 (JD says 11+, assume 17 in practice)
Spring Boot:        3.x (jakarta.*, not javax.*)
Testing:            TDD mindset — write test first, not after
API design:         RESTful semantics, proper HTTP verbs and status codes
Security:           Validate inputs, no secrets in code, no PII in logs
CI/CD:              Azure DevOps — know the pipeline anatomy
Agile:              Raise blockers early, contribute to ceremonies, API-first
Mentoring:          Explicitly in JD — have a real story ready
Key differentiator: You've operated across backend AND frontend under pressure
                    — frame it as adaptability and full ownership mindset

Senior angle:       "Contribute to mentorship and technical interviews"
                    means they want someone who elevates the team,
                    not just delivers their own stories
```

---

## Personal Positioning for This Role

Given your background specifically:

**Lead with:** 12 years of backend Java depth, including recent work on microservices, event-driven architecture, and CI/CD — all directly matching the JD's must-haves.

**Reframe your frontend exposure as:** "Full ownership of delivery when the team needed it" — a squad mindset story, not a weakness. ING's squad model is exactly the environment where that flexibility is valued.

**Your AI tooling experience:** "Using available tools — including AI-assisted development — to deliver beyond my primary domain when the team needed coverage" is a forward-looking statement at a company explicitly investing in technology innovation.

**The TELUS to ING transition narrative:** "I've built strong technical fundamentals in a large-scale enterprise environment and I'm looking for a product-focused team where I can own outcomes end to end, not just deliver tickets" — this speaks directly to why a squad-based model appeals to you.

---

*ING Retail Tech PH — Backend Engineer Interview Prep*
*Companion files: ING_Interview_Prep.md · ING_Interview_QA.md · ING_Senior_Addendum.md · Java_Exceptions_Reviewer.md*
