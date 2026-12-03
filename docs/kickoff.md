# Project Kickoff — Payment & Fraud Risk Gateway

> Starting context for every new AI session. Read this before running any BMad skill.
> Last updated: 2026-12-03 (after Sprint Planning)

## 1. Goal

Portfolio project for a **Junior Backend Software Engineer** position (Java 17+, Spring Boot/Data/Security,
PostgreSQL, MongoDB, Redis, Kafka/RabbitMQ, microservices, CI/CD, AI-assisted development).

The aim is to impress technical interviewers. The repository must show **working code** and the
**documented AI-assisted process** (BMad Method artifacts under `_bmad-output/`).

## 2. Product summary

An anti-fraud payment gateway with asynchronous risk analysis.

- **Payment API** (Spring Boot 4.1.3, Java 21)
  - `POST /transactions`, authenticated with JWT
  - Checks the `Idempotency-Key` header in Redis before touching PostgreSQL
  - Validates the account balance in PostgreSQL
  - Saves the transaction as `PRELIMINARY_APPROVED`
  - Publishes `TransactionCreatedEvent` to RabbitMQ
  - Responds `201 Created`
- **Fraud Worker** (Spring Boot)
  - Consumes `TransactionCreatedEvent`
  - Applies risk rules: unusual amount, atypical time of day, mismatched geolocation
  - Writes the audit dossier to MongoDB with the result `COMPLETED` or `FRAUD_ALERT`
- **Infrastructure:** everything starts with `docker compose up`
- **Quality:** JUnit 5, Mockito, Testcontainers; API documented with OpenAPI

## 3. Constraints

- Solo developer, junior level. A lean, well-built MVP, not a big system.
- No hard deadline. The first estimate was 2 weeks; about 3 weeks is acceptable on the full track.
  Set a personal end date anyway so the scope stays under control.
- Communication with the AI happens in **Portuguese**. Code, technical names and BMad documents are in **English**.

## 4. Decisions made

| Decision | Choice | Reason |
|---|---|---|
| BMad track | Full BMad Method (lean version) | No hard deadline. PRD → architecture → stories gives traceability to show in the interview |
| Skipped steps | Product Brief, UX, PRFAQ, Brainstorming | README already works as the brief, there is no UI, and the concept is already decided |
| Java version | 21 | LTS. CLAUDE.md says 17+, so 21 still complies |
| Messaging | RabbitMQ only | Kafka would add scope without adding learning value for this MVP |
| Domain naming | English (`PRELIMINARY_APPROVED`, `FRAUD_ALERT`, `COMPLETED`, `/transactions`) | Code is in English |
| Testable time (TD B-1) | `java.time.Clock` bean in both services; no direct `Instant.now()` | Rule and TTL tests must not depend on the wall clock |
| Timings (TD B-2) | Every timing is a property; publisher confirm timeout default 5 s; `test` profile shrinks them | Fast, deterministic retry/outbox tests |
| Failure hooks (TD B-3) | Test-only seams: throw after commit; throw between status update and credit | Prove AD-8 post-commit 5xx and FR-14 atomicity |
| Load-test pass criteria (TD Q-TD1) | p95 < 100 ms **and** error rate < 1% at 50 req/s × 60 s | NFR-1 had no error-rate bar |
| Async settle budget (TD Q-TD2) | Tests wait at most 10 s (test timings) / 30 s (Smoke Test on compose) for settlement | Bounded polling, no sleeps, no flaky waits |
| Idempotency payload match (TD B-4) | SHA-256 of the raw body; byte-different JSON → `422`; documented in OpenAPI + README | Matches AD-8, simplest to reason about |
| Default rule numbers (PRD Q-D) | Threshold 70 · Impossible Travel 70 (900 km/h) · Unusual Amount 40 (3× mean of last 10) · Atypical Time 30 (<5% bucket) · N=5 | Impossible Travel alone flags UJ-2; two weaker rules together flag |
| Rule Configuration versioning | No separate story; PUT appends n+1 in Story 6.1 | v1 seed + `ruleConfigVersion` already built in Epic 4; PRD cut-order item 1 moot |
| Password rule | Min 8 chars, at least one letter and one digit | Simple, testable (AUTH-03) |
| Seed (`APP_SEED_ENABLED=true`) | 2 Account Holders with balance, no dossiers | TEA recommendation |

## 5. Open questions (to settle during the PRD / Architecture)

> **Status after PRD (2026-11-25):** Q1, Q4 and Q5 are settled in the PRD (§7, FR-2, NFR-9). Q2 and Q3 became requirements (FR-9, FR-7); the mechanism choice is still open for Architecture. The personal end date is 2026-12-16 (PRD §7.3).
>
> **Status after Architecture (2026-11-25):** Q2 → hand-rolled transactional outbox with a 500 ms poller (AD-2). Q3 → pessimistic locking, one account per DB transaction (AD-7). Settlement goes through a `RiskAssessedEvent` back to the Payment API, so each service owns its data (AD-1). Stack updated to Spring Boot 4.1.3 / RabbitMQ 4.4 / PostgreSQL 18 / MongoDB 8.0 (supersedes the old CLAUDE.md versions).

1. **README scope vs. MVP.** The README promises a DLQ with exponential backoff, OAuth2/JWT,
   pessimistic *and* optimistic locking, latency under 100ms and GitHub Actions. Decide what is in the MVP
   and move the rest to a "Next steps" section. The README must not promise more than the code delivers.
2. **Dual write (PostgreSQL + RabbitMQ).** Choose between the transactional outbox and a simpler approach,
   and record the reasoning (Architecture step).
3. **Locking strategy** for balance updates: pessimistic or optimistic (Architecture step).
4. **Where JWTs come from.** Options: a simple login endpoint, or a fixed dev key (PRD/Architecture).
5. **Naming of BMAD.** CLAUDE.md and the README explain BMAD as "Breakdown, Model, Architecture, Deliver".
   The official name is believed to be *Breakthrough Method for Agile AI-Driven Development*. Check it at
   https://docs.bmad-method.org/ and fix it.

## 6. BMad roadmap

Run each step in a **fresh session** (`/clear` and then the skill command).

| # | Step | Skill | Required | Status |
|---|---|---|---|---|
| 1 | PRD | `bmad-prd` | yes | ✅ done 2026-11-25 — `_bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md` |
| 2 | Architecture | `bmad-architecture` | yes | ✅ done 2026-11-25 — `_bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md` |
| 3 | Test Design | `bmad-testarch-test-design` | optional (recommended) | ✅ done 2026-12-03 — `_bmad-output/test-artifacts/test-design-architecture.md`, `test-design-qa.md`, `test-design/payment-risk-gateway-handoff.md` |
| 4 | Epics and Stories | `bmad-create-epics-and-stories` | yes | ✅ done 2026-12-03 — `_bmad-output/planning-artifacts/epics.md` (7 epics, 28 stories; elicitation in `_bmad-output/elicitation-epic-list/`) |
| 5 | Sprint Planning | `bmad-sprint-planning` | yes | ✅ done 2026-12-03 — readiness gate PASS; `_bmad-output/implementation-artifacts/sprint-status.yaml` (7 epics, 28 stories, all `backlog`) |
| 6 | Build → Code Review (one cycle per story) | `bmad-build` → `bmad-code-review` | yes | ⬜ |
| 7 | Retrospective (at the end of each epic) | `bmad-retrospective` | optional | ⬜ |

**Next action:** run `/bmad-build` on Story 1.1 (walking skeleton), one branch + PR per story, then `/bmad-code-review`. Epic target dates: E1 12-05, E2 12-07, E3 12-09, E4 12-11, E5 12-13, E6 12-15, E7 12-16. Cut triggers: E4 not done by 12-11 → cut Story 6.2 (FR12); E5 not done by 12-13 → cut PERF-02.
