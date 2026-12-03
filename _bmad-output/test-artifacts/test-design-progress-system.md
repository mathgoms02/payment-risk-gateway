---
runScope: 'system-level'
runKey: 'system'
workflowStatus: 'completed'
totalSteps: 5
stepsCompleted: ['step-01-detect-mode', 'step-02-load-context', 'step-03-risk-and-testability', 'step-04-coverage-plan', 'step-05-generate-output']
lastStep: 'step-05-generate-output'
nextStep: ''
lastSaved: '2026-12-03'
inputDocuments:
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/addendum.md
  - _bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md
  - _bmad/tea/config.yaml
  - knowledge/adr-quality-readiness-checklist.md
  - knowledge/nfr-criteria.md
  - knowledge/test-levels-framework.md
  - knowledge/risk-governance.md
  - knowledge/test-quality.md
  - knowledge/playwright-cli.md
---

# Test Design Progress — System Level

## Step 1 — Mode Detection

- Mode: **System-Level** (user intent: "based on the PRD and the architecture"; no epics/stories; no sprint-status.yaml).
- Prerequisites found:
  - PRD: `_bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md` (+ addendum.md)
  - Architecture / ADRs (AD-x): `_bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md`

## Step 2 — Context Loaded

- Config: tea_use_playwright_utils=true, tea_use_pactjs_utils=true, tea_pact_mcp=mcp, tea_browser_automation=auto, test_stack_type=auto.
- Detected stack: **backend** (Java 21 / Spring Boot 4.1.3 / Maven multi-module planned; no source code yet, greenfield). No UI, no package.json → Playwright/Pact.js utils not applicable; contract testing not opened by repo facts (shared Java `event-contracts` module instead).
- Epics: none yet (Epics & Stories is the next BMad step).
- Tech stack: PostgreSQL 18, Redis 7.4, MongoDB 8.0, RabbitMQ 4.4, Testcontainers 2.0.5, k6.
- Integration points: REST (payment-api :8080, fraud-worker :8081), Redis idem:* / rules:*, PostgreSQL + outbox relay, RabbitMQ (payments.events, risk.events, dlx, 2 DLQs), MongoDB risk_dossiers / rule_configurations.
- NFR thresholds: NFR-1 p95 < 100 ms @ 50 req/s × 60 s (ASSUMPTION load); 24h idem TTL; 30s in-flight TTL; lock timeout 2000 ms; retry 5 attempts 1s→30s; relay 500 ms; rules cache TTL 60 s.
- Missing thresholds: no availability SLA, no RTO/RPO (local-only MVP — accepted N/A), no error-rate threshold for the load test, no max end-to-end settlement latency for Smoke Test polling.

## Step 3 — Testability & Risk Assessment

### 🚨 Testability Concerns (actionable)

| ID | Dimension | Concern | Evidence | Ask |
|---|---|---|---|---|
| TC-1 | Controllability | Time is not injectable. `createdAt` is assigned server-side after the lock (AD-6/AD-7); Atypical Time (FR-12, zone `America/Sao_Paulo`, AD-10) and Impossible Travel (FR-13) depend on it; idem TTLs are 24h/30s (FR-8/AD-8). | AD-6, AD-7, AD-10, FR-12, FR-13 | Inject a `java.time.Clock` bean in both services; never call `Instant.now()` directly. Rule tests use fixed clocks. |
| TC-2 | Controllability | Payer History (N COMPLETED dossiers, AD-13) must exist before Unusual Amount / Atypical Time can fire. Building it through the full flow costs N round-trips per test. `APP_SEED_ENABLED` content is undefined. | AD-13, FR-11, FR-12, NFR-5 | Worker tests seed `risk_dossiers` directly (test owns Mongo). Define what the opt-in seed creates. Provide test data builders for dossiers, events, accounts. |
| TC-3 | Observability | Settlement is async; the only external signal is polling `GET /transactions/{id}` (FR-10). Negative assertions ("settled once", "no event for a rollback") need a quiescence signal. No max settle time is defined. | FR-9, FR-10, FR-15, AD-2 | Assert on durable state: `outbox_event.published_at`, dossier by `_id`, queue/DLQ depth via RabbitMQ management API. Use Awaitility with bounded timeouts, never sleeps. Define a settle-time budget for tests (UNKNOWN). |
| TC-4 | Controllability | Several timings are long for tests: relay 500 ms, retry 1s→30s × 5 attempts, rules cache 60 s, in-flight TTL 30 s, lock timeout 2 s. Publisher confirm timeout is not stated as configurable. | AD-2, AD-7, AD-8, AD-9, AD-10 | Every timing is a property; the `test` profile shrinks them (relay 50 ms, retry 50 ms ×2, etc.). Add an explicit, configurable confirm timeout (AD-4/AD-9 say "timeout throws" but give no value). |
| TC-5 | Controllability | Fault injection paths need seams: Redis down → 503 (FR-8), broker down (FR-9), worker stopped (FR-9), lock timeout (AD-7), `5xx` after commit is stored vs. `5xx` before commit releases (AD-8), publisher nack/return (AD-4, AD-9), poison message (FR-18). The AD-8 "5xx after commit" case has no natural trigger. | FR-8, FR-9, FR-18, AD-4, AD-7, AD-8, AD-9 | Use Testcontainers stop/pause for infra faults; hold a `SELECT … FOR UPDATE` on another connection for lock timeout and for "in-flight → 409"; add a test-only failure hook (e.g. a `@TestConfiguration` bean that throws after commit) for AD-8. Define a deterministic poison-message recipe per queue (unknown `transactionId` on `payments.risk-assessed` per AD-5; a forced analysis failure on `fraud.transaction-created`). |
| TC-6 | Reliability | Rule Configuration is global mutable state in the worker (AD-10). Tests that `PUT` it cannot run in parallel with rule tests that read it. | AD-10, FR-17 | Isolate rule-config-mutating tests (dedicated class / fresh container or serial execution); all other tests use unique users/accounts/keys (UUIDs). |
| TC-7 | Reliability | FR-7 expects the losers of a race to get `422`, but AD-7 maps a lock wait > 2 s to `503 LOCK_TIMEOUT`. A large K or a small pool turns `422` into `503` and the test flakes. | FR-7, AD-7 | Pick K and Hikari pool size so cumulative lock hold < 2 s; assert `successes == ⌊B/A⌋` and final balance strictly, and treat the rest as `422` only when no timeout occurs (document K). |
| TC-8 | Reliability | The UJ-2 follow-up in FR-13 ("next legitimate São Paulo payment does not fire") holds only after the Berlin Transaction is *settled* as `FRAUD_ALERT`; Architecture lists the pending case as a known limitation. A Smoke Test that does not wait will flake. | FR-13, Architecture "Deferred / Known limitations" | Smoke Test and E2E tests wait for `FRAUD_ALERT` before the next request. |
| TC-9 | Controllability | Contract drift between services is caught only at runtime unless the JSON shape is pinned (amount as 2-decimal string, UTC Instant, `schemaVersion`, unknown fields ignored). | AD-6 | Golden-JSON serialization tests in `event-contracts` (both directions), including an unknown-field tolerance test. |
| TC-10 | Controllability | FR-8 "same key, different payload → 422" is implemented as SHA-256 of the raw body (AD-8). Byte-different but semantically equal JSON (whitespace, key order) will be "different". | FR-8, AD-8 | Clarify: accept raw-body semantics (document it) or canonicalize. Tests must pin the chosen behavior. |

### ✅ Testability Assessment Summary (strengths)

- **Headless by design:** API-only product (§2), every capability reachable over REST or AMQP → no UI automation needed.
- **Real dependencies are containerizable:** Testcontainers 2.0.5 for PostgreSQL, Redis, MongoDB, RabbitMQ (NFR-6, Stack).
- **Deterministic idempotency keys:** consumers idempotent by `transactionId` (AD-3), dossier `_id = transactionId` (AD-4) → redelivery tests have a precise oracle (count = 1).
- **Strong DB oracles:** `CHECK (balance >= 0)` (AD-7), conditional status update (AD-5), unique `version` index (AD-10), `ddl-auto=validate` + Flyway.
- **Stateless auth without DB lookup (AD-11):** tokens can be minted in tests from `JWT_SECRET`, no login round-trip needed for most tests.
- **Uniform error shape (ProblemDetail + `code`):** assertions can key on `code` (e.g. `INSUFFICIENT_BALANCE`, `LOCK_TIMEOUT`), not message text.
- **Thin adapters / transactions only in services (AD-12):** domain + rules unit-testable without Spring; ArchUnit can enforce the rule.
- **Structured architecture constraints are checkable:** dependency rules (worker never touches PostgreSQL, AD-1) can be enforced by ArchUnit / Maven dependency checks.

### ASRs (Architecturally Significant Requirements)

| ASR | Requirement | Source | Status |
|---|---|---|---|
| ASR-1 | Idempotency check in Redis before any PostgreSQL access, single filter for both critical writes, Redis down → 503 | FR-8, AD-8, AD-11, CLAUDE.md rule 3 | ACTIONABLE |
| ASR-2 | Pessimistic lock, one account per DB transaction, balance never negative, lock timeout → 503 `LOCK_TIMEOUT` | FR-7, AD-7 | ACTIONABLE |
| ASR-3 | Transactional outbox; relay is the only publisher; `published_at` only after positive confirm | FR-9, AD-2, AD-9 | ACTIONABLE |
| ASR-4 | Exactly-once settlement via conditional `UPDATE … WHERE status='PRELIMINARY_APPROVED'` | FR-14, FR-15, AD-5 | ACTIONABLE |
| ASR-5 | Dossier is insert-only source of truth; republish stored `resultEvent` on duplicate | FR-15, FR-16, AD-4 | ACTIONABLE |
| ASR-6 | Publisher confirms + returns + `mandatory`; ack only after positive confirm | AD-4, AD-9 | ACTIONABLE |
| ASR-7 | Stateless retry (5 attempts, exp. backoff) then DLQ; poison never blocks other events | FR-18, AD-9 | ACTIONABLE |
| ASR-8 | Fast Path p95 < 100 ms at 50 req/s × 60 s, measured by committed k6 script | NFR-1 | ACTIONABLE |
| ASR-9 | JWT HS256 issued by payment-api, validated by both; RBAC 401/403 as ProblemDetail | FR-2, FR-3, AD-11 | ACTIONABLE |
| ASR-10 | Rule Configuration versioned, effective without restart, cache invalidated on PUT | FR-17, AD-10 | ACTIONABLE |
| ASR-11 | Each service owns its data; worker never connects to PostgreSQL | AD-1 | FYI (enforce with ArchUnit / dependency check) |
| ASR-12 | ProblemDetail error body, no stack traces | NFR-3 | FYI |
| ASR-13 | `transactionId` in MDC across both services via AMQP `correlation-id` | NFR-8, AD-6 | FYI |

### Risk Register

Scoring: Probability (1 unlikely · 2 possible · 3 likely) × Impact (1 minor · 2 degraded · 3 critical: money/data/primary success metric). ≥ 6 = high (mitigation required); 9 = gate blocker until mitigated.

| ID | Cat | Risk (grounding) | P | I | Score | Mitigation | Owner | Timeline |
|---|---|---|---|---|---|---|---|---|
| R-001 | DATA | Idempotency filter (hand-rolled: `SET NX` + owner token, 30 s claim, Lua CAS, response capture after error advice, `5xx` release only if not committed) lets a retried write run twice or replays a wrong response → double debit/deposit. (FR-8, AD-8) | 3 | 3 | **9** | P0 integration suite covering every FR-8 bullet + AD-8 edge cases (owner check, post-commit 5xx stored, pre-commit 5xx released, replay byte-equality incl. `Location`), against real Redis + PostgreSQL. Gate FAIL until green. | Dev (builder) | Idempotency story, before Transaction story merges |
| R-002 | DATA | Concurrent balance changes drive balance negative or lose an update (FR-7, AD-7) | 2 | 3 | **6** | P0 concurrency integration tests (latch-started threads, real PostgreSQL), DB `CHECK` constraint, lock-timeout test (AD-7 mandates it). | Dev | Transaction + Deposit stories |
| R-003 | DATA | Outbox emits no event for a committed Transaction, or an event for a rolled-back one (`REQUIRES_NEW`, `afterCommit` publish, `published_at` set before confirm) (FR-9, AD-2) | 2 | 3 | **6** | P0 tests: rollback → no outbox row; broker stopped → `201` then delivered after restart; relay marks only confirmed; `SKIP LOCKED` with 2 relays never double-sends a row. | Dev | Outbox story |
| R-004 | DATA | Redelivery or concurrent worker consumers settle twice or write two dossiers (listener concurrency 2–4; `DuplicateKeyException` race) (FR-15, AD-4, AD-5) | 2 | 3 | **6** | P0 tests: same event delivered twice/concurrently → 1 transition, 1 credit/Reversal, 1 dossier, identical republished `resultEvent`; `RiskAssessedEvent` redelivered → no-op ack. | Dev | Risk Analysis + Settlement stories |
| R-005 | TECH | Publisher confirm/return handling wrong → messages silently dropped, or acked before confirm (AD-4, AD-9 "events silently dropped") | 2 | 3 | **6** | P1 integration tests: unroutable message (missing binding) → publish fails → outbox not marked / worker message not acked → retry; topology declared by both services idempotently (no arg clash). | Dev | Outbox + Analysis stories |
| R-006 | SEC | Broken access control: reading another holder's balance/transaction, Admin creating payments, holder changing rules, forged/expired JWT accepted by either service (FR-2, FR-3, FR-4, FR-10, FR-17, AD-11) | 2 | 3 | **6** | P0 API security matrix per endpoint (no token / malformed / expired / wrong signature / wrong role / other owner → 401/403/404 as specified) on **both** services. | Dev | Identity story + each endpoint story |
| R-007 | OPS | Smoke Test on a fresh clone fails (health-check ordering, async timing, time-of-day dependence, rerun collisions) — SM-1 is the primary success metric (SM-1, NFR-5, UJ-3) | 2 | 3 | **6** | Smoke script sets Rule Configuration first (SM-1), uses unique usernames, polls with bounded timeout, waits for settlement before dependent steps (TC-8); run it in CI against `docker compose` on every PR to main. | Dev | Smoke-test story; CI story |
| R-008 | BUS | Risk Rules / scoring miscompute (haversine distance & km/h, Cold Start N boundary, Payer History excludes current/FRAUD_ALERT/pending, time-zone bucketing, `≥` threshold boundary) → false FRAUD_ALERT reverses a legit payment or fraud passes (FR-11..FR-14, AD-13) | 2 | 2 | 4 | P0/P1 unit tests per rule with boundary tables; P1 integration test for the AD-13 history query on real MongoDB (Decimal128, index). | Dev | Risk Rules stories |
| R-009 | OPS | Retry/DLQ misbehaves: poison blocks other events (backoff holds a listener thread — Architecture Deferred), conversion errors skip retry, DLQ never receives the message (FR-18, AD-9) | 2 | 2 | 4 | P1 integration: poison on each queue reaches its DLQ after configured attempts while a healthy event is processed in parallel; replay from DLQ settles once (FR-15). | Dev | Resilience story |
| R-010 | PERF | Fast Path p95 ≥ 100 ms (Redis + locked PG tx + outbox insert per request; lock contention if load test uses one payer) (NFR-1) | 2 | 2 | 4 | k6 script with spread payers, thresholds `p(95)<100`, result committed; before/after optimization (NFR-1, cut-order item 3). | Dev | Load-test story |
| R-011 | TECH | Lock timeout path mis-mapped or never fires; interacts with FR-7 expectations (AD-7) | 2 | 2 | 4 | P1 test: hold row lock on second connection > 2 s → `503 LOCK_TIMEOUT`, no debit, idem key released (pre-commit 5xx). | Dev | Transaction story |
| R-012 | TECH | New-generation stack (Boot 4.1, Spring Security 7, Jackson 3 `tools.jackson`, Testcontainers 2) — Boot 3 examples break; serializer config differs (Stack note) | 2 | 2 | 4 | Walking-skeleton story first with one Testcontainers test per dependency + event JSON golden test; pin versions via Boot BOM. | Dev | First story |
| R-013 | OPS | CI slow/flaky: 4 containers per module, real backoff timings, async waits (NFR-7, NFR-10 "merged only with CI green") | 2 | 2 | 4 | Singleton containers per module, `test` profile with short timings, Awaitility only, no sleeps; split unit vs integration jobs. | Dev | CI story |
| R-014 | DATA | Stale Rule Configuration used after an update, or dossier records the wrong `ruleConfigVersion` (AD-10, FR-17) | 1 | 2 | 2 | P1 test: PUT then analyze → dossier carries new version; Redis down → falls back to MongoDB. | Dev | Rule Config story |
| R-015 | DATA | Event contract drift (amount scale, Instant, unknown fields) between services (AD-6) | 1 | 2 | 2 | Golden JSON tests in `event-contracts` (TC-9). | Dev | Contracts story |
| R-016 | SEC | Secrets/passwords leaked: plaintext password stored/logged, stack traces in errors, non-dev secrets committed (FR-1, NFR-3, NFR-4) | 1 | 3 | 3 | P1 tests: password hash stored (adaptive), error bodies contain no stack trace; CI secret scan of repo; `.env` git-ignored. | Dev | Identity story; CI story |
| R-017 | OPS | Cross-service trace broken: `transactionId` missing from MDC on Slow Path (NFR-8) | 1 | 1 | 1 | P2 log-capture test on listener + relay. | Dev | Observability story |

### NFR Planning Assessment

| Category | In scope | Threshold (source) | Status | Planned evidence |
|---|---|---|---|---|
| Security | AuthN/AuthZ, secrets, password hashing, error leakage, input validation | 401/403/404 rules (FR-2, FR-3, FR-4, FR-10, FR-17); adaptive hash (NFR-4); no stack traces (NFR-3) | Defined | API security matrix tests; CI secret scan; dependency vulnerability scan (UNKNOWN: tool not chosen) |
| Performance | Fast Path latency | p95 < 100 ms @ 50 req/s × 60 s (NFR-1, load is `[ASSUMPTION]`) | Partially defined — **error-rate threshold UNKNOWN**, payer distribution UNKNOWN | Committed k6 script + summary in `load-test/`; README number |
| Reliability | Outbox, retry/DLQ, idempotent consumers, broker/worker/Redis outages, health checks | 5 attempts, 1s→30s (AD-9); relay 500 ms (AD-2); Redis down → 503 (FR-8); lock 2 s (AD-7) | Defined — **max settle time (create → COMPLETED) UNKNOWN** | Testcontainers fault-injection tests; Smoke Test; Actuator health |
| Maintainability | Unit + integration tests, CI, docs integrity | Tests per NFR-6; CI per NFR-7; coverage % explicitly *not* a target (SM-C1) | Defined | CI reports; ArchUnit rules for AD-1/AD-12; README ⊆ code review (SM-5) |
| Observability | Health, correlated logs | Actuator health; MDC `transactionId` (NFR-8, AD-6) | Defined (metrics/tracing deferred) | Log-capture tests; health endpoint tests |
| Scalability / DR / Availability | — | No SLA, RTO/RPO; local single-node only (§6, Architecture Deployment) | N/A for MVP (explicit non-goal) | None |

**Clarification items (not risks):** Q-TD1 load-test error-rate threshold; Q-TD2 settle-time budget for Smoke/E2E polling; Q-TD3 raw-body vs canonical hash for FR-8 (TC-10); Q-TD4 publisher confirm timeout value (TC-4); Q-TD5 content of `APP_SEED_ENABLED` seed (TC-2); Q-TD6 FR-7 test K vs lock timeout (TC-7).

### Risk Summary

- **1 gate blocker (score 9):** R-001 idempotency filter — the most intricate hand-written component and the one CLAUDE.md rule 3 singles out.
- **6 high risks (score 6):** R-002 concurrency, R-003 outbox, R-004 exactly-once settlement, R-005 publisher confirms, R-006 access control, R-007 Smoke Test on fresh clone.
- Money-safety risks (R-001..R-005) all need **real-dependency integration tests**; mocks cannot prove them.
- 7 medium (scores 3–4: R-008..R-013, R-016), 3 low (≤ 2: R-014, R-015, R-017).

## Step 4 — Coverage Plan & Execution Strategy

### Test levels used

| Level | Meaning in this project | Tooling |
|---|---|---|
| UNIT | Pure domain/rule logic, DTO validation, JSON contracts. No Spring context, no containers. | JUnit 5, AssertJ, Mockito (only at true seams) |
| INT | One service's component(s) against **real** dependencies (repository, listener, relay, filter). | `@SpringBootTest`/slices + Testcontainers (PostgreSQL, Redis, MongoDB, RabbitMQ), Awaitility |
| API | One service over HTTP (full filter chain + security + advice) with real dependencies. | `@SpringBootTest(webEnvironment=RANDOM_PORT)` + RestTestClient/MockMvc + Testcontainers |
| E2E | Both services + infra via `docker compose`, black-box over HTTP (+ Mongo/RabbitMQ mgmt reads). | `scripts/smoke-test.sh` (SM-1) |
| PERF | Load on the Fast Path. | k6 (`load-test/`) |
| CI | Static/pipeline checks. | GitHub Actions, ArchUnit, secret scan |

Duplicate-coverage guard: validation bounds live in UNIT; API tests carry one representative invalid case per endpoint (to prove 400 + ProblemDetail wiring). Money-safety behaviors are proven at INT/API with real deps; E2E only proves the journeys connect.

### Coverage Matrix

| ID | Scenario | Req | Level | Pri | Risk Link | Notes |
|---|---|---|---|---|---|---|
| AUTH-01 | Register → 201, User ACCOUNT_HOLDER + Account balance 0 | FR-1 | API | P1 | R-006 | |
| AUTH-02 | Duplicate username → 409 ProblemDetail | FR-1 | API | P1 | — | |
| AUTH-03 | Blank fields / weak password → 400 with `errors[]` | FR-1, NFR-2 | API | P2 | — | Bounds of password rule in UNIT |
| AUTH-04 | Password persisted only as adaptive hash; never in logs | FR-1, NFR-4 | INT | P0 | R-016 | Log capture + DB read |
| AUTH-05 | Login valid → 200 token + expiry; claims `sub=userId`, `role` | FR-2, AD-11 | API | P0 | R-006 | |
| AUTH-06 | Wrong password vs unknown user → identical 401 body | FR-2 | API | P0 | R-006 | No username enumeration |
| AUTH-07 | Missing / malformed / expired / wrong-signature token → 401 ProblemDetail on every protected endpoint of **payment-api** | FR-2, AD-11 | API | P0 | R-006 | Parametrized over endpoint list |
| AUTH-08 | Same 401 matrix on **fraud-worker** `/admin/rule-configuration` | FR-2, AD-11 | API | P0 | R-006 | Tokens minted from `JWT_SECRET` |
| AUTH-09 | Admin → `POST /transactions`, `POST /accounts/me/deposits` = 403; Account Holder → `GET/PUT /admin/rule-configuration` = 403 | FR-3, FR-17 | API | P0 | R-006 | |
| AUTH-10 | Admin bootstrapped from `ADMIN_USERNAME/PASSWORD` env; can log in | FR-3, NFR-4 | INT | P1 | R-016 | |
| AUTH-11 | Unauthenticated request with `Idempotency-Key` never claims a Redis key (filter after security) | AD-8 | API | P1 | R-001 | |
| ACC-01 | `GET /accounts/me` returns own id + balance | FR-4 | API | P1 | — | |
| ACC-02 | No route exposes another holder's balance (only `/me`); ids from another user not accepted | FR-4 | API | P0 | R-006 | |
| ACC-03 | Deposit → 201, balance += exactly amount | FR-5 | API | P0 | R-002 | |
| ACC-04 | Money validation: ≤ 0, > 2 decimals, scale handling | FR-5, FR-6 | UNIT | P1 | — | Shared validator; 1 representative per endpoint at API |
| ACC-05 | Balance reflects deposit, debit, credit, Reversal | FR-4 | API | P1 | R-002 | Settlement driven by publishing `RiskAssessedEvent` in test |
| TX-01 | Create → 201 + `Location`, `PRELIMINARY_APPROVED`, payer debited, payee NOT credited, outbox row present | FR-6, AD-2 | API | P0 | R-003 | |
| TX-02 | Insufficient balance → 422 `INSUFFICIENT_BALANCE`; no debit, no transaction row, no outbox row | FR-6 | API | P0 | R-002, R-003 | |
| TX-03 | Payee unknown → 404; payee == payer → 422 | FR-6 | API | P1 | — | |
| TX-04 | Coordinates missing / lat ∉ [-90,90] / lon ∉ [-180,180] → 400 | FR-6 | UNIT | P1 | — | Boundary table; 1 API representative |
| TX-05 | `previousTransaction` = latest non-FRAUD_ALERT (pending counts), null when none; `createdAt` assigned after lock | AD-6, FR-13 | INT | P1 | R-008 | Fixed `Clock` |
| TX-06 | `Account.debit/credit` reject negative result; scale 2 | FR-7, AD-7 | UNIT | P1 | R-002 | |
| CC-01 | Balance B, K concurrent debits of A (K·A > B) → exactly ⌊B/A⌋ succeed, rest 422, final = B − ⌊B/A⌋·A | FR-7 | INT | P0 | R-002 | Latch start; K sized vs 2 s lock timeout (TC-7) |
| CC-02 | Deposits concurrent with debits → no lost update | FR-7 | INT | P0 | R-002 | |
| CC-03 | Payee credit and Reversal concurrent with debits on same account → no lost update | FR-7, AD-5 | INT | P0 | R-002, R-004 | |
| CC-04 | Row lock held > 2 s by another connection → 503 `LOCK_TIMEOUT`, nothing debited | AD-7 | INT | P1 | R-011 | AD-7 mandates this test |
| CC-05 | DB `CHECK (balance >= 0)` rejects a negative write | AD-7 | INT | P2 | R-002 | Defense in depth |
| IK-01 | Same key + same payload → original status, body, `Location`, `Content-Type`; nothing re-executed (balance, row counts) | FR-8, AD-8 | API | P0 | R-001 | Parametrized over both routes |
| IK-02 | Same key + different payload → 422 | FR-8 | API | P0 | R-001 | |
| IK-03 | Same key while first in flight → 409 | FR-8 | API | P0 | R-001 | Hold first request via account row lock |
| IK-04 | Missing `Idempotency-Key` → 400 (both routes) | FR-5, FR-8 | API | P0 | R-001 | |
| IK-05 | Redis unavailable → 503, zero PostgreSQL writes | FR-8 | API | P0 | R-001 | Stop/pause Redis container |
| IK-06 | Business 4xx (e.g. 422) stored and replayed identically even after state changes | FR-8 | API | P0 | R-001 | |
| IK-07 | 5xx **before** commit releases key → retry with same key executes once | FR-8, AD-8 | API | P0 | R-001 | Trigger via lock timeout (CC-04) |
| IK-08 | 5xx **after** commit is stored → retry replays, no second debit | AD-8 | API | P0 | R-001 | Needs test-only post-commit failure hook (TC-5) |
| IK-09 | Same key from two users → independent (per-user scope); same key on deposit vs transaction → independent | FR-8, AD-8 | API | P0 | R-001 | |
| IK-10 | Claim TTL 30 s, stored TTL 24 h (inspect Redis TTL, no waiting) | FR-8, AD-8 | INT | P1 | R-001 | |
| IK-11 | Stale owner cannot finalize/release a key re-claimed by another owner (Lua CAS) | AD-8 | INT | P1 | R-001 | |
| OB-01 | Commit writes exactly one outbox row in the same tx; payload = contract | FR-9, AD-2 | INT | P0 | R-003 | |
| OB-02 | Rollback after outbox insert → no row, no message | FR-9 | INT | P0 | R-003 | Force exception after insert |
| OB-03 | Broker stopped → 201; broker back → event delivered without manual action, `published_at` set | FR-9 | INT | P0 | R-003 | Stop/start RabbitMQ container |
| OB-04 | `published_at` set only after positive confirm; unroutable (returned) message stays unpublished and is retried | AD-2, AD-9 | INT | P0 | R-005 | Unbind queue in test |
| OB-05 | Two relays (`SKIP LOCKED`) → each row published once | AD-2 | INT | P1 | R-003 | |
| OB-06 | AMQP `message-id = eventId`, `correlation-id = transactionId`, persistent, payload verbatim | AD-6, AD-9 | INT | P1 | R-005, R-017 | |
| OB-07 | Worker absent → transactions stay `PRELIMINARY_APPROVED`, message waits in queue (depth ≥ 1) | FR-9 | INT | P1 | R-003 | Worker return covered by AN-01 + SM-2 manual QA |
| RU-01 | Impossible Travel: SP→Berlin minutes apart fires; same city doesn't; no previous → SKIPPED; speed == max boundary | FR-13 | UNIT | P0 | R-008 | Haversine reference values |
| RU-02 | Impossible Travel with Δt = 0 / negative Δt handled without exception | FR-13 | UNIT | P1 | R-008 | |
| RU-03 | Unusual Amount: history < N → SKIPPED; = N evaluates; factor boundary | FR-11 | UNIT | P1 | R-008 | |
| RU-04 | Atypical Time: Cold Start SKIPPED; low-frequency bucket fires; zone `America/Sao_Paulo` around midnight UTC | FR-12, AD-10 | UNIT | P1 | R-008 | Fixed `Clock`; cut-order item 2 |
| RU-05 | Score = sum of fired weights; score == threshold → FRAUD_ALERT; below → COMPLETED; SKIPPED = 0 | FR-14 | UNIT | P0 | R-008 | |
| RU-06 | Payer History query: same payer, `COMPLETED`, `createdAt < event.createdAt`, current excluded, Decimal128 | AD-13, FR-11 | INT | P1 | R-008 | Seed dossiers directly |
| AN-01 | Event → dossier with all FR-16 fields + `resultEvent`; `RiskAssessedEvent` published with confirm, then ack | FR-14, FR-16, AD-4 | INT | P0 | R-004, R-005 | |
| AN-02 | Same event twice → one dossier; stored `resultEvent` republished byte-equal | FR-15, AD-4 | INT | P0 | R-004 | |
| AN-03 | Concurrent duplicate deliveries → `DuplicateKeyException` path republishes stored event, one dossier | FR-15, AD-4 | INT | P0 | R-004 | |
| AN-04 | `RiskAssessedEvent` publish returned/nacked → message not acked → retries → DLQ; no second dossier | AD-4, AD-9 | INT | P1 | R-005, R-009 | |
| AN-05 | FRAUD_ALERT dossier alone names fired rules with points + reason; dossier never updated | FR-16 | UNIT | P1 | R-008 | |
| ST-01 | `COMPLETED` → status COMPLETED + payee credited exactly once, atomically | FR-14, AD-5 | INT | P0 | R-004 | |
| ST-02 | `FRAUD_ALERT` → Reversal to payer; payee never credited | FR-14, AD-5 | INT | P0 | R-004 | |
| ST-03 | Duplicate `RiskAssessedEvent` → 0 rows updated → ack, no balance change | FR-15, AD-5 | INT | P0 | R-004 | |
| ST-04 | Concurrent duplicate `RiskAssessedEvent`s → exactly one credit | FR-15, AD-5 | INT | P0 | R-004 | |
| ST-05 | Unknown `transactionId` → retry → `payments.risk-assessed.dlq` | AD-5, FR-18 | INT | P1 | R-009 | |
| ST-06 | Failure after status update, before credit → both rolled back | FR-14 | INT | P1 | R-004 | Test-only failure hook |
| RC-01 | Admin GET/PUT; PUT creates version n+1 | FR-17, AD-10 | API | P1 | R-014 | Isolated class (TC-6) |
| RC-02 | Invalid config (negative weight, threshold ≤ 0, N < 1) → 400 | FR-17 | API | P1 | — | |
| RC-03 | PUT then next analysis uses new values; dossier records new `ruleConfigVersion` (cache invalidated) | FR-17, AD-10 | INT | P1 | R-014 | |
| RC-04 | Redis unavailable → analysis falls back to MongoDB latest version | AD-10 | INT | P2 | R-014 | |
| RC-05 | Empty collection → defaults seeded as v1; unique `version` index | FR-17, AD-10 | INT | P2 | R-014 | |
| RS-01 | Poison on `fraud.transaction-created` → configured attempts with backoff → DLQ; healthy event processed meanwhile | FR-18, AD-9 | INT | P1 | R-009 | Short timings in `test` profile |
| RS-02 | DLQ replay (move back to main queue) settles once; replaying twice is safe | FR-18, FR-15 | INT | P1 | R-009, R-004 | |
| RS-03 | Both services declare identical topology in any start order (no `PRECONDITION_FAILED`) | AD-9 | INT | P2 | R-005 | |
| RS-04 | Malformed JSON message → reaches DLQ (document whether it is retried) | FR-18 | INT | P2 | R-009 | Spring AMQP treats conversion errors as fatal |
| CT-01 | Golden JSON for both events: amount `"80.00"`, UTC Instant, nullable `previousTransaction` | AD-6 | UNIT | P1 | R-015, R-012 | In `event-contracts` |
| CT-02 | Unknown fields ignored; `schemaVersion` present | AD-6 | UNIT | P2 | R-015 | |
| ERR-01 | All error statuses (400/401/403/404/409/422/503) render ProblemDetail with `code`; no stack trace | NFR-3 | API | P1 | R-016 | Assert across representative cases on both services |
| ERR-02 | OpenAPI `/v3/api-docs` lists every endpoint on both services | NFR-2 | API | P2 | — | |
| ARCH-01 | ArchUnit: `@Transactional` only on services; controllers/listeners never call repositories; fraud-worker has no JPA/PostgreSQL deps | AD-1, AD-12 | UNIT | P2 | R-012 | |
| OBS-01 | `transactionId` in MDC in relay, worker listener, settlement listener | NFR-8 | INT | P2 | R-017 | Log capture |
| E2E-01 | UJ-1: register, login, deposit 500, pay 80 → 201 → `COMPLETED`, payee +80 | UJ-1, SM-1 | E2E | P0 | R-007 | Smoke Test |
| E2E-02 | UJ-2: SP then Berlin → `FRAUD_ALERT`, payer refunded, payee not credited, dossier exists | UJ-2, SM-1 | E2E | P0 | R-007, R-008 | Smoke sets Rule Configuration first |
| E2E-03 | Idempotent retry returns same response, one debit | UJ-3, SM-1 | E2E | P0 | R-007, R-001 | |
| E2E-04 | After Berlin is settled `FRAUD_ALERT`, next SP payment → `COMPLETED` | FR-13 | E2E | P1 | R-007 | Wait for settlement first (TC-8) |
| E2E-05 | Fresh clone → `docker compose up` all healthy → smoke exits 0 in < 10 min | NFR-5, SM-1 | E2E | P1 | R-007 | CI job |
| PERF-01 | `POST /transactions` p95 < 100 ms @ 50 req/s × 60 s, spread payers; summary committed | NFR-1 | PERF | P1 | R-010 | |
| PERF-02 | Before/after numbers for one documented optimization | NFR-1 | PERF | P3 | R-010 | Cut-order item 3 |
| SEC-01 | CI secret scan; `.env` ignored; only marked dev defaults | NFR-4 | CI | P1 | R-016 | |

**Totals:** P0 = 38 · P1 = 36 · P2 = 10 · P3 = 1 → 85 scenarios (many are parametrized cases of one test class).

### NFR Coverage & Evidence Plan

| NFR category | Validation scenarios | Tool/level | Evidence for `nfr-assess` | Gaps |
|---|---|---|---|---|
| Security | AUTH-04..11, ACC-02, ERR-01, SEC-01 | API + INT tests, CI scan | Surefire/Failsafe reports; secret-scan job log | Dependency vuln scan tool UNKNOWN (assumption: GitHub Dependabot) |
| Performance | PERF-01, PERF-02 | k6 | `load-test/` summary JSON + README number | Error-rate threshold UNKNOWN (Q-TD1) → **blocker for PERF PASS** |
| Reliability | OB-03, OB-04, OB-07, IK-05, CC-04, RS-01..04, AN-04, ST-05 | INT with container faults | Failsafe reports; DLQ screenshots for README replay doc | Settle-time budget UNKNOWN (Q-TD2) |
| Data integrity | CC-*, IK-*, ST-*, AN-01..03, OB-01..02 | INT/API with real deps | Failsafe reports | — |
| Maintainability | ARCH-01, CT-*, CI pipeline | ArchUnit, GitHub Actions | CI run history (green on main), PR checks | Coverage % intentionally not gated (SM-C1) |
| Observability | OBS-01, E2E-05 health | INT log capture, compose health | Test report; compose logs | Metrics/tracing deferred (Architecture) |

### Execution Strategy

- **Every PR (target < 15 min):** UNIT + INT + API for all modules (Testcontainers, singleton containers per module, `test` profile with short timings) + ArchUnit + secret scan. P0/P1 functional suite runs here entirely.
- **Every PR to `main` / merge to `main`:** `docker compose up` + Smoke Test (E2E-01..05). If CI time exceeds budget, move to merge-to-main only.
- **On demand / before tag `v1.0.0`:** k6 PERF-01/02 on local compose (results committed), real-timing retry/DLQ run, SM-2 manual QA checklist.

### Resource Estimates (ranges)

- P0 (38): ~30–45 h — dominated by idempotency (IK), concurrency (CC), outbox/settlement fault tests
- P1 (36): ~20–30 h
- P2 (10): ~4–8 h
- P3 (1): ~1–3 h
- Test infrastructure (Testcontainers base classes, builders, `Clock`, failure hooks, smoke script, k6): ~8–14 h
- **Total: ~63–100 h**, written alongside each story (not a separate phase), i.e. roughly 40–50% of the 3-week build. If the timebox slips, drop P2/P3 first, consistent with PRD §7.3 cut order.

### Quality Gates

- P0 pass rate = **100%** (any P0 failure blocks merge).
- P1 pass rate ≥ **95%**, with every failure tracked as an issue before `v1.0.0`.
- R-001 (score 9) mitigated: IK-01..IK-11 green before the Transaction story merges.
- All score-6 risks (R-002..R-007) have their linked P0 scenarios green before `v1.0.0`.
- Line-coverage target **not gated** (justified by PRD SM-C1); instead **requirement coverage = 100%**: every FR acceptance bullet maps to ≥ 1 scenario above. JaCoCo reported for information.
- Smoke Test exits 0 on fresh clone (SM-1).
- NFR evidence identified for each in-scope category; final PASS/CONCERNS/FAIL deferred to `nfr-assess`.

## Step 5 — Outputs Generated

- Execution mode: sequential (both documents share one risk register; generated together for consistency).
- Outputs:
  - `_bmad-output/test-artifacts/test-design-architecture.md`
  - `_bmad-output/test-artifacts/test-design-qa.md`
  - `_bmad-output/test-artifacts/test-design/payment-risk-gateway-handoff.md`
- Validated against `checklist.md` (system-level two-document + handoff sections). Known deviations, justified: line-coverage target not gated (PRD SM-C1); architecture doc ~280 lines (above ~200 target) because it carries the 7 mitigation plans; no browser sessions were opened.
- Open items: B-1..B-4 blockers; Q-TD1 (load error-rate), Q-TD2 (settle-time budget), Q-TD4 (confirm timeout), Q-TD5 (seed content).
