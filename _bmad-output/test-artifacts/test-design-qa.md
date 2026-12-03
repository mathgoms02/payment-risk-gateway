---
workflowStatus: 'completed'
totalSteps: 5
stepsCompleted: ['step-01-detect-mode', 'step-02-load-context', 'step-03-risk-and-testability', 'step-04-coverage-plan', 'step-05-generate-output']
lastStep: 'step-05-generate-output'
nextStep: ''
lastSaved: '2026-12-03'
workflowType: 'testarch-test-design'
inputDocuments:
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/addendum.md
  - _bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md
  - _bmad-output/test-artifacts/test-design-architecture.md
---

# Test Design for QA: Payment & Fraud Risk Gateway

**Purpose:** Test execution recipe. Defines what to test, how to test it, and what testing needs from the rest of the build.

**Date:** 2026-12-03
**Author:** Matheusg (with BMad TEA)
**Status:** Draft
**Project:** payment-risk-gateway

**Related:** `test-design-architecture.md` (testability concerns, blockers B-1..B-4, risk mitigation plans).

---

## Executive Summary

**Scope:** All PRD FRs (FR-1..FR-18) and the testable NFRs (NFR-1..NFR-8) across `payment-api`, `fraud-worker`, `event-contracts`, the Smoke Test, and the load test. Test levels: UNIT (domain, rules, validation, contracts), INT (one service's component against real containers), API (one service over HTTP with full filter chain and real containers), E2E (both services via `docker compose`, Smoke Test), PERF (k6), CI (pipeline checks).

**Risk Summary:**

- Total Risks: 17 (7 high-priority score ≥ 6, 7 medium, 3 low)
- Critical Categories: **DATA** (R-001..R-004: idempotency, concurrency, outbox, exactly-once), then SEC (R-006) and OPS (R-007)

**Coverage Summary:**

- P0: ~38 (money safety, access control, Smoke journeys)
- P1: ~36 (core behavior, resilience, rules, contracts)
- P2: ~10 (defense in depth, docs, architecture rules, observability)
- P3: ~1 (performance optimization evidence)
- **Total:** ~85 scenarios by level: INT 36 · API 29 · UNIT 12 · E2E 5 · PERF 2 · CI 1 (~1.5–2.5 weeks of focused effort)

---

## Not in Scope

| Item | Reasoning | Mitigation |
| --- | --- | --- |
| **UI / browser tests** | No UI in v1 (PRD §2.2, §6) | — |
| **Webhooks, Transaction listing, Risk Dossier query API** | Deferred (PRD §7.2) | Dossiers inspected in MongoDB by E2E-02 |
| **DLQ replay tooling** | Deferred (PRD §7.2); replay is manual via console | RS-02 proves replay semantics; README procedure checked in SM-2 manual QA |
| **Horizontal scaling, HA, DR, RTO/RPO** | Single local node is a non-goal (PRD §6, Architecture Deferred) | `SKIP LOCKED` exercised with 2 relays (OB-05) |
| **Optimistic locking / lock benchmark** | Not used (AD-7) | — |
| **Consumer-driven contract testing (Pact)** | Both services compile against the shared `event-contracts` module (AD-6) | Golden JSON tests CT-01/CT-02 |
| **Metrics/tracing beyond health + correlated logs** | Deferred (Architecture) | OBS-01 log-capture test |
| **Line-coverage target** | Counter-metric SM-C1 | Requirement coverage tracked instead |

---

## Dependencies & Test Blockers

### Backend/Architecture Dependencies (Pre-Implementation)

**Source:** Architecture doc "Quick Guide".

1. ✅ **B-1 Injectable `Clock`** (decided) — Dev — walking skeleton
   - Needed by RU-01..RU-04, TX-05, IK-10 to fix time.
   - Without it, Atypical Time results depend on the hour the test runs.
2. ✅ **B-2 All timings as properties + confirm timeout (default 5 s)** (decided) — Dev — walking skeleton
   - `test` profile: confirm timeout 1 s, relay 50 ms, retry `initial-interval` 50 ms × 2 attempts, rules cache TTL 1 s, lock timeout kept at 2 s.
   - Without it, RS-* and OB-* tests take tens of seconds each.
3. ✅ **B-3 Test-only failure hooks** (decided) — Dev — Idempotency + Settlement stories
   - Needed by IK-08 (5xx after commit) and ST-06 (failure between status update and credit).
4. ✅ **B-4 FR-8 payload equality = raw-body SHA-256** (decided) — Builder
   - IK-02 pins it: same JSON with different whitespace or key order under the same key → `422`.

### Test Infrastructure Setup (Pre-Implementation)

1. **Test data builders** — Dev
   - `UserFixtures` (register + mint JWT from `JWT_SECRET`), `AccountFixtures` (deposit via service), `EventBuilders` (`TransactionCreatedEvent`, `RiskAssessedEvent`), `DossierBuilder` (seed Payer History directly in MongoDB).
   - Unique data per test: random UUID usernames, accounts, `Idempotency-Key`s → parallel-safe without cleanup; containers are disposable.
2. **Test environments** — Dev
   - Local: `mvn verify` starts singleton Testcontainers per module (PostgreSQL 18, Redis 7.4, MongoDB 8.0, RabbitMQ 4.4-management) via `@ServiceConnection`.
   - CI: GitHub Actions `ubuntu-latest` (Docker available); same `mvn verify`; a second job runs `docker compose up --wait` + `scripts/smoke-test.sh`.
   - Staging: none (local-only MVP).

**Example builder + test pattern:**

```java
@Tag("P0") @Tag("integration")
class TransactionIdempotencyIT extends PaymentApiIntegrationTest {

  @Test
  void replays_original_response_without_debiting_twice() {
    var payer = users.holderWithBalance("500.00");
    var payee = users.holder();
    var key = UUID.randomUUID().toString();
    var body = requests.transaction(payee.accountId(), "80.00", SAO_PAULO);

    var first = api.postTransaction(payer.token(), key, body);
    var replay = api.postTransaction(payer.token(), key, body);

    assertThat(replay.status()).isEqualTo(first.status()).isEqualTo(201);
    assertThat(replay.body()).isEqualTo(first.body());
    assertThat(replay.header("Location")).isEqualTo(first.header("Location"));
    assertThat(accounts.balanceOf(payer)).isEqualByComparingTo("420.00");
    assertThat(transactions.countByPayer(payer)).isEqualTo(1);
  }
}
```

---

## Risk Assessment

**Note:** Full details and mitigation plans in the Architecture doc.

### High-Priority Risks (Score ≥6)

| Risk ID | Category | Description | Score | QA Test Coverage |
| --- | --- | --- | --- | --- |
| **R-001** | DATA | Idempotency filter double-executes / mis-replays | **9** | IK-01..IK-11, AUTH-11, E2E-03 |
| **R-002** | DATA | Balance negative / lost update under concurrency | **6** | CC-01..CC-03, CC-05, TX-02, TX-06, ACC-03, ACC-05 |
| **R-003** | DATA | Outbox loses or invents events | **6** | OB-01..OB-03, OB-05, OB-07, TX-01, TX-02 |
| **R-004** | DATA | Double settlement / duplicate dossier | **6** | AN-01..AN-03, ST-01..ST-04, ST-06, CC-03, RS-02 |
| **R-005** | TECH | Confirm/return handling drops messages | **6** | OB-04, OB-06, AN-01, AN-04, RS-03 |
| **R-006** | SEC | Broken access control on either service | **6** | AUTH-01, AUTH-05..AUTH-09, ACC-02 |
| **R-007** | OPS | Smoke Test fails on fresh clone | **6** | E2E-01..E2E-05 |

### Medium/Low-Priority Risks

| Risk ID | Category | Description | Score | QA Test Coverage |
| --- | --- | --- | --- | --- |
| R-008 | BUS | Rule/scoring miscomputation | 4 | RU-01..RU-06, TX-05, AN-05, E2E-02 |
| R-009 | OPS | Retry/DLQ misbehavior | 4 | RS-01, RS-02, RS-04, AN-04, ST-05 |
| R-010 | PERF | Fast Path p95 ≥ 100 ms | 4 | PERF-01, PERF-02 |
| R-011 | TECH | Lock timeout path | 4 | CC-04 |
| R-012 | TECH | New-generation stack pitfalls | 4 | CT-01, ARCH-01 (+ walking skeleton) |
| R-013 | OPS | Slow/flaky CI | 4 | Execution strategy (no dedicated scenario) |
| R-016 | SEC | Password/secret/stack-trace leakage | 3 | AUTH-04, AUTH-10, ERR-01, SEC-01 |
| R-014 | DATA | Stale Rule Configuration | 2 | RC-01, RC-03..RC-05 |
| R-015 | DATA | Event contract drift | 2 | CT-01, CT-02 |
| R-017 | OPS | Missing `transactionId` in logs | 1 | OBS-01, OB-06 |

---

## NFR Test Coverage Plan

| NFR Category | Requirement / Threshold | Planned Validation | Tool / Level | Evidence Artifact | Priority |
| --- | --- | --- | --- | --- | --- |
| Security | 401/403/404 rules (FR-2/3/4/10/17); adaptive hash; env secrets; no stack traces | AUTH-04..AUTH-11, ACC-02, ERR-01, SEC-01 | API, INT, CI | Failsafe reports; secret-scan job log | P0–P1 |
| Performance | p95 < 100 ms @ 50 req/s × 60 s (NFR-1) | PERF-01 (spread payers), PERF-02 | k6 | `load-test/results/*.json` + README number | P1, P3 |
| Reliability | Outbox survives broker outage; 5 attempts then DLQ; Redis down → 503; lock 2 s → 503 | OB-03, OB-04, OB-07, IK-05, CC-04, RS-01..RS-04, AN-04, ST-05 | INT (container stop/pause) | Failsafe reports | P0–P2 |
| Maintainability | Unit + Testcontainers tests in CI (NFR-6/7); AD-1/AD-12 boundaries | ARCH-01, CT-01, CI pipeline | ArchUnit, GitHub Actions | CI run history on `main` | P1–P2 |
| Observability | Actuator health; `transactionId` across services (NFR-8) | OBS-01, E2E-05 | INT log capture, compose health | Test report; compose `--wait` log | P1–P2 |

**Thresholds settled 2026-12-03:** k6 `http_req_failed` rate < 1% alongside `p(95)<100` (Q-TD1); async polling budget `atMost` 10 s in INT/API tests and 30 s in the Smoke Test (Q-TD2).

**Missing evidence sources:** dependency vulnerability scan tool (assumption: Dependabot).

---

## Entry Criteria

- [ ] PRD and Architecture approved (CLAUDE.md rule 1) — done 2026-11-25
- [x] B-1..B-4 decided 2026-12-03 (Architecture doc); implementation lands in the walking-skeleton, Idempotency and Settlement stories
- [ ] Walking skeleton: multi-module build + one Testcontainers test per dependency passing locally and in CI
- [ ] Test data builders and base test classes available (`PaymentApiIntegrationTest`, `FraudWorkerIntegrationTest`)
- [ ] `test` profile with short timings committed
- [ ] For E2E: `docker compose up --wait` healthy on a clean checkout

## Exit Criteria

- [ ] All P0 scenarios passing (100%)
- [ ] P1 ≥ 95% passing; every failure has an issue and is accepted before `v1.0.0`
- [ ] No open bug affecting balances, settlement, idempotency, or access control
- [ ] Every FR acceptance bullet maps to ≥ 1 passing scenario (requirement coverage 100%)
- [ ] PERF-01 run recorded and the measured p95 published in the README
- [ ] Smoke Test exits 0 on a fresh clone (SM-1); SM-2 manual QA checklist recorded

---

## Test Coverage Plan

**IMPORTANT:** P0/P1/P2/P3 = **priority and risk level** (what to focus on if time-constrained), NOT execution timing. See "Execution Strategy" for when tests run. Scenario keys in backticks (`IK-01`) are stable names to reuse in story acceptance criteria.

### P0 (Critical)

**Criteria:** Critical business, security, data-integrity, or compliance impact with no safe workaround. Risk score is supporting evidence and is not a required condition.

| Test ID | Scenario (Requirement) | Test Level | Risk Link | Notes |
| --- | --- | --- | --- | --- |
| **P0-001** `AUTH-04` | Password persisted only as adaptive hash; never in logs (FR-1, NFR-4) | INT | R-016 | Log capture + DB read |
| **P0-002** `AUTH-05` | Login valid → 200 token + expiry; claims `sub=userId`, `role` (FR-2, AD-11) | API | R-006 |  |
| **P0-003** `AUTH-06` | Wrong password vs unknown user → identical 401 body (FR-2) | API | R-006 | No username enumeration |
| **P0-004** `AUTH-07` | Missing / malformed / expired / wrong-signature token → 401 ProblemDetail on every protected endpoint of **payment-api** (FR-2, AD-11) | API | R-006 | Parametrized over endpoint list |
| **P0-005** `AUTH-08` | Same 401 matrix on **fraud-worker** `/admin/rule-configuration` (FR-2, AD-11) | API | R-006 | Tokens minted from `JWT_SECRET` |
| **P0-006** `AUTH-09` | Admin → `POST /transactions`, `POST /accounts/me/deposits` = 403; Account Holder → `GET/PUT /admin/rule-configuration` = 403 (FR-3, FR-17) | API | R-006 |  |
| **P0-007** `ACC-02` | No route exposes another holder's balance (only `/me`); ids from another user not accepted (FR-4) | API | R-006 |  |
| **P0-008** `ACC-03` | Deposit → 201, balance += exactly amount (FR-5) | API | R-002 |  |
| **P0-009** `TX-01` | Create → 201 + `Location`, `PRELIMINARY_APPROVED`, payer debited, payee NOT credited, outbox row present (FR-6, AD-2) | API | R-003 |  |
| **P0-010** `TX-02` | Insufficient balance → 422 `INSUFFICIENT_BALANCE`; no debit, no transaction row, no outbox row (FR-6) | API | R-002, R-003 |  |
| **P0-011** `CC-01` | Balance B, K concurrent debits of A (K·A > B) → exactly ⌊B/A⌋ succeed, rest 422, final = B − ⌊B/A⌋·A (FR-7) | INT | R-002 | Latch start; K sized vs 2 s lock timeout (TC-7) |
| **P0-012** `CC-02` | Deposits concurrent with debits → no lost update (FR-7) | INT | R-002 |  |
| **P0-013** `CC-03` | Payee credit and Reversal concurrent with debits on same account → no lost update (FR-7, AD-5) | INT | R-002, R-004 |  |
| **P0-014** `IK-01` | Same key + same payload → original status, body, `Location`, `Content-Type`; nothing re-executed (balance, row counts) (FR-8, AD-8) | API | R-001 | Parametrized over both routes |
| **P0-015** `IK-02` | Same key + different payload → 422 (FR-8) | API | R-001 |  |
| **P0-016** `IK-03` | Same key while first in flight → 409 (FR-8) | API | R-001 | Hold first request via account row lock |
| **P0-017** `IK-04` | Missing `Idempotency-Key` → 400 (both routes) (FR-5, FR-8) | API | R-001 |  |
| **P0-018** `IK-05` | Redis unavailable → 503, zero PostgreSQL writes (FR-8) | API | R-001 | Stop/pause Redis container |
| **P0-019** `IK-06` | Business 4xx (e.g. 422) stored and replayed identically even after state changes (FR-8) | API | R-001 |  |
| **P0-020** `IK-07` | 5xx **before** commit releases key → retry with same key executes once (FR-8, AD-8) | API | R-001 | Trigger via lock timeout (CC-04) |
| **P0-021** `IK-08` | 5xx **after** commit is stored → retry replays, no second debit (AD-8) | API | R-001 | Needs test-only post-commit failure hook (TC-5) |
| **P0-022** `IK-09` | Same key from two users → independent (per-user scope); same key on deposit vs transaction → independent (FR-8, AD-8) | API | R-001 |  |
| **P0-023** `OB-01` | Commit writes exactly one outbox row in the same tx; payload = contract (FR-9, AD-2) | INT | R-003 |  |
| **P0-024** `OB-02` | Rollback after outbox insert → no row, no message (FR-9) | INT | R-003 | Force exception after insert |
| **P0-025** `OB-03` | Broker stopped → 201; broker back → event delivered without manual action, `published_at` set (FR-9) | INT | R-003 | Stop/start RabbitMQ container |
| **P0-026** `OB-04` | `published_at` set only after positive confirm; unroutable (returned) message stays unpublished and is retried (AD-2, AD-9) | INT | R-005 | Unbind queue in test |
| **P0-027** `RU-01` | Impossible Travel: SP→Berlin minutes apart fires; same city doesn't; no previous → SKIPPED; speed == max boundary (FR-13) | UNIT | R-008 | Haversine reference values |
| **P0-028** `RU-05` | Score = sum of fired weights; score == threshold → FRAUD_ALERT; below → COMPLETED; SKIPPED = 0 (FR-14) | UNIT | R-008 |  |
| **P0-029** `AN-01` | Event → dossier with all FR-16 fields + `resultEvent`; `RiskAssessedEvent` published with confirm, then ack (FR-14, FR-16, AD-4) | INT | R-004, R-005 |  |
| **P0-030** `AN-02` | Same event twice → one dossier; stored `resultEvent` republished byte-equal (FR-15, AD-4) | INT | R-004 |  |
| **P0-031** `AN-03` | Concurrent duplicate deliveries → `DuplicateKeyException` path republishes stored event, one dossier (FR-15, AD-4) | INT | R-004 |  |
| **P0-032** `ST-01` | `COMPLETED` → status COMPLETED + payee credited exactly once, atomically (FR-14, AD-5) | INT | R-004 |  |
| **P0-033** `ST-02` | `FRAUD_ALERT` → Reversal to payer; payee never credited (FR-14, AD-5) | INT | R-004 |  |
| **P0-034** `ST-03` | Duplicate `RiskAssessedEvent` → 0 rows updated → ack, no balance change (FR-15, AD-5) | INT | R-004 |  |
| **P0-035** `ST-04` | Concurrent duplicate `RiskAssessedEvent`s → exactly one credit (FR-15, AD-5) | INT | R-004 |  |
| **P0-036** `E2E-01` | UJ-1: register, login, deposit 500, pay 80 → 201 → `COMPLETED`, payee +80 (UJ-1, SM-1) | E2E | R-007 | Smoke Test |
| **P0-037** `E2E-02` | UJ-2: SP then Berlin → `FRAUD_ALERT`, payer refunded, payee not credited, dossier exists (UJ-2, SM-1) | E2E | R-007, R-008 | Smoke sets Rule Configuration first |
| **P0-038** `E2E-03` | Idempotent retry returns same response, one debit (UJ-3, SM-1) | E2E | R-007, R-001 |  |

**Total P0:** ~38 scenarios

---

### P1 (High)

**Criteria:** Core, frequent, or complex behavior with material user reach and a limited workaround. Risk score is supporting evidence and is not a required condition.

| Test ID | Scenario (Requirement) | Test Level | Risk Link | Notes |
| --- | --- | --- | --- | --- |
| **P1-001** `AUTH-01` | Register → 201, User ACCOUNT_HOLDER + Account balance 0 (FR-1) | API | R-006 |  |
| **P1-002** `AUTH-02` | Duplicate username → 409 ProblemDetail (FR-1) | API | — |  |
| **P1-003** `AUTH-10` | Admin bootstrapped from `ADMIN_USERNAME/PASSWORD` env; can log in (FR-3, NFR-4) | INT | R-016 |  |
| **P1-004** `AUTH-11` | Unauthenticated request with `Idempotency-Key` never claims a Redis key (filter after security) (AD-8) | API | R-001 |  |
| **P1-005** `ACC-01` | `GET /accounts/me` returns own id + balance (FR-4) | API | — |  |
| **P1-006** `ACC-04` | Money validation: ≤ 0, > 2 decimals, scale handling (FR-5, FR-6) | UNIT | — | Shared validator; 1 representative per endpoint at API |
| **P1-007** `ACC-05` | Balance reflects deposit, debit, credit, Reversal (FR-4) | API | R-002 | Settlement driven by publishing `RiskAssessedEvent` in test |
| **P1-008** `TX-03` | Payee unknown → 404; payee == payer → 422 (FR-6) | API | — |  |
| **P1-009** `TX-04` | Coordinates missing / lat ∉ [-90,90] / lon ∉ [-180,180] → 400 (FR-6) | UNIT | — | Boundary table; 1 API representative |
| **P1-010** `TX-05` | `previousTransaction` = latest non-FRAUD_ALERT (pending counts), null when none; `createdAt` assigned after lock (AD-6, FR-13) | INT | R-008 | Fixed `Clock` |
| **P1-011** `TX-06` | `Account.debit/credit` reject negative result; scale 2 (FR-7, AD-7) | UNIT | R-002 |  |
| **P1-012** `CC-04` | Row lock held > 2 s by another connection → 503 `LOCK_TIMEOUT`, nothing debited (AD-7) | INT | R-011 | AD-7 mandates this test |
| **P1-013** `IK-10` | Claim TTL 30 s, stored TTL 24 h (inspect Redis TTL, no waiting) (FR-8, AD-8) | INT | R-001 |  |
| **P1-014** `IK-11` | Stale owner cannot finalize/release a key re-claimed by another owner (Lua CAS) (AD-8) | INT | R-001 |  |
| **P1-015** `OB-05` | Two relays (`SKIP LOCKED`) → each row published once (AD-2) | INT | R-003 |  |
| **P1-016** `OB-06` | AMQP `message-id = eventId`, `correlation-id = transactionId`, persistent, payload verbatim (AD-6, AD-9) | INT | R-005, R-017 |  |
| **P1-017** `OB-07` | Worker absent → transactions stay `PRELIMINARY_APPROVED`, message waits in queue (depth ≥ 1) (FR-9) | INT | R-003 | Worker return covered by AN-01 + SM-2 manual QA |
| **P1-018** `RU-02` | Impossible Travel with Δt = 0 / negative Δt handled without exception (FR-13) | UNIT | R-008 |  |
| **P1-019** `RU-03` | Unusual Amount: history < N → SKIPPED; = N evaluates; factor boundary (FR-11) | UNIT | R-008 |  |
| **P1-020** `RU-04` | Atypical Time: Cold Start SKIPPED; low-frequency bucket fires; zone `America/Sao_Paulo` around midnight UTC (FR-12, AD-10) | UNIT | R-008 | Fixed `Clock`; cut-order item 2 |
| **P1-021** `RU-06` | Payer History query: same payer, `COMPLETED`, `createdAt < event.createdAt`, current excluded, Decimal128 (AD-13, FR-11) | INT | R-008 | Seed dossiers directly |
| **P1-022** `AN-04` | `RiskAssessedEvent` publish returned/nacked → message not acked → retries → DLQ; no second dossier (AD-4, AD-9) | INT | R-005, R-009 |  |
| **P1-023** `AN-05` | FRAUD_ALERT dossier alone names fired rules with points + reason; dossier never updated (FR-16) | UNIT | R-008 |  |
| **P1-024** `ST-05` | Unknown `transactionId` → retry → `payments.risk-assessed.dlq` (AD-5, FR-18) | INT | R-009 |  |
| **P1-025** `ST-06` | Failure after status update, before credit → both rolled back (FR-14) | INT | R-004 | Test-only failure hook |
| **P1-026** `RC-01` | Admin GET/PUT; PUT creates version n+1 (FR-17, AD-10) | API | R-014 | Isolated class (TC-6) |
| **P1-027** `RC-02` | Invalid config (negative weight, threshold ≤ 0, N < 1) → 400 (FR-17) | API | — |  |
| **P1-028** `RC-03` | PUT then next analysis uses new values; dossier records new `ruleConfigVersion` (cache invalidated) (FR-17, AD-10) | INT | R-014 |  |
| **P1-029** `RS-01` | Poison on `fraud.transaction-created` → configured attempts with backoff → DLQ; healthy event processed meanwhile (FR-18, AD-9) | INT | R-009 | Short timings in `test` profile |
| **P1-030** `RS-02` | DLQ replay (move back to main queue) settles once; replaying twice is safe (FR-18, FR-15) | INT | R-009, R-004 |  |
| **P1-031** `CT-01` | Golden JSON for both events: amount `"80.00"`, UTC Instant, nullable `previousTransaction` (AD-6) | UNIT | R-015, R-012 | In `event-contracts` |
| **P1-032** `ERR-01` | All error statuses (400/401/403/404/409/422/503) render ProblemDetail with `code`; no stack trace (NFR-3) | API | R-016 | Assert across representative cases on both services |
| **P1-033** `E2E-04` | After Berlin is settled `FRAUD_ALERT`, next SP payment → `COMPLETED` (FR-13) | E2E | R-007 | Wait for settlement first (TC-8) |
| **P1-034** `E2E-05` | Fresh clone → `docker compose up` all healthy → smoke exits 0 in < 10 min (NFR-5, SM-1) | E2E | R-007 | CI job |
| **P1-035** `PERF-01` | `POST /transactions` p95 < 100 ms @ 50 req/s × 60 s, spread payers; summary committed (NFR-1) | PERF | R-010 |  |
| **P1-036** `SEC-01` | CI secret scan; `.env` ignored; only marked dev defaults (NFR-4) | CI | R-016 |  |

**Total P1:** ~36 scenarios

---

### P2 (Medium)

**Criteria:** Secondary behavior with narrower user reach and an acceptable workaround. Risk score is supporting evidence and is not a required condition.

| Test ID | Scenario (Requirement) | Test Level | Risk Link | Notes |
| --- | --- | --- | --- | --- |
| **P2-001** `AUTH-03` | Blank fields / weak password → 400 with `errors[]` (FR-1, NFR-2) | API | — | Bounds of password rule in UNIT |
| **P2-002** `CC-05` | DB `CHECK (balance >= 0)` rejects a negative write (AD-7) | INT | R-002 | Defense in depth |
| **P2-003** `RC-04` | Redis unavailable → analysis falls back to MongoDB latest version (AD-10) | INT | R-014 |  |
| **P2-004** `RC-05` | Empty collection → defaults seeded as v1; unique `version` index (FR-17, AD-10) | INT | R-014 |  |
| **P2-005** `RS-03` | Both services declare identical topology in any start order (no `PRECONDITION_FAILED`) (AD-9) | INT | R-005 |  |
| **P2-006** `RS-04` | Malformed JSON message → reaches DLQ (document whether it is retried) (FR-18) | INT | R-009 | Spring AMQP treats conversion errors as fatal |
| **P2-007** `CT-02` | Unknown fields ignored; `schemaVersion` present (AD-6) | UNIT | R-015 |  |
| **P2-008** `ERR-02` | OpenAPI `/v3/api-docs` lists every endpoint on both services (NFR-2) | API | — |  |
| **P2-009** `ARCH-01` | ArchUnit: `@Transactional` only on services; controllers/listeners never call repositories; fraud-worker has no JPA/PostgreSQL deps (AD-1, AD-12) | UNIT | R-012 |  |
| **P2-010** `OBS-01` | `transactionId` in MDC in relay, worker listener, settlement listener (NFR-8) | INT | R-017 | Log capture |

**Total P2:** ~10 scenarios

---

### P3 (Low)

**Criteria:** Rare, cosmetic, or experimental behavior with minimal impact and an easy workaround. Risk score is supporting evidence and is not a required condition.

| Test ID | Scenario (Requirement) | Test Level | Risk Link | Notes |
| --- | --- | --- | --- | --- |
| **P3-001** `PERF-02` | Before/after numbers for one documented optimization (NFR-1) | PERF | R-010 | Cut-order item 3 |

**Total P3:** ~1 scenarios

---

## Execution Strategy

**Philosophy:** Run everything in PRs unless there is significant infrastructure overhead. With singleton Testcontainers per module and short test timings, the full functional suite should fit in ~10–15 min.

### Every PR: Maven test suite (~10–15 min)

- `mvn verify`: Surefire (UNIT, ArchUnit, contract golden tests) + Failsafe (INT, API) for all modules, all priorities.
- Secret scan job.
- Total: ~77 scenarios (all except E2E/PERF).

### PRs to `main`: Compose + Smoke Test (~5–10 min)

- `docker compose up --build --wait` then `scripts/smoke-test.sh` (E2E-01..E2E-05).
- Why separate: builds both images and starts six containers.

### On demand / before `v1.0.0`: k6 + real-timing resilience

- PERF-01/PERF-02 against local compose; results committed under `load-test/`.
- One run of RS-01 with production retry timings (1 s → 30 s) to confirm real backoff.

**Manual tests (excluded from automation):**

- SM-2 manual QA checklist (every FR consequence).
- README DLQ replay procedure walked through on the management console (FR-18).
- README ⊆ code review (SM-5, NFR-9).

---

## QA Effort Estimate

| Priority | Count | Effort Range | Notes |
| --- | --- | --- | --- |
| P0 | ~38 | ~30–45 h | Concurrency, idempotency, outbox and settlement fault tests |
| P1 | ~36 | ~20–30 h | API behavior, rules, resilience, contracts |
| P2 | ~10 | ~4–8 h | Defense in depth, docs, ArchUnit, logs |
| P3 | ~1 | ~1–3 h | Optimization before/after |
| Infra | — | ~8–14 h | Base classes, builders, `test` profile, smoke script, k6 script |
| **Total** | ~85 | **~63–100 h (~1.5–2.5 weeks)** | **Solo builder, written inside each story** |

**Assumptions:** includes design, implementation, debugging and CI wiring; excludes maintenance; B-1..B-4 implemented in their stories.

---

## Implementation Planning Handoff

| Work Item | Owner | Target Milestone | Dependencies/Notes |
| --- | --- | --- | --- |
| `Clock` bean, timing properties, `test` profile | Dev | Walking skeleton | B-1, B-2 |
| Base IT classes + singleton containers + builders | Dev | Walking skeleton | R-012, R-013 |
| Golden JSON tests in `event-contracts` | Dev | Contracts story | CT-01, CT-02 |
| Failure hooks (post-commit, mid-settlement) | Dev | Idempotency / Settlement stories | B-3 |
| `scripts/smoke-test.sh` + CI compose job | Dev | Smoke-test story | R-007 |
| k6 script + committed summary | Dev | Load-test story | R-010, Q-TD1 |

---

## Tooling & Access

| Tool or Service | Purpose | Access Required | Status |
| --- | --- | --- | --- |
| Docker on CI runner | Testcontainers, compose smoke | GitHub-hosted `ubuntu-latest` | Ready |
| k6 | Load test (NFR-1) | Local install / Docker image | Pending (pin at first use) |
| RabbitMQ management API | DLQ depth assertions, replay | `rabbitmq:4.4-management` + shovel plugins | Ready (AD-9) |

---

## Interworking & Regression

| Service/Component | Impact | Regression Scope | Validation Steps |
| --- | --- | --- | --- |
| **payment-api** | Fast Path, idempotency, outbox, settlement | All `payment-api` UNIT/INT/API | `mvn -pl payment-api verify` |
| **fraud-worker** | Rules, dossier, rule config, admin auth | All `fraud-worker` UNIT/INT/API | `mvn -pl fraud-worker verify` |
| **event-contracts** | Shared by both services | Both modules + CT-* | `mvn verify` (full reactor) on any contract change |
| **docker-compose / Dockerfiles** | Startup and health | E2E-01..E2E-05 | Compose + smoke CI job |

**Regression strategy:** any change to `event-contracts` or messaging topology constants runs the full reactor plus the Smoke Test before merge.

---

## Appendix A: Code Examples & Tagging

**JUnit 5 tags for selective execution:**

```java
@Tag("P0") @Tag("security")
class AdminEndpointSecurityIT extends FraudWorkerIntegrationTest {

  @Test
  void account_holder_cannot_update_rule_configuration() {
    var token = tokens.mint(UUID.randomUUID(), Role.ACCOUNT_HOLDER);

    var response = api.putRuleConfiguration(token, ruleConfigs.defaults());

    assertThat(response.status()).isEqualTo(403);
    assertThat(response.problem().code()).isEqualTo("FORBIDDEN");
  }
}
```

**Async assertion (no sleeps):**

```java
await().atMost(SETTLE_BUDGET) // 10 s in tests, 30 s in the Smoke Test (Q-TD2)
       .untilAsserted(() -> assertThat(transactions.statusOf(txId)).isEqualTo(COMPLETED));
```

**Run specific tags:**

```bash
mvn verify -Dgroups=P0             # only P0
mvn verify -Dgroups="P0 | P1"      # P0 + P1
mvn verify -Dgroups=security       # security matrix
mvn verify                         # everything (PR default)
```

---

## Appendix B: Knowledge Base References

- **Risk Governance**: `risk-governance.md` — scoring and gate rules
- **NFR Criteria**: `nfr-criteria.md` — NFR categories and evidence
- **ADR Quality Readiness Checklist**: `adr-quality-readiness-checklist.md` — testability review
- **Test Levels Framework**: `test-levels-framework.md` — unit vs integration vs E2E
- **Test Quality**: `test-quality.md` — no hard waits, isolation, explicit assertions, unique data

---

**Generated by:** BMad TEA Agent
**Workflow:** `bmad-testarch-test-design`
**Version:** 4.0 (BMad v6)
