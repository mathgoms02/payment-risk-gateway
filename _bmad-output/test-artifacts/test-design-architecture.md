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
  - _bmad/tea/config.yaml
---

# Test Design for Architecture: Payment & Fraud Risk Gateway

**Purpose:** Architectural concerns, testability gaps, and NFR requirements for review by Architecture/Dev. Serves as the contract between QA and Engineering on what must be in place before test development begins.

**Date:** 2026-12-03
**Author:** Matheusg (with BMad TEA)
**Status:** Blockers B-1..B-4 decided 2026-12-03 (recommendations accepted)
**Project:** payment-risk-gateway
**PRD Reference:** `_bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md`
**ADR Reference:** `_bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md` (AD-1..AD-13)

---

## Executive Summary

**Scope:** System-level test design for the MVP: `payment-api` (auth, accounts, deposits, Fast Path, idempotency, outbox, settlement) and `fraud-worker` (Risk Analysis, Risk Dossier, Rule Configuration), PRD FR-1..FR-18 and NFR-1..NFR-11.

**Business Context** (PRD):

- **Impact:** Portfolio project; primary success metric is SM-1 (Smoke Test passes on a fresh clone). Money must never be duplicated or lost.
- **Problem:** Accept payments in milliseconds while fraud analysis runs asynchronously, with reversal on `FRAUD_ALERT`.
- **Launch:** Personal end date 2026-12-16; tag `v1.0.0`.

**Architecture:**

- **AD-1/AD-5:** Service-owned data; settlement through `RiskAssessedEvent` with a conditional status update (exactly-once).
- **AD-2/AD-9:** Transactional outbox + confirmed publishing; stateless retry → DLQ.
- **AD-7/AD-8:** Pessimistic locking (one account per DB tx, 2 s timeout); one Redis idempotency filter for every critical write.

**Expected Scale:** 50 req/s for 60 s on local `docker compose` (NFR-1, `[ASSUMPTION]`); single node, no HA.

**Risk Summary:**

- **Total risks:** 17
- **High-priority (≥6):** 7 (1 at score 9 — gate blocker until mitigated)
- **Test effort:** ~85 scenarios, ~63–100 h (~1.5–2.5 weeks of focused effort), written alongside each story

---

## Quick Guide

### 🚨 BLOCKERS - Team Must Decide (Can't Proceed Without)

**Pre-Implementation Critical Path** — needed before integration tests can be written deterministically. **All four accepted on 2026-12-03; they are now implementation requirements.**

1. ✅ **B-1: Injectable `Clock`** — Both services take time from a `java.time.Clock` bean (transaction `createdAt`, Atypical Time, Impossible Travel, dossier timestamps). No direct `Instant.now()`. (owner: Dev, walking-skeleton story)
2. ✅ **B-2: Every timing is a property** — relay interval, retry intervals/attempts, lock timeout, idem claim TTL, rules cache TTL, and an explicit **publisher confirm timeout, default 5 s** (AD-4/AD-9 say a timeout fails the publish but gave no value). A `test` profile shrinks them. (owner: Dev, walking-skeleton story)
3. ✅ **B-3: Test-only failure hooks** — a seam to throw after commit (AD-8 "5xx after commit is stored") and between status update and credit (FR-14 atomicity). Activated only by a test configuration. (owner: Dev, Idempotency + Settlement stories)
4. ✅ **B-4: FR-8 payload-equality semantics** — **Decision: raw-body semantics.** The SHA-256 is taken over the raw request bytes, as AD-8 states; a retry must resend the identical body, and byte-different JSON with the same meaning gets `422`. Documented in the OpenAPI description of `Idempotency-Key` and in the README. No canonicalization. (owner: Builder)

**Status:** all 4 decided. B-1 and B-2 go into the walking-skeleton story; B-3 into the Idempotency and Settlement stories; B-4 is pinned by IK-02.

---

### ⚠️ HIGH PRIORITY - Team Should Validate (We Provide Recommendation, You Approve)

1. **R-001: Idempotency filter** — Treat as the riskiest component; build it as its own story with the IK suite (QA doc) green before the Transaction story merges. (approve: Builder)
2. **R-002 / TC-7: FR-7 test sizing** — Choose K and Hikari pool so cumulative lock hold stays < 2 s; otherwise losers return `503 LOCK_TIMEOUT` instead of `422`. Record K in the test. (approve: Builder)
3. **R-007: Smoke Test determinism** — Script sets Rule Configuration first (SM-1), uses unique usernames, polls with a bounded budget, and waits for `FRAUD_ALERT` before the follow-up São Paulo payment (FR-13 vs. Architecture known limitation). (approve: Builder)
4. ✅ **Thresholds** (accepted 2026-12-03) — load-test error rate < 1% (Q-TD1); settle-time budget for polling 10 s with test timings, 30 s in compose (Q-TD2).
5. **Seed content** — Define what `APP_SEED_ENABLED=true` creates (recommend: 2 holders with balance + admin; no dossiers). (approve: Builder)

---

### 📋 INFO ONLY - Solutions Provided (Review, No Decisions Needed)

1. **Test strategy:** Unit for rules/domain/validation/contracts; integration + API tests against real PostgreSQL, Redis, MongoDB, RabbitMQ (Testcontainers) for all money-safety behavior; E2E limited to the Smoke Test journeys.
2. **Tooling:** JUnit 5, AssertJ, Mockito, Testcontainers 2.0.5, Awaitility, ArchUnit, k6. No browser tooling (API-only product).
3. **CI tiers:** Every PR: unit + integration + API (< 15 min target). PR to `main`: compose + Smoke Test. On demand before `v1.0.0`: k6 and real-timing DLQ run.
4. **Coverage:** 85 scenarios — P0 38, P1 36, P2 10, P3 1 (see `test-design-qa.md`).
5. **Quality gates:** P0 100%, P1 ≥ 95%, all score-≥6 mitigations green before `v1.0.0`, requirement coverage 100% (line coverage not gated, per PRD SM-C1).

---

## For Architects and Devs - Open Topics 👷

### Risk Assessment

**Total risks identified:** 17 (7 high-priority score ≥ 6, 7 medium, 3 low)

#### High-Priority Risks (Score ≥6) - IMMEDIATE ATTENTION

| Risk ID | Category | Description | Probability | Impact | Score | Mitigation | Owner | Timeline |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **R-001** | **DATA** | Hand-rolled idempotency filter (`SET NX` + owner token, Lua CAS, response capture after error advice, release only if not committed) runs a retried write twice or replays a wrong response (FR-8, AD-8) | 3 | 3 | **9** | Dedicated story; full FR-8/AD-8 suite against real Redis + PostgreSQL | Dev | Idempotency story |
| **R-002** | **DATA** | Concurrent balance changes drive balance negative or lose an update (FR-7, AD-7) | 2 | 3 | **6** | Latch-started concurrency tests on real PostgreSQL; `CHECK` constraint; lock-timeout test | Dev | Deposit + Transaction stories |
| **R-003** | **DATA** | Outbox emits no event for a committed Transaction or one for a rollback (FR-9, AD-2) | 2 | 3 | **6** | Rollback / broker-down / `SKIP LOCKED` tests | Dev | Outbox story |
| **R-004** | **DATA** | Redelivery or concurrent consumers (concurrency 2–4) settle twice or write two dossiers (FR-15, AD-4, AD-5) | 2 | 3 | **6** | Duplicate and concurrent-duplicate delivery tests on both consumers | Dev | Analysis + Settlement stories |
| **R-005** | **TECH** | Confirm/return handling wrong → messages silently dropped or acked before confirm (AD-4, AD-9) | 2 | 3 | **6** | Unroutable/returned publish tests on relay and worker | Dev | Outbox + Analysis stories |
| **R-006** | **SEC** | Broken access control: other holder's data, Admin paying, holder editing rules, bad JWT accepted by either service (FR-2..FR-4, FR-10, FR-17, AD-11) | 2 | 3 | **6** | Per-endpoint 401/403/404 matrix on both services | Dev | Identity story + each endpoint story |
| **R-007** | **OPS** | Smoke Test fails on a fresh clone (health ordering, async timing, time-of-day, rerun collisions) — SM-1 is the primary metric | 2 | 3 | **6** | Deterministic smoke script; compose + smoke in CI | Dev | Smoke-test + CI stories |

#### Medium-Priority Risks (Score 3-5)

| Risk ID | Category | Description | Probability | Impact | Score | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-008 | BUS | Rules/scoring miscompute (haversine, Cold Start N, history filter, time zone, `≥` threshold) → false positive reversal or missed fraud (FR-11..FR-14, AD-13) | 2 | 2 | 4 | Boundary-table unit tests; history query on real MongoDB | Dev |
| R-009 | OPS | Retry/DLQ misbehaves: poison blocks others (backoff holds a listener thread), conversion errors skip retry, DLQ unreached (FR-18, AD-9) | 2 | 2 | 4 | Poison-per-queue tests with parallel healthy event; replay test | Dev |
| R-010 | PERF | Fast Path p95 ≥ 100 ms (Redis + locked tx + outbox insert; contention if one payer) (NFR-1) | 2 | 2 | 4 | k6 with spread payers, committed result | Dev |
| R-011 | TECH | Lock timeout never fires or mis-mapped; collides with FR-7 expectations (AD-7) | 2 | 2 | 4 | Held-lock test → `503 LOCK_TIMEOUT` | Dev |
| R-012 | TECH | New-generation stack (Boot 4.1, Security 7, Jackson 3, Testcontainers 2) breaks Boot 3 patterns (Architecture Stack note) | 2 | 2 | 4 | Walking skeleton with one container test per dependency + JSON golden test | Dev |
| R-013 | OPS | CI slow/flaky (4 containers, backoff timings, async) blocks "merge only when green" (NFR-7, NFR-10) | 2 | 2 | 4 | Singleton containers, short test timings, Awaitility only | Dev |
| R-016 | SEC | Passwords or stack traces leaked, non-dev secrets committed (FR-1, NFR-3, NFR-4) | 1 | 3 | 3 | Hash/log tests; ProblemDetail tests; CI secret scan | Dev |

#### Low-Priority Risks (Score 1-2)

| Risk ID | Category | Description | Probability | Impact | Score | Action |
| --- | --- | --- | --- | --- | --- | --- |
| R-014 | DATA | Stale Rule Configuration or wrong `ruleConfigVersion` in dossier (AD-10) | 1 | 2 | 2 | Test PUT → next dossier version |
| R-015 | DATA | Event contract drift between services (AD-6) | 1 | 2 | 2 | Golden JSON tests in `event-contracts` |
| R-017 | OPS | `transactionId` missing from MDC on Slow Path (NFR-8) | 1 | 1 | 1 | Log-capture test |

#### Risk Category Legend

- **TECH**: Technical/Architecture · **SEC**: Security · **PERF**: Performance · **DATA**: Data Integrity · **BUS**: Business logic · **OPS**: Operations

---

### NFR Testability Requirements

| NFR Category | Threshold / Requirement | Current Design Support | Gap / Decision Needed | Planned Evidence |
| --- | --- | --- | --- | --- |
| Security | 401/403/404 per FR-2/3/4/10/17; adaptive password hash; secrets from env; no stack traces (NFR-3/4) | Supported (AD-11, ProblemDetail convention) | Dependency vulnerability scan tool not chosen | API test reports; CI secret scan |
| Performance | `POST /transactions` p95 < 100 ms and error rate < 1% @ 50 req/s × 60 s (NFR-1, Q-TD1) | Supported (AD-2 keeps broker off request thread) | Payer distribution **UNKNOWN** (k6 script spreads payers) | k6 summary in `load-test/`; README number |
| Reliability | Outbox delivery after broker outage; 5 attempts 1s→30s then DLQ; Redis down → 503; lock 2 s | Supported (AD-2, AD-7, AD-8, AD-9) | Settle budget 10 s test / 30 s compose (Q-TD2); confirm timeout 5 s (B-2) | Testcontainers fault tests; Smoke Test |
| Maintainability | Unit + integration per NFR-6; CI per NFR-7; coverage % not a goal (SM-C1) | Supported (AD-12 thin adapters) | — | CI history; ArchUnit rules for AD-1/AD-12 |

**Unknown thresholds:** none blocking. Resolved: error rate < 1% (Q-TD1), settle budget 10 s / 30 s (Q-TD2), confirm timeout 5 s (B-2). Availability SLA, RTO/RPO, scalability: N/A — local single-node MVP (PRD §6).

**Assessment boundary:** Final PASS/CONCERNS/FAIL belongs in `nfr-assess` after implementation evidence exists.

---

### Testability Concerns and Architectural Gaps

**🚨 ACTIONABLE CONCERNS**

#### 1. Blockers to Fast Feedback (WHAT WE NEED FROM ARCHITECTURE)

| Concern | Impact | What Architecture Must Provide | Owner | Timeline |
| --- | --- | --- | --- | --- |
| **Time not injectable** (TC-1) | Rule tests depend on wall clock; Atypical Time flaky by hour | `Clock` bean in both services (B-1) | Dev | Walking skeleton |
| **Long fixed timings** (TC-4) | Retry/DLQ test ≈ 15 s+ per poison message; relay adds 500 ms per assertion | All timings as properties + confirm timeout (B-2) | Dev | Walking skeleton |
| **No trigger for post-commit 5xx / mid-settlement failure** (TC-5) | AD-8 and FR-14 atomicity unprovable | Test-only failure hooks (B-3) | Dev | Idempotency + Settlement stories |
| **Async-only outcome signal** (TC-3) | Negative assertions ("settled once") need a quiescence point | Accept durable-state oracles: `outbox_event.published_at`, dossier by `_id`, DLQ depth (management API) | Dev | Outbox story |

#### 2. Architectural Improvements Needed (WHAT SHOULD BE CHANGED)

1. **Rule Configuration isolation in tests** (TC-6)
   - **Current problem:** Rule Configuration is global mutable state (AD-10); tests that `PUT` it race with rule tests.
   - **Required change:** Rule-config-mutating tests run in a dedicated class with their own MongoDB/Redis state or serially.
   - **Impact if not fixed:** Intermittent wrong decisions in parallel CI runs.
   - **Owner:** Dev · **Timeline:** Rule Configuration story
2. **Payer History seeding** (TC-2)
   - **Current problem:** Unusual Amount / Atypical Time need ≥ N `COMPLETED` dossiers (AD-13); `APP_SEED_ENABLED` content undefined.
   - **Required change:** Worker tests insert dossiers directly through builders; define seed content.
   - **Impact if not fixed:** Rule integration tests need N full round-trips each.
   - **Owner:** Dev · **Timeline:** First Risk Rule story
3. **Pinned event JSON** (TC-9)
   - **Current problem:** Contract shape (2-decimal string amount, UTC Instant, unknown-field tolerance) is only checked at runtime.
   - **Required change:** Golden-JSON tests in `event-contracts`.
   - **Impact if not fixed:** Cross-service drift found only by the Smoke Test.
   - **Owner:** Dev · **Timeline:** Contracts story

---

### Testability Assessment Summary

#### What Works Well

- ✅ API-only product: every capability reachable over REST or AMQP; no UI automation.
- ✅ All dependencies containerizable with Testcontainers 2.0.5.
- ✅ Precise oracles: dossier `_id = transactionId` (AD-4), conditional status update (AD-5), `CHECK (balance >= 0)` (AD-7), unique `version` (AD-10).
- ✅ Stateless JWT without DB lookup (AD-11): tests mint tokens from `JWT_SECRET`.
- ✅ ProblemDetail with stable `code` → assertions on codes, not messages.
- ✅ Thin adapters (AD-12): domain and rules unit-testable without Spring; enforceable with ArchUnit.

#### Accepted Trade-offs (No Action Required)

- **Pending fraudulent Transaction as `previousTransaction`** can fire Impossible Travel on the next legit one (Architecture known limitation) — tests wait for settlement instead.
- **DLQ replay is manual** through the management console (PRD §7.2) — covered by one integration test plus SM-2 manual QA.
- **No horizontal-scaling, DR or availability tests** — single local node is a non-goal.

---

### Risk Mitigation Plans (High-Priority Risks ≥6)

#### R-001: Idempotency filter double-executes or mis-replays (Score: 9) - CRITICAL

1. Build the filter as its own story before the Transaction story merges.
2. Cover every FR-8 bullet and AD-8 edge case against real Redis + PostgreSQL (QA doc IK-01..IK-11), parametrized over both routes.
3. Implement B-3 so post-commit vs. pre-commit 5xx can both be proven.

**Owner:** Dev · **Timeline:** Idempotency story · **Status:** Planned
**Verification:** IK suite 100% green; E2E-03 green in Smoke Test.

#### R-002: Balance consistency under concurrency (Score: 6) - HIGH

1. Latch-started concurrent debits, deposits, credits and Reversals on one account (CC-01..CC-03).
2. Lock-timeout test (AD-7 mandates it) with K sized per TC-7.

**Owner:** Dev · **Timeline:** Deposit + Transaction stories · **Status:** Planned
**Verification:** Exact final balance across 20 repeated runs in CI without flake.

#### R-003: Outbox loss or phantom event (Score: 6) - HIGH

1. Rollback → zero outbox rows; broker stopped → `201`, then delivered after restart.
2. Two relays with `SKIP LOCKED` publish each row once.

**Owner:** Dev · **Timeline:** Outbox story · **Status:** Planned
**Verification:** OB-01..OB-05 green.

#### R-004: Double settlement / duplicate dossier (Score: 6) - HIGH

1. Duplicate and concurrent-duplicate `TransactionCreatedEvent` → one dossier, byte-equal republished `resultEvent`.
2. Duplicate and concurrent `RiskAssessedEvent` → one credit or Reversal.

**Owner:** Dev · **Timeline:** Analysis + Settlement stories · **Status:** Planned
**Verification:** AN-02, AN-03, ST-03, ST-04 green.

#### R-005: Silent message loss on publish (Score: 6) - HIGH

1. Unroutable message on relay → row stays unpublished and is retried.
2. Worker publish returned/nacked → source message not acked → retry → DLQ.

**Owner:** Dev · **Timeline:** Outbox + Analysis stories · **Status:** Planned
**Verification:** OB-04, AN-04 green.

#### R-006: Broken access control (Score: 6) - HIGH

1. Parametrized security matrix (no/malformed/expired/foreign-signed token, wrong role, other owner) on every endpoint of both services.

**Owner:** Dev · **Timeline:** Identity story, extended per endpoint story · **Status:** Planned
**Verification:** AUTH-05..09, ACC-02 green.

#### R-007: Smoke Test fails on fresh clone (Score: 6) - HIGH

1. Smoke script: set Rule Configuration, unique usernames, bounded polling, wait for settlement between dependent steps.
2. CI job: `docker compose up` (health-gated) + smoke on PRs to `main`.

**Owner:** Dev · **Timeline:** Smoke-test + CI stories · **Status:** Planned
**Verification:** E2E-01..05 green in CI on a clean runner.

---

### Assumptions and Dependencies

#### Assumptions

1. Solo builder owns both Dev and QA roles; "owner: Dev" means the builder.
2. Tests are written inside each story (not a separate QA phase); estimates are part of the 3-week timebox.
3. Default rule numbers (PRD Q-D) are decided in the first Risk Analysis story; tests always set explicit configuration.

#### Dependencies

1. B-1..B-4 — decided 2026-12-03; implemented in the stories named above.
2. GitHub Actions runner with Docker (Testcontainers) — before the CI story.

#### Risks to Plan

- **Risk:** Timebox (2026-12-16) slips.
  - **Impact:** P2/P3 scenarios and PERF-02 not written.
  - **Contingency:** Drop P2/P3 first, aligned with PRD §7.3 cut order; P0 is never cut.

---

**End of Architecture Document.** Companion recipe: `test-design-qa.md`. Story handoff: `test-design/payment-risk-gateway-handoff.md`.
