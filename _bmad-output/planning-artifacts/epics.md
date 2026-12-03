---
status: final
stepsCompleted: [1, 2, 3, 4]
inputDocuments:
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/addendum.md
  - _bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md
  - _bmad-output/test-artifacts/test-design/payment-risk-gateway-handoff.md
  - _bmad-output/test-artifacts/test-design-architecture.md
  - _bmad-output/test-artifacts/test-design-qa.md
---

# payment-risk-gateway - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for payment-risk-gateway, decomposing the requirements from the PRD, UX Design if it exists, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: A visitor can register with username and password, creating a User with the Account Holder role and one Account with Balance 0. Duplicate username → `409`; invalid payload (blank fields, weak password per a stated rule) → `400` with field errors; passwords never stored or logged in plain text.
FR2: A User can exchange valid credentials for a signed JWT carrying identity and role. Valid → `200` with token and expiry; invalid → `401` without revealing whether the username exists; missing/malformed/expired token on protected endpoints → `401`; valid token without the required role → `403`.
FR3: An Admin User exists after first startup, with credentials from environment configuration (not hard-coded). The Admin can log in; the Admin cannot create Transactions or Deposits (`403`). The Admin owns no Account.
FR4: An Account Holder can retrieve their Account id and current Balance. The response reflects every committed Deposit, debit, credit and Reversal; no endpoint exposes another Account Holder's Balance.
FR5: An Account Holder can deposit a positive amount into their own Account with an Idempotency Key. Success increases Balance by exactly the amount and returns `201`; amount ≤ 0 or > 2 decimals → `400`; missing `Idempotency-Key` → `400`; a repeated key credits only once (FR8).
FR6: An Account Holder can create a Transaction to a Payee Account with amount, Payee Account id and Coordinates. Success: Payer debited, Transaction stored `PRELIMINARY_APPROVED`, `201` with id, status and `Location`. Amount ≤ 0 or > 2 decimals → `400`; Payee not found → `404`; Payee = Payer → `422`; insufficient Balance → `422` with nothing debited or recorded; missing/out-of-range Coordinates → `400`. The Payee is not credited yet (Pending Amount).
FR7: Concurrent Balance changes on the same Account never drive it negative or lose an update. With Balance B and K concurrent requests of amount A where K·A > B, exactly ⌊B/A⌋ succeed and the rest return `422`; concurrent Deposits/Reversals are never lost. Covered by an integration test on real PostgreSQL.
FR8: Every Transaction and Deposit request must carry an Idempotency Key, scoped per User and checked in Redis before the relational database is touched. Same key + same payload within 24h → original status and body, nothing re-executed; same key + different payload → `422`; same key in flight → `409`; missing header → `400`; Redis unavailable → `503`, nothing written; only `2xx`/`4xx` stored, a `5xx` releases the key (refined by AD-8: a `5xx` after commit is stored); keys expire after 24h.
FR9: Every Transaction committed as `PRELIMINARY_APPROVED` eventually reaches Risk Analysis, even if the broker is down at creation; it is settled exactly once or parked in the DLQ. Broker stopped → `201` still returned and the event is delivered once the broker is back; a rolled-back Transaction emits no event; Fraud Worker stopped → Transactions stay `PRELIMINARY_APPROVED` and nothing is lost.
FR10: An Account Holder can retrieve a Transaction they are Payer of, by id, with status, amount, Payee and timestamps. Another holder's Transaction → `404` (not `403`); status reflects the committed Risk Analysis outcome.
FR11: Unusual Amount rule fires when the amount exceeds the Payer History baseline by a configurable factor; skipped during Cold Start and recorded as `SKIPPED`; baseline definition configurable.
FR12: Atypical Time rule fires when the time of day falls outside the Payer History time-of-day pattern; skipped during Cold Start; pattern definition configurable.
FR13: Impossible Travel rule fires when the implied speed between the Previous Transaction's Coordinates and the current ones exceeds a configurable maximum (e.g. 900 km/h); skipped with no Previous Transaction; after UJ-2 the next legitimate São Paulo Transaction does not fire it; Brazil → Germany minutes apart fires it.
FR14: The worker sums fired rule points into a Risk Score and compares with the Fraud Threshold. Score < threshold → `COMPLETED` and Payee credited; score ≥ threshold → `FRAUD_ALERT` and Reversal to the Payer, Payee never credited. Status transition and Balance change are atomic.
FR15: Redelivered/retried events never settle twice: one status transition, one credit or Reversal, one Risk Dossier; a Transaction no longer `PRELIMINARY_APPROVED` is not re-settled.
FR16: Every settled Transaction has one Risk Dossier with Transaction id, Payer, Payee, amount, Coordinates, each rule's outcome (`FIRED`/`NOT_FIRED`/`SKIPPED`, points, reason), Risk Score, Fraud Threshold, Rule Configuration version, resulting status and timestamps. For any `FRAUD_ALERT` the dossier alone shows which rules caused it; dossiers are append-only.
FR17: An Admin can read and replace the Rule Configuration (per-rule weight, Fraud Threshold, Cold Start N, amount factor, time-pattern parameters, max travel speed). Takes effect for new analyses without restart; each update creates a new version referenced by dossiers; invalid values (negative weight, threshold ≤ 0, N < 1) → `400`; Account Holders → `403`; sensible defaults on first startup.
FR18: A failing Risk Analysis is retried with exponential backoff up to a configurable max attempts, then goes to the DLQ. A poison message does not block other events; DLQ messages are visible in the RabbitMQ console; the README documents manual replay step by step; a replayed event settles normally and replaying twice is safe; until replayed the Transaction stays `PRELIMINARY_APPROVED` (documented limitation).

### NonFunctional Requirements

NFR1: Fast Path latency — `POST /transactions` p95 < 100 ms on the local compose stack at 50 req/s for 60 s, with error rate < 1% (TD Q-TD1). Committed load-test script and recorded result; README states the measured number; at least one optimization documented with before/after numbers (droppable per cut order §7.3).
NFR2: API contract — every endpoint documented in OpenAPI and browsable in Swagger UI; every request DTO validated with `jakarta.validation`.
NFR3: Error format — one global handler per service, one consistent body (status, code, message, field errors); no stack traces.
NFR4: Security — JWT secret and admin credentials from environment configuration; repo holds only marked dev defaults; passwords hashed with an adaptive algorithm.
NFR5: One-command startup — `docker compose up` starts PostgreSQL, Redis, MongoDB, RabbitMQ, Payment API and Fraud Worker with health checks; seed data opt-in via flag, off by default.
NFR6: Tests — unit tests (JUnit 5, Mockito) for domain logic incl. Risk Rules; Testcontainers integration tests cover FR7, FR8, FR9, FR14, FR15, FR18.
NFR7: CI/CD — GitHub Actions builds and runs unit + integration tests on every push and PR; on version tags publishes both images to GHCR; README shows the status badge.
NFR8: Observability — Actuator health on both services; logs carry the Transaction id across Fast and Slow Path.
NFR9: Documentation integrity — README promises nothing the code doesn't deliver; deferred items under "Next steps"; README and CLAUDE.md use the official BMad name and real workflow.
NFR10: Delivery process evidence — one branch + PR per story, merged only with CI green; Conventional Commits; MVP tagged `v1.0.0`.
NFR11: AI-assisted process evidence — README "How AI was used" section mapping BMad steps to `_bmad-output/` artifacts, pointing to CLAUDE.md, and describing at least three cases where AI output was corrected or rejected.

### Additional Requirements

**Starter / project structure (affects Epic 1 Story 1):** no starter template. Greenfield Maven 3.9 multi-module project: parent `pom.xml` + `event-contracts`, `payment-api`, `fraud-worker`; base packages `com.paymentrisk.{paymentapi,fraudworker,contracts}`; package-by-feature inside each service. Stack: Java 21, Spring Boot 4.1.3 (Spring Framework 7, Security 7, Jackson 3), springdoc-openapi 3.2.0, PostgreSQL 18, MongoDB 8.0, Redis 7.4, RabbitMQ 4.4-management, Testcontainers 2.0.5.

**Architecture decisions (AD-n):**
- AD-1: Service-owned data. Only `payment-api` writes PostgreSQL; `fraud-worker` never connects to it. Settlement goes via `RiskAssessedEvent` consumed by `payment-api`, which applies the decision verbatim.
- AD-2: Transactional outbox. `TransactionCreatedEvent` inserted into `outbox_event.payload` (jsonb) in the same transaction as the debit and Transaction insert (no `REQUIRES_NEW`). `@Scheduled` relay (500 ms, configurable) is the only publisher: `SELECT … FOR UPDATE SKIP LOCKED`, sends payload verbatim, sets `published_at` only on confirmed, non-returned messages; never deletes rows.
- AD-3: At-least-once, unordered delivery; every consumer idempotent by `transactionId`.
- AD-4: Risk Dossier is the worker's source of truth: existing dossier → republish stored `resultEvent`; otherwise evaluate, insert dossier embedding the full `RiskAssessedEvent`, publish it; `DuplicateKeyException` → republish existing. Publish with confirms + `mandatory=true`; ack only after positive confirm; nack/return/timeout throws. Dossiers insert-only.
- AD-5: Exactly-once settlement by conditional `UPDATE … WHERE status = 'PRELIMINARY_APPROVED'`; only if 1 row affected, lock one account and credit Payee or reverse to Payer. 0 rows + known transaction → ack, no-op; unknown `transactionId` → throw (retry, DLQ).
- AD-6: Event contracts v1 as Java records in `event-contracts`; Jackson 3 JSON; amounts as 2-place decimal strings; UTC ISO-8601 instants; additive evolution, unknown fields ignored, `schemaVersion`; AMQP `message-id = eventId`, `correlation-id = transactionId`. `TransactionCreatedEvent` (incl. `previousTransaction`, read after the Payer lock) and `RiskAssessedEvent` shapes as specified.
- AD-7: Pessimistic locking via one `@Lock(PESSIMISTIC_WRITE)` repository method with 2000 ms lock timeout; exactly one account row mutated per DB transaction; `CHECK (balance >= 0)`; lock timeout → `503` `LOCK_TIMEOUT`, proven by an integration test.
- AD-8: One idempotency servlet `Filter` after Spring Security for `POST /accounts/me/deposits` and `POST /transactions`; key `idem:{userId}:{method}:{route}:{Idempotency-Key}`; `SET NX` with owner token, 30 s TTL; stores status, body, `Location`, `Content-Type` and SHA-256 of raw request body with 24 h TTL; owner-checked Lua CAS for finalize/release; `5xx` releases only if the write did not commit (afterCommit attribute).
- AD-9: Topology constants in `event-contracts`; both services declare full topology: `payments.events`, `risk.events` (topic), `dlx` (direct), queues `fraud.transaction-created`, `payments.risk-assessed` with DLX args and `<queue>.dlq`. Publisher confirms (correlated), returns, mandatory, persistent. Stateless retry: 5 attempts, 1 s initial, ×2, max 30 s, configurable; `RejectAndDontRequeueRecoverer`; concurrency 2–4. `rabbitmq_shovel` + management plugins enabled for DLQ replay.
- AD-10: Worker owns Rule Configuration: `GET/PUT /admin/rule-configuration` on `fraud-worker`; append-only versions in MongoDB `rule_configurations` (unique `version`); `PUT` deletes Redis `rules:current`; analysis reads cache (TTL 60 s), falls back to latest MongoDB version when missing or Redis down; defaults seeded as version 1; Atypical Time zone is a parameter (default `America/Sao_Paulo`).
- AD-11: Only `payment-api` issues JWTs (`/auth/login`, HS256, claims `sub=userId`, `role`). Stateless validation, no DB lookup; both services use `NimbusJwtDecoder` over `JWT_SECRET`, map `role` → `ROLE_<role>`, render `401`/`403` as ProblemDetail. Worker requires `ADMIN` on `/admin/**`.
- AD-12: Thin adapters: controllers validate DTO and call one service; listeners and relay deserialize and call one service; `@Transactional` only on service methods; adapters never call repositories.
- AD-13: Payer History = `risk_dossiers` where `payerAccountId` matches, `decision = COMPLETED`, `createdAt < event.createdAt`. Dossiers store `amount` as `Decimal128`, `createdAt` as `Date`; compound index `(payerAccountId, createdAt)`.

**Conventions:**
- UUIDs generated by the application; money `BigDecimal` scale 2 / `NUMERIC(19,2)` / `Decimal128` / decimal string, currency BRL; time `Instant` UTC / `timestamptz` / `Date`.
- Errors: `ProblemDetail` (RFC 9457) with `code` (UPPER_SNAKE) and `errors[]`; one `@RestControllerAdvice` per service; Security `401`/`403` in the same shape.
- Flyway migrations `V<yyyyMMddHHmm>__<description>.sql`; `ddl-auto=validate`; index on `transaction(payer_account_id, created_at)`.
- Redis prefixes: `idem:*` (payment-api), `rules:*` (fraud-worker) only.
- REST paths: `/auth/register`, `/auth/login`, `/accounts/me`, `/accounts/me/deposits`, `/transactions`, `/transactions/{id}` (payment-api :8080); `/admin/rule-configuration` (fraud-worker :8081).
- Logging: MDC `transactionId`, propagated via AMQP `correlation-id`.
- Health: Actuator on both services; Compose health checks on every container; services start after dependencies are healthy.
- Environment: `JWT_SECRET`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `APP_SEED_ENABLED=false`; `.env.example` committed, `.env` not.

**Infrastructure & delivery:**
- Multi-stage `Dockerfile` per service, used by Compose and CI.
- `docker-compose.yml` with 2 services + 4 dependencies and health checks.
- GitHub Actions: build + unit + Testcontainers on push/PR; compose + Smoke Test job; GHCR publish on version tags.
- `load-test/` k6 script + committed result summary; `scripts/smoke-test.sh` (sets a known Rule Configuration first, covers UJ-1, UJ-2, idempotent retry).
- README rewrite per PRD addendum §B (fixes, "Next steps", "How AI was used", DLQ replay procedure, known limitations from architecture "Deferred").

**Testability decisions (TEA):**
- B-1: `java.time.Clock` bean in both services; no direct `Instant.now()`.
- B-2: every timing is a property (relay interval, retry, TTLs, publisher confirm timeout default 5 s); a `test` profile shrinks them.
- B-3: test-only failure hooks — throw after commit (proves AD-8 post-commit `5xx`) and throw between status update and credit (proves FR14 atomicity).
- B-4: idempotency payload match = SHA-256 of raw body; byte-different JSON → `422`; documented in OpenAPI and README.
- Async settle budget: tests poll at most 10 s (test timings) / 30 s (Smoke Test on compose); no sleeps.
- R-012: walking skeleton proves Boot 4 / Jackson 3 / Testcontainers 2 work together, in the first story.
- Gate: every P0 scenario key (e.g. `IK-01`) appears in exactly one story's acceptance criteria; R-001 (idempotency) is a gate blocker.

**Deferred decision to settle inside a story:** default rule numbers (weights, threshold, N, factors, max speed) are decided in the first Risk Analysis story (PRD Q-D).

### UX Design Requirements

N/A — API-only product, no UI.

### FR Coverage Map

FR1: Epic 1 - Story 1.3 (register)
FR2: Epic 1 - Story 1.4 (login, JWT), Story 1.5 (401 on protected endpoints)
FR3: Epic 1 - Story 1.6 (Admin bootstrap); Admin 403 on deposits/transactions enforced in Stories 2.1 and 3.2, proven in Story 6.1 (AUTH-09)
FR4: Epic 1 - Story 1.5 (view own account); Story 4.4 proves the balance reflects credits and Reversals (ACC-05)
FR5: Epic 2 - Story 2.1 (deposit), Story 2.2 (idempotent deposit)
FR6: Epic 3 - Story 3.2 (create Transaction)
FR7: Epic 2 - Story 2.1 (concurrent deposits); Epic 3 - Story 3.4 (concurrent debits); Epic 5 - Story 5.3 (credit/Reversal concurrency)
FR8: Epic 2 - Story 2.2 (filter, deposit route), Story 2.3 (failure semantics); Epic 3 - Story 3.2 (transaction route)
FR9: Epic 3 - Story 3.2 (outbox write), Story 3.5 (relay); Epic 4 - Story 4.3 (consumption), Story 4.5 (end to end)
FR10: Epic 3 - Story 3.3 (query a Transaction)
FR11: Epic 4 - Story 4.2 (Unusual Amount), Story 4.3 (Payer History query)
FR12: Epic 6 - Story 6.2 (Atypical Time; cuttable, cut-order item 2)
FR13: Epic 4 - Story 4.2 (Impossible Travel); Story 3.2 supplies `previousTransaction`
FR14: Epic 4 - Story 4.2 (scoring), Story 4.4 (settlement); Epic 5 - Story 5.3 (atomicity under failure)
FR15: Epic 4 - Story 4.3 (dossier dedup), Story 4.4 (conditional settlement)
FR16: Epic 4 - Story 4.3 (Risk Dossier, incl. `ruleConfigVersion`)
FR17: Epic 4 - Story 4.1 (defaults seeded as v1); Epic 6 - Story 6.1 (Admin GET/PUT, append-only versions)
FR18: Epic 5 - Story 5.1 (retry, DLQ), Story 5.2 (replay, README procedure)

NFR coverage: NFR1 E7 · NFR2/NFR3/NFR6/NFR10 every epic · NFR4 E1 · NFR5 E1 infra / E7 full · NFR7 E1 build+tests / E7 GHCR+smoke · NFR8 E1 health / E3 MDC / E5 OBS-01 · NFR9, NFR11 E7 (README grows per epic)

P0 check (validated 2026-12-03): all 85 TEA scenario keys appear in story acceptance criteria, and every P0 key is owned by exactly one story. Ownership rule: IK-01, IK-04 and IK-09 are owned by Story 2.2; Story 3.2 only extends their parameter lists to the transaction route (no new keys). AUTH-07 is owned by Story 1.5; later stories only add endpoints to its list.

## Epic List

Seven epics, linear flow E1 → E7, each with a target date (personal end date 2026-12-16). Refined by Advanced Elicitation round 1 (`_bmad-output/elicitation-epic-list/`).

### Epic 1: Account Holders can register, log in and see their account on a one-command stack — target 12-05
A visitor registers, logs in, receives a JWT and sees their Account with Balance 0. The Admin exists from first startup. `docker compose up` brings up the infra with health checks. CI is green from the first PR, and the README skeleton exists.
**FRs:** FR1, FR2, FR3, FR4 · **NFRs:** NFR4, NFR5 (infra), NFR7 (build + tests), NFR8 (Actuator health)
**Notes:**
- Story 1.1 is time-boxed to ~1 day. Scope: modules, R-012 proof, compose, CI, README skeleton, and one container test (PostgreSQL).
- B-1 (`Clock`), B-2 (timing properties) and ProblemDetail + global advice go in Story 1.2.
- The container test for each other dependency arrives with the first story that uses it.
- ARCH-01 rules start here.

**Gate:** AUTH-04..AUTH-07, ACC-02, ARCH-01, container tests green in CI.

### Epic 2: Account Holders can fund their account safely — target 12-07
Deposit with idempotency. A retry never credits twice, and concurrent deposits are never lost.
**FRs:** FR5, FR8, FR7 (concurrent deposits)
**Notes:**
- The AD-8 filter is introduced here (deposit route), along with AD-7 locking.
- The B-3 "throw after commit" hook is built here, once.

**Gate:** IK-01..IK-11 (deposit route), ACC-03, CC-04. (CC-02 moved to Epic 3: it needs debits.)

### Epic 3: Payers send money instantly, and every payment reaches the fraud queue — target 12-09
Create a Transaction and get `201 PRELIMINARY_APPROVED`, then query its status. The event reaches `fraud.transaction-created` even if the broker was down when the Transaction was created.
**FRs:** FR6, FR7 (debits), FR9 (emission), FR10
**Notes:**
- Covers AD-6 contracts, AD-2 outbox + relay and AD-9 topology.
- `POST /transactions` is registered in the AD-8 filter. The transaction route is added to the IK-01/IK-09 parameters, with no new keys. R-001 also blocks closing this epic.
- MDC `transactionId` + AMQP `correlation-id` propagation starts in the first story that logs a Transaction.

**Gate:** TX-01, TX-02, CC-01, CC-02, CT-01, OB-01..OB-04, IK-01/IK-04/IK-09 (transaction route).

### Epic 4: Every payment gets a verdict and settles — the money moves — target 12-11
The worker evaluates Unusual Amount and Impossible Travel against the seeded default Rule Configuration (v1), writes the Risk Dossier and publishes `RiskAssessedEvent`. `payment-api` then settles exactly once: it credits the Payee or reverses to the Payer. UJ-1 and UJ-2 work end to end.
**FRs:** FR11, FR13, FR14, FR15, FR16, FR9 (end to end)
**Notes:**
- Depends on E3 (AD-6 contracts, AD-9 topology).
- Covers AD-1, AD-4, AD-5 (conditional transition) and AD-13. AD-10 is read-side only here: defaults seeded as v1, plus the cache.
- Default rule numbers (Q-D) are decided here.
- The happy-path Smoke Test (UJ-1) starts running in CI.

**Gate:** RU-01, RU-05, AN-01..AN-03, ST-01..ST-04, E2E-01 (UJ-1).

### Epic 5: Failures never lose money — target 12-13
Failures go through retry with backoff and then to the DLQ, with safe replay. Settlement stays atomic under injected failure, concurrent credits and Reversals never lose updates, and logs follow a Transaction across both services.
**FRs:** FR18, FR7 (credit/Reversal concurrency), FR14 (atomicity under failure) · **NFR:** NFR8 (OBS-01)
**Notes:** reuses the B-3 hook from E2 and adds an injection point between the status update and the credit.
**Gate:** RS-01, RS-02, CC-03, OBS-01.

### Epic 6: The Admin tunes fraud detection at runtime — target 12-15
`GET/PUT /admin/rule-configuration` on the worker, with JWT validation (AD-11), the Atypical Time rule, and versioned configurations.
**FRs:** FR17, FR12
**Notes:**
- Story order: (1) Admin endpoint + cache invalidation + append-only versions (not cuttable; the Smoke Test needs it), (2) FR12 Atypical Time (cuttable, last).
- Versioning has no separate story: Epic 4 already seeds v1 with a unique `version` index and records `ruleConfigVersion`, so PUT appending n+1 costs the same as overwriting. PRD cut-order item 1 is therefore moot (decided 2026-12-03).

**Gate:** RC-01, RC-03, RU-04, AUTH-08, AUTH-09. (RU-05 scoring moved to Epic 4.)

### Epic 7: An interviewer can verify the whole system in minutes — target 12-16
Full Smoke Test on a fresh clone, load test with measured p95, images on GHCR, README completed, tag `v1.0.0`.
**NFRs:** NFR1, NFR5 (full), NFR7 (GHCR + smoke job), NFR9, NFR11
**Gate:** E2E-02..E2E-05, PERF-01 recorded.

### Cross-cutting (every epic)

- NFR2 and NFR3 apply to every new endpoint.
- NFR6: unit tests + Testcontainers tests are written in the story that introduces the behavior.
- NFR10: one branch + PR per story, merged only with CI green.
- Each epic appends its section to the README.

### Schedule triggers (PRD §7.3 cut order)

- E4 not done by 12-11 → cut FR12 Atypical Time (Story 6.2).
- E5 not done by 12-13 → cut the load-test before/after optimization.



## Epic 1: Account Holders can register, log in and see their account on a one-command stack

A visitor registers, logs in, receives a JWT and sees their Account with Balance 0; the Admin exists from first startup; the whole stack starts with `docker compose up` and CI is green from the first PR. Covers FR1–FR4. Gate: AUTH-04..AUTH-07, ACC-02, ARCH-01, container tests green in CI. Target 2026-12-05.

### Story 1.1: Walking skeleton — the stack builds, starts and passes CI

As the builder,
I want a multi-module project that builds, starts with `docker compose up`, and passes CI on its first PR,
So that every later story lands on a proven Boot 4 / Jackson 3 / Testcontainers 2 base.

**Acceptance Criteria:**

**Given** a fresh clone
**When** `mvn verify` runs
**Then** the parent POM builds `event-contracts`, `payment-api` and `fraud-worker` on Java 21 / Spring Boot 4.1.3, with base packages `com.paymentrisk.{contracts,paymentapi,fraudworker}`
**And** `payment-api` has a Testcontainers 2 PostgreSQL 18 test that boots the context and runs Flyway, which proves R-012

**Given** a `.env` copied from `.env.example`
**When** `docker compose up` runs
**Then** PostgreSQL 18, Redis 7.4, MongoDB 8.0 and RabbitMQ (`4.4-management`, `rabbitmq_shovel` + `rabbitmq_shovel_management` enabled) start with health checks
**And** `payment-api` (:8080) and `fraud-worker` (:8081) start from multi-stage Dockerfiles only after their dependencies are healthy, and both answer `GET /actuator/health` with `UP`

**Given** a push or pull request
**When** GitHub Actions runs
**Then** it builds and runs unit + Testcontainers tests
**And** `.env` is git-ignored, `.env.example` holds only clearly marked dev values, and a secret scan passes (SEC-01)

**And** a README skeleton exists with the sections "Run", "Architecture", "Next steps" and "How AI was used", plus the CI badge
**And** the story is time-boxed to about 1 day. Container tests for Redis, MongoDB and RabbitMQ are added by the first story that uses each one.

### Story 1.2: Consistent errors, API docs, testable time and architecture rules

As an API client,
I want every error in one ProblemDetail shape and every endpoint browsable in Swagger UI,
So that I can integrate without guessing at response formats.

**Acceptance Criteria:**

**Given** any error in `payment-api` (400/401/403/404/409/422/503)
**When** it is rendered
**Then** the body is an RFC 9457 `ProblemDetail` with `code` (UPPER_SNAKE) and, for validation errors, `errors[]`, with no stack trace (ERR-01, payment-api part). The handler is a single `@RestControllerAdvice`.

**Given** either service is running
**When** `/swagger-ui.html` and `/v3/api-docs` are opened
**Then** springdoc-openapi 3.2.0 serves the docs

**Given** the code base
**When** the unit tests run
**Then** ArchUnit enforces ARCH-01: `@Transactional` appears only on service methods, controllers and listeners never call repositories, and `fraud-worker` has no JPA or PostgreSQL dependency
**And** both services expose a `java.time.Clock` bean, and an ArchUnit rule forbids direct `Instant.now()` and `LocalDateTime.now()` in production code (B-1)
**And** the timing-property pattern is in place: timings are typed `@ConfigurationProperties` values, and a `test` profile shrinks them (B-2). Each later story that introduces a timing (lock timeout, idempotency claim TTL, relay interval, publisher confirm timeout default 5 s, rules cache TTL, retry) adds it to this pattern.

### Story 1.3: Register as an Account Holder

As a visitor,
I want to register with a username and password,
So that I get a user and an account with balance 0 to transact with.

**Acceptance Criteria:**

**Given** a valid username and password
**When** I `POST /auth/register`
**Then** I get `201`, and a User with role `ACCOUNT_HOLDER` plus one Account with balance `0.00` are created in one transaction (AUTH-01)
**And** the Flyway migration creates only the `app_user` and `account` tables (`NUMERIC(19,2)`, `CHECK (balance >= 0)`, UUIDs generated by the application)

**Given** an existing username
**When** I register again
**Then** I get `409` with `code` `USERNAME_TAKEN` (AUTH-02)

**Given** blank fields, or a password shorter than 8 characters or without at least one letter and one digit
**When** I register
**Then** I get `400` with `errors[]` (AUTH-03)
**And** the password rule (minimum 8 characters, at least one letter and one digit) is documented in OpenAPI, and its boundaries are covered by unit tests

**Given** any registration
**When** the database and logs are inspected
**Then** the password exists only as an adaptive hash (BCrypt) and never appears in logs (AUTH-04)

### Story 1.4: Log in and receive a JWT

As a registered user,
I want to exchange my credentials for a signed JWT,
So that I can call protected endpoints.

**Acceptance Criteria:**

**Given** valid credentials
**When** I `POST /auth/login`
**Then** I get `200` with a token and its expiry, and the token is HS256 over `JWT_SECRET` with claims `sub = userId` and `role` (AUTH-05)

**Given** a wrong password, or a username that does not exist
**When** I log in
**Then** both cases return an identical `401` ProblemDetail, so usernames cannot be enumerated (AUTH-06)

**And** `payment-api` validates tokens statelessly with `NimbusJwtDecoder` (no database lookup), maps `role` to `ROLE_<role>`, and renders `401` and `403` as ProblemDetail (AD-11)

### Story 1.5: View my own account

As an Account Holder,
I want to see my account id and balance,
So that I know how much I can spend.

**Acceptance Criteria:**

**Given** I am logged in as an Account Holder
**When** I `GET /accounts/me`
**Then** I get my account id and balance (ACC-01)

**Given** any route of `payment-api`
**When** I try to read another holder's balance (by id or by any parameter)
**Then** no such route exists: only `/me` is exposed, and ids from other users are never accepted (ACC-02)

**Given** a missing, malformed, expired or wrongly signed token
**When** I call any protected endpoint of `payment-api`
**Then** I get a `401` ProblemDetail
**And** the test is parametrized over a list of protected endpoints, and later stories add their endpoints to that list (AUTH-07)

### Story 1.6: Admin exists from first startup

As the bank owner,
I want an Admin user created from environment configuration,
So that I can manage the rules without hard-coded credentials.

**Acceptance Criteria:**

**Given** `ADMIN_USERNAME` and `ADMIN_PASSWORD` are set
**When** `payment-api` starts
**Then** an Admin user with role `ADMIN` and no Account exists, and creating it is idempotent across restarts
**And** the Admin can log in (AUTH-10)

**Given** I am logged in as the Admin
**When** I `GET /accounts/me`
**Then** I get `403`

**And** no admin credential is hard-coded in the repository; `.env.example` holds marked dev values only

## Epic 2: Account Holders can fund their account safely

An Account Holder deposits money with idempotency: a retry never credits twice, and concurrent deposits are never lost. Covers FR5, FR8, FR7 (deposits). Gate: IK-01..IK-11 (deposit route), ACC-03, CC-04 (R-001 gate blocker). Target 2026-12-07.

### Story 2.1: Deposit into my own account

As an Account Holder,
I want to deposit a positive amount into my account,
So that I have balance to pay with.

**Acceptance Criteria:**

**Given** I am an Account Holder with balance B
**When** I `POST /accounts/me/deposits` with amount A
**Then** I get `201` and my balance is exactly B + A (ACC-03)
**And** the Flyway migration creates only the `deposit` table

**Given** an amount ≤ 0 or with more than 2 decimal places
**When** I deposit
**Then** I get `400` with `errors[]`, and a shared money validator covers the boundaries in unit tests; the Transaction story reuses it (ACC-04)

**Given** a balance change
**When** the code is inspected
**Then** the account is loaded only through the single `@Lock(PESSIMISTIC_WRITE)` repository method (lock timeout 2000 ms) and mutated through `Account.credit()`, and each database transaction mutates exactly one account row (AD-7)

**Given** another connection holds the account row lock for more than 2 s
**When** I deposit
**Then** I get `503` with code `LOCK_TIMEOUT` and nothing is credited (CC-04)

**Given** a write that would make the balance negative
**When** it reaches the database
**Then** `CHECK (balance >= 0)` rejects it (CC-05)

**Given** K concurrent deposits on the same account
**When** they all commit
**Then** the final balance equals B plus the sum of all deposits (FR7, deposit part)

**And** an Admin calling the endpoint gets `403` (FR3)
**And** the endpoint joins the AUTH-07 protected-endpoint list
**And** the idempotency check arrives in Story 2.2; Epic 2 does not close without it

### Story 2.2: Idempotent deposits — replay, mismatch and in-flight

As an Account Holder,
I want a retried deposit to return the original result instead of crediting twice,
So that a network retry never duplicates money.

**Acceptance Criteria:**

**Given** one servlet `Filter` ordered after Spring Security and registered for `POST /accounts/me/deposits` (AD-8)
**When** a request arrives
**Then** the Redis key `idem:{userId}:{method}:{route}:{Idempotency-Key}` is claimed with `SET NX` and an owner token (30 s TTL) before any PostgreSQL access
**And** a Redis Testcontainers test is added here

**Given** the same key and the same raw body within 24 h
**When** I repeat the deposit
**Then** I get the original status, body, `Location` and `Content-Type`, and nothing runs again (same balance, same row count) (IK-01)

**Given** the same key with a byte-different body
**When** I repeat
**Then** I get `422`; the comparison is the SHA-256 of the raw body (B-4), documented in the OpenAPI description of `Idempotency-Key` and in the README (IK-02)

**Given** the first request is still in flight
**When** the same key arrives
**Then** I get `409` (IK-03)

**Given** no `Idempotency-Key` header
**When** I deposit
**Then** I get `400` (IK-04, deposit route)

**Given** a stored `4xx` response (e.g. `400`)
**When** I repeat after the account state has changed
**Then** I get the identical stored response (IK-06)

**Given** two users sending the same key
**When** both deposit
**Then** they are independent (IK-09, per-user part)

**Given** a finished request
**When** Redis is inspected
**Then** the claim TTL is 30 s and the stored TTL is 24 h, checked without waiting (IK-10)

**Given** an unauthenticated request carrying `Idempotency-Key`
**When** it is rejected with `401`
**Then** no Redis key was claimed (AUTH-11)

### Story 2.3: Idempotency under failure — Redis down, 5xx, stale owners

As an Account Holder,
I want a deposit to be safe even when Redis or the server fails,
So that no failure leads to a double credit or a lost retry.

**Acceptance Criteria:**

**Given** Redis is unavailable
**When** I deposit
**Then** I get `503` and PostgreSQL receives zero writes (IK-05)

**Given** a `5xx` **before** commit (e.g. the `LOCK_TIMEOUT` of CC-04)
**When** I retry with the same key
**Then** the key was released and the retry executes exactly once (IK-07)

**Given** a test-only hook that throws **after** commit (B-3, active only in the test configuration)
**When** the `5xx` is returned and I retry with the same key
**Then** the stored response is replayed and there is no second credit; the decision comes from a request attribute set by an `afterCommit` synchronization (IK-08)

**Given** an owner whose claim expired and was re-claimed by another request
**When** the stale owner tries to finalize or release
**Then** the owner-checked Lua compare-and-set refuses it (IK-11)

**And** the B-3 hook is built once here; Epic 5 reuses it with a new injection point

## Epic 3: Payers send money instantly, and every payment reaches the fraud queue

A Payer creates a Transaction and gets `201 PRELIMINARY_APPROVED` in milliseconds, then queries its status; the TransactionCreatedEvent reaches `fraud.transaction-created` even if the broker was down at creation. Covers FR6, FR7 (debits), FR9 (emission), FR10. Gate: TX-01, TX-02, CC-01, CC-02, CT-01, OB-01..OB-04, IK-01/IK-04/IK-09 (transaction route). Target 2026-12-09.

### Story 3.1: Event contracts v1 and messaging topology constants

As the fraud worker (consumer of payment events),
I want versioned event records and topology constants shared by both services,
So that producer and consumer never disagree on shape, units or names.

**Acceptance Criteria:**

**Given** the `event-contracts` module (depending only on `jackson-annotations`)
**When** it is built
**Then** it contains the records `TransactionCreatedEvent` and `RiskAssessedEvent` with the AD-6 fields, and constants for every exchange, queue, routing key and DLX argument of AD-9

**Given** golden JSON files for both events
**When** they are serialized and deserialized with Jackson 3
**Then** `amount` is `"80.00"`, instants are UTC ISO-8601, and `previousTransaction` may be `null` (CT-01)

**Given** JSON with unknown fields
**When** it is deserialized
**Then** the unknown fields are ignored and `schemaVersion` is present (CT-02)

### Story 3.2: Create a Transaction (Fast Path)

As a Payer,
I want to send money to another account and get an immediate answer,
So that checkout never waits for fraud analysis.

**Acceptance Criteria:**

**Given** balance ≥ A, a valid Payee and valid Coordinates
**When** I `POST /transactions` with an `Idempotency-Key`
**Then** I get `201` with id, status `PRELIMINARY_APPROVED` and `Location`; the Payer is debited, the Payee is **not** credited, and exactly one `outbox_event` row with the contract payload (jsonb) is written in the same database transaction (TX-01, OB-01)
**And** the Flyway migration creates only `transaction` (index `(payer_account_id, created_at)`) and `outbox_event`

**Given** insufficient balance
**When** I pay
**Then** I get `422` with code `INSUFFICIENT_BALANCE`, and there is no debit, no transaction row and no outbox row (TX-02)

**Given** a failure after the outbox insert
**When** the database transaction rolls back
**Then** neither the outbox row nor a message exists (OB-02)

**Given** an unknown Payee, or a Payee equal to the Payer
**When** I pay
**Then** I get `404` `PAYEE_NOT_FOUND` / `422` `SAME_ACCOUNT` (TX-03)

**Given** missing Coordinates, lat ∉ [-90, 90], lon ∉ [-180, 180], or an invalid amount
**When** I pay
**Then** I get `400` with `errors[]`, reusing the money validator from Story 2.1 (TX-04)

**Given** a Payer with earlier transactions
**When** the event is built
**Then** `previousTransaction` is the most recent one that is not `FRAUD_ALERT` (pending ones count), or `null` when none exists; it is read after the Payer lock, and `createdAt` is taken from the `Clock` after the lock (TX-05)

**Given** `Account.debit()` / `Account.credit()`
**When** a result would be negative
**Then** the domain rejects it, with scale 2 (TX-06)

**And** the route is registered in the AD-8 filter, and the IK-01, IK-04 and IK-09 tests (owned by Story 2.2) get the transaction route added to their parameters, including replay of a stored `422` (R-001 also blocks closing Epic 3)
**And** an Admin gets `403`, and the endpoint joins the AUTH-07 list
**And** MDC `transactionId` is set as soon as the id is generated

### Story 3.3: Query a Transaction

As a Payer,
I want to check a transaction's status by id,
So that I learn the final outcome after the instant answer.

**Acceptance Criteria:**

**Given** a transaction I paid
**When** I `GET /transactions/{id}`
**Then** I see its status, amount, Payee and timestamps

**Given** another holder's transaction, or an unknown id
**When** I query it
**Then** I get `404` (never `403`)

**And** the endpoint joins the AUTH-07 list

### Story 3.4: Balance stays consistent under concurrent payments

As a Payer,
I want simultaneous payments and deposits never to overdraw my account or lose money,
So that my balance can always be trusted.

**Acceptance Criteria:**

**Given** balance B and K concurrent payments of A with K·A > B
**When** they run against real PostgreSQL
**Then** exactly ⌊B/A⌋ succeed, the rest get `422`, and the final balance is B − ⌊B/A⌋·A (CC-01)
**And** K and the Hikari pool size are recorded in the test, chosen so the cumulative lock hold stays < 2 s (TC-7)

**Given** deposits concurrent with debits on the same account
**When** all commit
**Then** no update is lost (CC-02)

### Story 3.5: Outbox relay publishes every payment, even after a broker outage

As a Payer,
I want my payment to reach fraud analysis even if the broker was down when I paid,
So that no transaction is stuck forever without analysis.

**Acceptance Criteria:**

**Given** `payment-api` starts
**When** it connects to RabbitMQ
**Then** it declares the full AD-9 topology from the `event-contracts` constants
**And** a RabbitMQ Testcontainers test is added here

**Given** unpublished outbox rows
**When** the `@Scheduled` relay runs (interval configurable, default 500 ms)
**Then** it reads with `FOR UPDATE SKIP LOCKED`, publishes `payload` verbatim with confirms, `mandatory=true` and persistent delivery, and never deletes rows

**Given** the broker is stopped
**When** I pay
**Then** I get `201`, and once the broker is back the event is delivered without manual action and `published_at` is set (OB-03)

**Given** a nack, a confirm timeout (5 s) or a returned (unroutable) message
**When** the relay publishes
**Then** `published_at` stays null and the row is retried (OB-04)

**Given** two relays running at once
**When** they process the table
**Then** each row is published once (OB-05)

**Given** a published message
**When** it is inspected
**Then** `message-id = eventId`, `correlation-id = transactionId`, it is persistent, and the payload is verbatim (OB-06)
**And** the relay puts `transactionId` in MDC

**Given** no consumer exists yet
**When** payments are created
**Then** they stay `PRELIMINARY_APPROVED` and the message waits in `fraud.transaction-created` (depth ≥ 1) (OB-07)

## Epic 4: Every payment gets a verdict and settles — the money moves

The Fraud Worker evaluates Unusual Amount and Impossible Travel against the seeded default Rule Configuration, writes the Risk Dossier and publishes `RiskAssessedEvent`; `payment-api` settles exactly once (credit the Payee or Reversal to the Payer). UJ-1 and UJ-2 work end to end. Covers FR11, FR13, FR14, FR15, FR16, FR9 (end to end). Depends on Epic 3 (AD-6 contracts, AD-9 topology). Gate: RU-01, RU-05, AN-01..AN-03, ST-01..ST-04, E2E-01. Target 2026-12-11.

**Default rule numbers (PRD Q-D, decided 2026-12-03):** Fraud Threshold 70 · Impossible Travel weight 70, max speed 900 km/h · Unusual Amount weight 40, factor 3× the mean of the last 10 `COMPLETED` · Atypical Time weight 30, fires when the hour-of-day bucket holds < 5% of the Payer History, zone `America/Sao_Paulo` (rule implemented in Epic 6) · Cold Start N = 5.

### Story 4.1: Default Rule Configuration and its cached read path

As the bank owner,
I want sensible fraud rules in force from first startup,
So that every payment is analyzed even before anyone tunes the rules.

**Acceptance Criteria:**

**Given** an empty `rule_configurations` collection
**When** `fraud-worker` starts
**Then** it seeds version 1 with the default rule numbers above (Atypical Time parameters included) and a unique index on `version` (RC-05)
**And** MongoDB and Redis Testcontainers tests are added to the worker

**Given** an analysis needs the configuration
**When** it reads it
**Then** it uses Redis `rules:current` (TTL 60 s); on a miss it loads the latest MongoDB version and repopulates the cache (AD-10)

**Given** Redis is unavailable
**When** an analysis reads the configuration
**Then** it falls back to the latest MongoDB version without failing (RC-04)

### Story 4.2: Impossible Travel, Unusual Amount and scoring

As the bank owner,
I want each payment scored by the risk rules,
So that suspicious payments are flagged consistently and explainably.

**Acceptance Criteria:**

**Given** São Paulo → Berlin a few minutes apart
**When** Impossible Travel evaluates
**Then** it fires; the same city does not fire; no `previousTransaction` gives `SKIPPED`; a speed exactly equal to the maximum is covered by a boundary test (RU-01)

**Given** Δt = 0 or a negative Δt
**When** Impossible Travel evaluates
**Then** no exception is thrown and the outcome is defined (RU-02)

**Given** a Payer History with fewer than N, exactly N, or more than N entries
**When** Unusual Amount evaluates
**Then** fewer than N gives `SKIPPED`, exactly N evaluates, and the factor boundary is tested (RU-03)

**Given** a set of rule outcomes
**When** the score is computed
**Then** it is the sum of fired weights (`SKIPPED` = 0); score ≥ threshold gives `FRAUD_ALERT`, below gives `COMPLETED` (RU-05)

**And** every outcome carries `FIRED` / `NOT_FIRED` / `SKIPPED`, points and a short reason
**And** the rules are pure, unit-tested domain code that takes time from the `Clock`

### Story 4.3: Risk analysis writes the dossier and publishes the verdict

As the bank owner,
I want every payment analyzed once with an auditable dossier,
So that I can always explain why a payment was approved or flagged.

**Acceptance Criteria:**

**Given** `fraud-worker` starts
**When** it connects to RabbitMQ
**Then** it declares the full AD-9 topology from the same constants, in any start order, without `PRECONDITION_FAILED` (RS-03)

**Given** a `TransactionCreatedEvent`
**When** the listener consumes it
**Then** Payer History is queried from `risk_dossiers` (same Payer, `COMPLETED`, `createdAt < event.createdAt`, current excluded, `Decimal128`, index `(payerAccountId, createdAt)`) (RU-06)
**And** a dossier with every FR16 field, the `ruleConfigVersion` and the complete `RiskAssessedEvent` embedded as `resultEvent` is inserted, and that stored event is published with confirm and `mandatory=true` before the message is acked (AN-01)

**Given** the same event twice
**When** it is processed
**Then** there is one dossier, and the stored `resultEvent` is republished byte-equal (AN-02)

**Given** concurrent duplicate deliveries
**When** both try to insert
**Then** the `DuplicateKeyException` path republishes the stored event and one dossier exists (AN-03)

**Given** a `FRAUD_ALERT`
**When** the dossier is read alone
**Then** it names the fired rules with points and reasons, and dossiers are never updated (AN-05)

**And** the listener sets MDC `transactionId` from the AMQP `correlation-id`

### Story 4.4: Settle the verdict exactly once

As a Payer or Payee,
I want the fraud verdict applied to balances exactly once,
So that the Payee gets paid, or I get my money back, without duplicates.

**Acceptance Criteria:**

**Given** a `RiskAssessedEvent` with decision `COMPLETED`
**When** `payment-api` consumes `payments.risk-assessed`
**Then** in one database transaction it runs `UPDATE … WHERE status = 'PRELIMINARY_APPROVED'`, and only if 1 row was affected locks the Payee and credits it exactly once (ST-01)

**Given** decision `FRAUD_ALERT`
**When** it is consumed
**Then** the Reversal returns the amount to the Payer and the Payee is never credited (ST-02)

**Given** a duplicate `RiskAssessedEvent`
**When** it is consumed
**Then** 0 rows are updated, the message is acked, and no balance changes (ST-03)

**Given** concurrent duplicates
**When** they are consumed
**Then** exactly one credit happens (ST-04)

**Given** deposits, debits, credits and Reversals on an account
**When** I `GET /accounts/me`
**Then** the balance reflects all of them (ACC-05)

**And** `payment-api` applies the `decision` verbatim and never re-evaluates risk (AD-1); the listener sets MDC from the `correlation-id`

### Story 4.5: Happy-path Smoke Test runs in CI

As an interviewer,
I want a script that proves the main journey on the real stack,
So that I can trust the system works end to end.

**Acceptance Criteria:**

**Given** the stack running under `docker compose`
**When** `scripts/smoke-test.sh` runs
**Then** it registers two users with unique names, logs in, deposits 500, pays 80, polls with a bounded budget (30 s, no sleeps) until `COMPLETED`, and checks the Payee received +80 (E2E-01)
**And** it prints a pass/fail summary and exits 0 on success, non-zero otherwise

**Given** a push or pull request
**When** CI runs
**Then** a job starts the compose stack (`--wait`) and runs the Smoke Test

## Epic 5: Failures never lose money

Failures go through retry with exponential backoff and then to the DLQ, with a safe, documented replay; settlement stays atomic under injected failure; concurrent credits and Reversals never lose updates; logs follow one Transaction across both services. Covers FR18, FR7 (credit/Reversal concurrency), FR14 (atomicity under failure), NFR8 (OBS-01). Gate: RS-01, RS-02, CC-03, OBS-01. Target 2026-12-13.

### Story 5.1: Retry with exponential backoff, then DLQ

As a Payer,
I want a failing analysis or settlement retried and then parked, never dropped,
So that one bad message never loses my money or blocks other payments.

**Acceptance Criteria:**

**Given** both consumers
**When** they are configured
**Then** they use stateless retry with 5 attempts in total, 1 s initial interval, multiplier 2, max 30 s, all configurable (shrunk in the `test` profile), then `RejectAndDontRequeueRecoverer`, with listener concurrency 2–4 (AD-9)

**Given** a poison message on `fraud.transaction-created`
**When** it keeps failing
**Then** after the configured attempts with backoff it lands in `fraud.transaction-created.dlq`, while a healthy event is processed meanwhile (RS-01)

**Given** the `RiskAssessedEvent` publish is returned or nacked
**When** the worker handles the event
**Then** the message is not acked, is retried, and ends in the DLQ, with no second dossier (AN-04)

**Given** a `RiskAssessedEvent` with an unknown `transactionId`
**When** `payment-api` consumes it
**Then** it throws, is retried, and lands in `payments.risk-assessed.dlq` (ST-05)

**Given** a malformed JSON message
**When** it is consumed
**Then** it reaches the DLQ, and the test documents whether it was retried (RS-04)

### Story 5.2: Safe DLQ replay, documented step by step

As the operator (builder or interviewer),
I want to move a DLQ message back to its main queue and have it settle once,
So that a parked payment can be recovered without risk of duplication.

**Acceptance Criteria:**

**Given** a message in a DLQ
**When** it is moved back to its main queue (the test uses the same mechanism as the shovel)
**Then** the Transaction settles once, and replaying it twice is safe (RS-02)

**And** the README documents the manual replay for **both** DLQs, step by step, through the RabbitMQ management console with the shovel plugin
**And** the README lists the known limitations: a parked Transaction stays `PRELIMINARY_APPROVED`; Payer History counts a `COMPLETED` decision whose settlement is still in a DLQ; a still-pending fraudulent Transaction can fire Impossible Travel on the next legitimate one

### Story 5.3: Settlement stays atomic under failure and concurrency

As a Payer or Payee,
I want a crash mid-settlement or concurrent balance changes never to leave my balance wrong,
So that status and money always agree.

**Acceptance Criteria:**

**Given** the B-3 hook from Story 2.3 with a new injection point between the status update and the credit
**When** it throws during settlement
**Then** both are rolled back (status still `PRELIMINARY_APPROVED`, balance unchanged), and the redelivery settles normally (ST-06)

**Given** Payee credits and Payer Reversals running concurrently with debits on the same accounts
**When** all commit
**Then** no update is lost (CC-03)

### Story 5.4: One Transaction traceable across both services

As an operator,
I want to follow one Transaction in the logs from request to settlement,
So that I can diagnose any payment end to end.

**Acceptance Criteria:**

**Given** a payment that is created, analyzed and settled
**When** the logs are captured
**Then** `transactionId` is in the MDC of the request, the outbox relay, the worker listener and the settlement listener (OBS-01)

**And** propagation across services happens only through the AMQP `correlation-id`, never through the payload

## Epic 6: The Admin tunes fraud detection at runtime

The Admin reads and replaces the Rule Configuration on the Fraud Worker at runtime (each update appends a new version), and the Atypical Time rule joins the scoring. Covers FR17, FR12. Gate: RC-01, RC-03, RU-04, AUTH-08, AUTH-09. Target 2026-12-15. Story 6.2 is the only cuttable story (PRD cut-order item 2).

### Story 6.1: Admin views and updates the Rule Configuration

As the bank owner,
I want to read and replace the fraud rule configuration at runtime,
So that I can tune detection without redeploying.

**Acceptance Criteria:**

**Given** `fraud-worker` security
**When** a request reaches `/admin/**`
**Then** the JWT is validated statelessly with `NimbusJwtDecoder` over the same `JWT_SECRET` (`role` → `ROLE_<role>`), `ADMIN` is required, and errors render through the worker's single `@RestControllerAdvice` as ProblemDetail (AD-11, ERR-01 worker part)

**Given** I am the Admin
**When** I `GET /admin/rule-configuration`
**Then** I see the current version and its values

**Given** valid new values
**When** I `PUT /admin/rule-configuration`
**Then** a new version n+1 is appended in MongoDB and Redis `rules:current` is deleted (RC-01)

**Given** a negative weight, threshold ≤ 0, or N < 1
**When** I PUT
**Then** I get `400` with `errors[]` (RC-02)

**Given** a PUT just happened
**When** the next analysis runs
**Then** it uses the new values and the dossier records the new `ruleConfigVersion`, with no restart (RC-03)

**Given** a missing, malformed, expired or wrongly signed token
**When** I call `/admin/rule-configuration`
**Then** I get a `401` ProblemDetail (AUTH-08)

**Given** an Admin calling `POST /transactions` or `POST /accounts/me/deposits`, or an Account Holder calling `GET` / `PUT /admin/rule-configuration`
**When** the request is processed
**Then** the response is `403` (AUTH-09)

**And** the endpoint is documented in the worker's OpenAPI

### Story 6.2: Atypical Time rule (cuttable — PRD cut-order item 2)

As the bank owner,
I want payments at hours unusual for the Payer to add risk,
So that a stolen session used at 3 a.m. is more likely to be caught.

**Acceptance Criteria:**

**Given** a Payer History with fewer than N entries
**When** Atypical Time evaluates
**Then** it returns `SKIPPED`

**Given** a Payer History
**When** the payment's hour-of-day bucket holds < 5% of the history (configurable)
**Then** the rule fires with weight 30

**Given** zone `America/Sao_Paulo` (a configuration parameter)
**When** the payment happens around midnight UTC
**Then** the bucket is computed in local time (RU-04)

**And** the rule joins the scoring without changing the Epic 4 rules; Unusual Amount + Atypical Time = 70 gives `FRAUD_ALERT`
**And** no other story depends on this one

## Epic 7: An interviewer can verify the whole system in minutes

The full Smoke Test passes on a fresh clone, the Fast Path p95 is measured and published, both images are on GHCR, the README is honest and complete, and the MVP is tagged `v1.0.0`. Covers NFR1, NFR5 (full), NFR7 (GHCR), NFR9, NFR11. Gate: E2E-02..E2E-05, PERF-01. Target 2026-12-16.

### Story 7.1: Full Smoke Test on a fresh clone

As an interviewer,
I want one script to prove every key journey on a freshly cloned stack,
So that I can verify the system in minutes without reading code.

**Acceptance Criteria:**

**Given** the Smoke Test from Story 4.5
**When** it is extended
**Then** it first sets a known Rule Configuration through the Admin endpoint, so the result does not depend on defaults or on the time of day (SM-1)

**Given** a payment from São Paulo followed minutes later by one from Berlin
**When** the analysis finishes
**Then** Berlin becomes `FRAUD_ALERT`, the Payer is refunded, the Payee is not credited, and the dossier exists (E2E-02)

**Given** a payment repeated with the same `Idempotency-Key`
**When** the script retries
**Then** it gets the same response and there is a single debit (E2E-03)

**Given** Berlin is already settled as `FRAUD_ALERT`
**When** the next São Paulo payment is made
**Then** it becomes `COMPLETED` (E2E-04)

**Given** a fresh clone
**When** `docker compose up` brings every container to healthy and the script runs
**Then** it exits 0 in under 10 minutes (E2E-05)

**And** `APP_SEED_ENABLED` (default `false`), when `true`, creates 2 Account Holders with balance and no dossiers, documented in the README (NFR5)

### Story 7.2: Measured Fast Path latency

As an interviewer,
I want the README to show the measured p95 of the Fast Path,
So that the performance claim is backed by evidence, not a target.

**Acceptance Criteria:**

**Given** a k6 script pinned in `load-test/`
**When** it runs `POST /transactions` at 50 req/s for 60 s against the compose stack with spread payers
**Then** p95 < 100 ms and error rate < 1%; the result summary is committed and the README states the measured number (PERF-01)

**And** (cuttable — PRD cut-order item 3) one optimization is documented with before/after numbers from the same script (PERF-02)

### Story 7.3: Release v1.0.0 with an honest README

As an interviewer,
I want published images, an honest README and a tagged release,
So that I can trust every claim the repository makes.

**Acceptance Criteria:**

**Given** a version tag `v*`
**When** CI runs
**Then** it publishes both service images to GHCR (NFR7)

**Given** the final README
**When** it is reviewed claim by claim
**Then** every claim maps to an FR, NFR or "Next steps" item (SM-5)
**And** it has "Next steps" mirroring PRD §7.2, the corrections from PRD addendum §B (Java 21, JWT without OAuth2, one locking strategy, measured latency, DLQ as a parking lot, etc.), and the official BMad name and workflow in both README and `CLAUDE.md` (NFR9)
**And** "How AI was used" maps BMad steps to the `_bmad-output/` artifacts, points to `CLAUDE.md`, and describes at least 3 cases where AI output was corrected or rejected (NFR11)

**Given** both services
**When** `/v3/api-docs` is read
**Then** every endpoint is listed (ERR-02)

**And** the manual QA checklist (consequences of every FR) is executed and its result recorded (SM-2)
**And** `main` is tagged `v1.0.0` with CI green (NFR10)
