# ING Philippines — Senior Java Developer Addendum

> Companion to `ING_Interview_Prep.md` and `ING_Interview_QA.md`.
> This file covers what changes when the role is **Senior** rather than mid-level: trade-off reasoning, system design depth, leadership/mentoring scenarios, and how to talk about technical decisions with authority instead of just correctness.

---

## Table of Contents

1. [What "Senior" Actually Changes in the Interview](#1-what-senior-actually-changes-in-the-interview)
2. [Trade-off Questions — Pattern + Counter-argument](#2-trade-off-questions--pattern--counter-argument)
3. [System Design — Senior Framing](#3-system-design--senior-framing)
4. [Leading a Migration (Strangler Fig at Senior Level)](#4-leading-a-migration-strangler-fig-at-senior-level)
5. [Code Review & Mentoring Scenarios](#5-code-review--mentoring-scenarios)
6. [Disagreeing With an Architectural Decision](#6-disagreeing-with-an-architectural-decision)
7. [Technical Debt Conversations](#7-technical-debt-conversations)
8. [Incident Leadership](#8-incident-leadership)
9. [Build vs Buy](#9-build-vs-buy)
10. [Questions to Ask Them (Senior-Level)](#10-questions-to-ask-them-senior-level)
11. [Quick Recall — Senior Framing Cheat Sheet](#11-quick-recall--senior-framing-cheat-sheet)

---

## 1. What "Senior" Actually Changes in the Interview

| Dimension | Mid-level framing | Senior framing |
|---|---|---|
| Pattern questions | "What is a Circuit Breaker?" | "When would you NOT use a Circuit Breaker, and what's the cost of getting it wrong?" |
| Code questions | "Write a stream that groups by category" | "Review this code — what would you change before approving the PR?" |
| System design | "How would you build this feature?" | "How would you migrate this, what breaks first, and how do you sequence the rollout?" |
| People | rarely asked | "Tell me about a time you disagreed with an architectural decision" |
| Trade-offs | single correct answer expected | "it depends" expected — they want the reasoning, not the answer |
| Ownership | implements what's assigned | pushes back, sets technical direction, owns the outcome |

**The core shift:** mid-level interviews test whether you can build something correctly. Senior interviews test whether you can decide *what* to build, defend *why*, and live with the consequences when you're wrong.

**Practical implication for how you answer:** Never give a single "correct" answer to a design or pattern question without stating the trade-off and the condition under which you'd choose differently. If you say "I'd use Saga here" and stop, that's a mid-level answer. "I'd use Saga here because the services are owned by different teams and a 2PC coordinator would create a single point of failure across team boundaries — though if this were a single team's bounded context I might just keep it as one local transaction" is a senior answer.

---

## 2. Trade-off Questions — Pattern + Counter-argument

Senior interviewers love asking you to argue against your own answer. Prepare the counter-argument for every pattern you'd recommend.

---

**Pattern: Circuit Breaker**

✅ Use when: calling an external/downstream service that can fail or slow down, and a fast-fail is better than a hung request.

❌ Don't use when: the call is to a service in the same trust boundary and team, where you'd rather see the real error than a generic fallback; or when failures are so rare that the overhead of tracking state isn't worth it.

**Senior answer:** "Circuit Breaker trades availability of accurate error information for system stability. The cost is that during the OPEN state, you're rejecting requests that might have actually succeeded — so you need to tune `failure-rate-threshold` and `wait-duration-in-open-state` based on real traffic patterns, not defaults. I'd want to see actual latency percentiles before picking those numbers."

---

**Pattern: Saga**

✅ Use when: a business transaction spans multiple services with separate databases and you cannot use a single ACID transaction.

❌ Don't use when: the operations could reasonably live in one service/bounded context — Saga adds eventual consistency and compensating-transaction complexity that's not free. Don't reach for Saga just because "microservices."

**Senior answer:** "Saga solves a real problem, but it also means your system is no longer strongly consistent — there's a window where the order exists but the payment hasn't been confirmed. For ING specifically, that window matters: if this were a balance transfer, I'd want compensating transactions to be idempotent and I'd want the orchestrator (not pure choreography) so there's a single place to audit the full transaction state — auditability tends to matter more than decoupling in banking."

---

**Pattern: CQRS**

✅ Use when: read and write loads are significantly asymmetric, or the read side needs a shape that's expensive to compute from the write model on every request.

❌ Don't use when: the team is small and the added complexity (two models, sync mechanism, eventual consistency on reads) isn't justified by actual load. CQRS is one of the most over-applied patterns in interviews — calling this out signals seniority.

**Senior answer:** "CQRS is powerful but it's also one of the easiest patterns to over-engineer with. I'd only introduce it once we have evidence — actual metrics showing read:write ratio and read latency problems — not because it sounds architecturally sophisticated. Premature CQRS is a common form of technical debt I've seen teams create for themselves."

---

**Pattern: Microservices vs Modular Monolith**

✅ Use microservices when: you have multiple teams that need to deploy independently, or genuinely different scaling/technology needs per component.

❌ Don't use when: it's a single team, the domain isn't well understood yet, or you're doing it because "that's what modern companies do." A modular monolith with clean package boundaries can be migrated to microservices later — the reverse (un-splitting microservices) is much harder.

**Senior answer:** "I've seen teams pay the operational cost of microservices — distributed tracing, network failure modes, eventual consistency — before they had the team structure or domain clarity to justify it. If I were starting fresh and the domain boundaries weren't proven yet, I'd lean toward a modular monolith with clear internal boundaries, and split into services once we see real evidence of where the seams should be."

---

## 3. System Design — Senior Framing

At senior level, system design questions are open-ended and the interviewer is grading your *process*, not your final diagram. Use this structure:

```
1. Clarify scope & constraints       (don't assume — ask)
2. Identify the core entities/flows  (domain model first, tech second)
3. Non-functional requirements       (throughput, latency, consistency needs)
4. Propose architecture              (and explicitly name the trade-offs)
5. Call out what you'd validate      (load test? talk to which team? what metric?)
6. Name the failure modes            (what breaks first under load / partial outage)
```

**Example prompt:** *"Design a system for ING's customer to transfer money between two accounts, possibly across two different banking products (savings → loan payment)."*

A senior-level answer walks through:

- **Clarify:** "Are both account types in the same core banking system, or different systems? Is this synchronous (user waits for confirmation) or can it be eventually consistent with a notification?"
- **Core flow:** debit source account → credit destination account → must be atomic from the user's perspective even if the underlying systems are separate.
- **Pattern:** Saga with orchestration (not choreography) — for money movement, you want a single auditable coordinator, not implicit event chains across services. Use the Outbox Pattern so the orchestrator's state changes and Kafka events never desync.
- **Consistency:** the user-facing API can return "pending" immediately and use webhooks/polling for final confirmation — but the source account must be debited (or reserved/held) atomically before claiming success, with reservation logic and a compensating release-of-funds if the destination credit fails.
- **Failure modes:** what if the destination credit fails after the source debit succeeded? Compensating transaction must re-credit the source. What if the compensating transaction itself fails? Needs a dead-letter / manual reconciliation path with alerting — this is where you mention monitoring (Prometheus alert on stuck Sagas).
- **Validate:** "I'd want to know the expected TPS and whether this needs to support cross-currency transfers, since that introduces FX rate locking as another failure mode."

The point isn't to have a perfect answer — it's to show you instinctively reach for the right questions and you think about failure before happy path.

---

## 4. Leading a Migration (Strangler Fig at Senior Level)

At mid-level, Strangler Fig is a technical answer (routing layer + CDC + gradual cutover). At senior level, the interviewer wants to see you handle the *organizational* dimension too.

**What changes:**

```
Mid-level answer:        Technical mechanics only — API Gateway, Debezium, feature flags
Senior-level answer:     Mechanics + sequencing strategy + risk communication + rollback authority
```

**Senior-level talking points to include:**

- **Sequencing by risk, not by ease.** "I'd start with the lowest-risk, highest-confidence bounded context first — not necessarily the easiest one technically, but the one where a mistake has the smallest blast radius. That builds organizational trust in the migration before tackling something like the ledger."
- **Stakeholder communication.** "Before any traffic shifts, I'd make sure the business stakeholders understand this is a multi-quarter effort with incremental value delivery, not a project that 'finishes' on a single date. Banks are risk-averse for good reason, so I'd present this with explicit rollback points at every stage."
- **Defining the rollback authority.** "I'd want an explicit, pre-agreed threshold — e.g. error rate above X% or latency above Y ms — that automatically triggers rollback to the monolith, rather than relying on a judgment call mid-incident."
- **Decommissioning discipline.** "The part teams often skip is actually deleting the old code path once migrated — leaving dead code in the monolith is itself a form of technical debt. I'd put a hard deadline on decommissioning each piece after cutover, not just 'eventually.'"
- **Mentoring angle.** "I'd also use this as a chance to pair junior engineers on the new service work, since greenfield service code is a good low-stakes way to build their confidence with the architecture, while keeping the trickier monolith integration work with senior folks."

---

## 5. Code Review & Mentoring Scenarios

Senior interviews often include a live or hypothetical code review. Be ready to critique code constructively, not just identify the bug.

**Example: reviewing this snippet**

```java
@Service
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    @Transactional
    public void processOrders(List<Order> orders) {
        for (Order o : orders) {
            try {
                save(o);
            } catch (Exception e) {
                System.out.println("failed: " + e);
            }
        }
    }

    @Transactional
    public void save(Order o) {
        orderRepository.save(o);
    }
}
```

**A senior-level critique should catch and explain, in priority order:**

1. **Self-invocation bug** — `save(o)` is called on `this`, bypassing the Spring proxy. The `@Transactional` on `save()` has no effect; everything actually runs inside the outer `processOrders()` transaction. "This is the kind of bug that won't show up in testing but will bite in production when someone expects per-order transaction isolation."
2. **Swallowed exception** — `catch (Exception e) { System.out.println(...) }` means a single bad order silently fails without rolling back or alerting anyone, and the loop continues as if nothing happened. "In a banking context this is dangerous — you could lose track of a failed order with zero observability."
3. **Field injection** — `@Autowired` on a field instead of constructor injection. "Makes this harder to unit test without a Spring context, and hides the dependency from the constructor signature."
4. **`System.out.println` instead of a logger** — no log level control, no structured logging, won't be picked up by log aggregation in production.
5. **No bulk-failure handling strategy** — even fixing the above, is failing one order in a batch supposed to fail the whole batch, skip and continue, or go to a retry queue? "I'd ask the team what the actual business requirement is here before just making it 'work.'"

**How to deliver this in an interview:** Lead with the most production-impactful issue first (self-invocation + swallowed exception), not the most superficial (println). This ordering itself signals seniority — junior reviewers often lead with style nits.

---

## 6. Disagreeing With an Architectural Decision

This is one of the most common senior-specific behavioral questions. Use a structure that shows technical reasoning + collaborative process, not "I was right and they were wrong."

**Structure (STAR, adapted for technical disagreement):**

1. **Situation** — what was being decided (e.g. "the team wanted to use synchronous REST calls between three services for a workflow that I felt should be event-driven").
2. **Your reasoning** — the technical concern, stated in terms of risk/cost, not opinion ("a chain of three synchronous calls means our availability is the product of three services' availability — if each is 99.9%, the chain is ~99.7%, and a slow downstream call blocks the whole chain").
3. **How you raised it** — show you didn't just override people. "I asked if we could prototype both approaches against expected load, and presented the latency/availability math rather than just asserting my preference."
4. **The resolution** — be honest if you didn't fully win. "We ended up with a hybrid — synchronous for the user-facing read, async via Kafka for the side effects — which was actually a better solution than my original proposal because it addressed their concern about debuggability that I hadn't fully weighted."
5. **What you learned** — senior interviewers want to see you can be wrong gracefully. "I learned to bring the data/numbers earlier in the conversation rather than leading with the architectural opinion."

**Why the resolution matters:** If your story ends with "and I was right, we did it my way" every time, it can read as someone who doesn't collaborate well. The strongest senior answers show genuine give-and-take, not a string of victories.

---

## 7. Technical Debt Conversations

Senior engineers are expected to be able to explain technical debt to non-technical stakeholders without being condescending or vague.

**Bad framing:** "The code is messy and needs refactoring."

**Senior framing:** Tie technical debt to a business consequence and a cost.

```
"Right now, adding a new payment method takes us roughly 2 sprints because
payment logic is duplicated across 4 services. If we invest 1 sprint now to
extract a shared payment library, every future payment method takes 1 sprint
instead of 2 — so we break even after the second new payment method, and
every one after that is pure savings. I'd also flag that this duplication is
a source of the inconsistent fee-calculation bugs we've had twice this quarter."
```

Key elements: quantify the ongoing cost, propose a fixed investment, show the break-even point, and connect it to a concrete pain the business has already felt (not hypothetical).

**Common senior interview question:** *"How do you balance feature delivery with paying down technical debt?"*

Good answer covers:
- Don't ask for a "debt sprint" in the abstract — tie specific debt items to specific upcoming features they'll block or slow down.
- Use the boy scout rule for small debt (improve the code you touch) and dedicated time only for debt large enough to need it.
- Make technical debt visible — track it the same way as bugs/features (a backlog item with an estimated cost), not as an invisible tax the team just silently absorbs.

---

## 8. Incident Leadership

Senior engineers are often expected to lead (not just participate in) production incidents.

**What they're listening for in an incident story:**

- **Did you take charge of communication, not just the fix?** "While I worked the issue, I made sure someone was posting status updates every 15 minutes to the stakeholders channel, even when there was no new information — silence during an incident erodes trust more than slow progress."
- **Did you stabilize before you diagnosed root cause?** "First priority was mitigating customer impact — we rolled back the deployment immediately rather than trying to hot-fix forward, even though we suspected we knew the bug. Root cause analysis can happen after the bleeding stops."
- **Did you run a blameless postmortem?** "We focused the postmortem on what made the bug possible — missing test coverage on that code path, no canary deployment stage — rather than who wrote the bug."
- **Concrete prevention, not vague promises.** "The actual changes we made: added a canary stage to that pipeline, and added an integration test for that exact scenario — not just 'we'll be more careful.'"

---

## 9. Build vs Buy

A classic senior-level judgment question: *"Would you build your own [message queue / feature flag system / API gateway] or use an existing solution?"*

**Senior framing — the decision criteria, not just the conclusion:**

```
Buy/use existing when:
  - It's not your core differentiator (e.g. don't build your own Kafka)
  - A mature, well-supported solution already exists
  - Your team's time is better spent on domain-specific problems

Build when:
  - The existing options don't fit a hard constraint (regulatory, security, latency)
  - It IS your core differentiator / competitive advantage
  - You have the operational maturity to support it long-term (don't build
    what you can't operate)
```

**Example answer:** "For something like a feature flag system, I'd almost always use an existing solution like LaunchDarkly or even a simple config-based approach — it's genuinely not worth building in-house unless you have very unusual requirements. But for something like fraud detection rules specific to ING's risk model, that's exactly the kind of thing you build, because it's your actual competitive and regulatory differentiator — no vendor will have that domain logic."

---

## 10. Questions to Ask Them (Senior-Level)

At senior level, the questions you ask the interviewer matter more — they should demonstrate you're evaluating the role as much as they're evaluating you.

- "What does the path from senior to staff/principal engineer look like here, and what's expected at each step?"
- "How much architectural decision-making authority does a senior engineer have here versus going through an architecture review board?"
- "Can you tell me about a recent significant technical decision the team made, and how that decision was reached?"
- "What's the biggest piece of technical debt the team is currently carrying, and what's the plan for it?"
- "How does the team balance build velocity with the regulatory/compliance review process that's typical in banking?"
- "What does success look like for this role in the first 6 months versus the first year?"

Avoid asking questions you could trivially Google — at senior level, generic questions ("what's the tech stack?") can read as not having done homework.

---

## 11. Quick Recall — Senior Framing Cheat Sheet

```
Every pattern answer needs:    recommendation + when NOT to use it + the cost of choosing wrong
Every design answer needs:     clarifying questions FIRST, then trade-offs, then failure modes
Every disagreement story:      technical reasoning + collaborative process + honest resolution
Every tech debt answer:        business consequence + quantified cost + concrete proposal
Every incident story:          mitigate first, diagnose second, blameless postmortem, concrete fix
Build vs buy:                  is it core differentiator? can we operate it long-term?
Code review priority order:    correctness/safety bugs first, then observability, then style
Migration leadership:          sequence by risk not ease, predefined rollback thresholds, decommission discipline
```

**The one meta-point to remember:** at senior level, "I don't know, but here's how I'd find out" is a stronger answer than confidently guessing. Interviewers are calibrating whether they can hand you ambiguous problems and trust your process — not whether you've memorized every pattern name.

---

*Senior Java Developer addendum — ING Philippines interview preparation*
