# Elicitation — Epic List (payment-risk-gateway)

Target: `target.md` (staged epic list from bmad-create-epics-and-stories step 2).

## Round 1

Push files: `round-1-push-1-pre-mortem.md`, `round-1-push-2-steelmanning.md`, `round-1-push-3-consistency-check.md`.

### Proposed revision (7 epics)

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

**Gate:** IK-01..IK-11 (deposit route), ACC-03, CC-02, CC-04.

### Epic 3: Payers send money instantly, and every payment reaches the fraud queue — target 12-09
Create a Transaction and get `201 PRELIMINARY_APPROVED`, then query its status. The event reaches `fraud.transaction-created` even if the broker was down when the Transaction was created.
**FRs:** FR6, FR7 (debits), FR9 (emission), FR10
**Notes:**
- Covers AD-6 contracts, AD-2 outbox + relay and AD-9 topology.
- `POST /transactions` is registered in the AD-8 filter. The transaction route is added to the IK-01/IK-09 parameters, with no new keys. R-001 also blocks closing this epic.
- MDC `transactionId` + AMQP `correlation-id` propagation starts in the first story that logs a Transaction.

**Gate:** TX-01, TX-02, CC-01, CT-01, OB-01..OB-04, IK-01/IK-09 (transaction route).

### Epic 4: Every payment gets a verdict and settles — the money moves — target 12-11
The worker evaluates Unusual Amount and Impossible Travel against the seeded default Rule Configuration (v1), writes the Risk Dossier and publishes `RiskAssessedEvent`. `payment-api` then settles exactly once: it credits the Payee or reverses to the Payer. UJ-1 and UJ-2 work end to end.
**FRs:** FR11, FR13, FR14, FR15, FR16, FR9 (end to end)
**Notes:**
- Depends on E3 (AD-6 contracts, AD-9 topology).
- Covers AD-1, AD-4, AD-5 (conditional transition) and AD-13. AD-10 is read-side only here: defaults seeded as v1, plus the cache.
- Default rule numbers (Q-D) are decided here.
- The happy-path Smoke Test (UJ-1) starts running in CI.

**Gate:** RU-01, AN-01..AN-03, ST-01..ST-04, E2E-01 (UJ-1).

### Epic 5: Failures never lose money — target 12-13
Failures go through retry with backoff and then to the DLQ, with safe replay. Settlement stays atomic under injected failure, concurrent credits and Reversals never lose updates, and logs follow a Transaction across both services.
**FRs:** FR18, FR7 (credit/Reversal concurrency), FR14 (atomicity under failure) · **NFR:** NFR8 (OBS-01)
**Notes:** reuses the B-3 hook from E2 and adds an injection point between the status update and the credit.
**Gate:** RS-01, RS-02, CC-03, OBS-01.

### Epic 6: The Admin tunes fraud detection at runtime — target 12-15
`GET/PUT /admin/rule-configuration` on the worker, with JWT validation (AD-11), the Atypical Time rule, and versioned configurations.
**FRs:** FR17, FR12 · versioning (part of FR16/FR17)
**Notes:**
- Story order: (1) Admin endpoint + cache invalidation (not cuttable; the Smoke Test needs it), (2) FR12 Atypical Time, (3) versioning.
- Stories 2 and 3 are PRD cut-order items 2 and 1. Nothing else may depend on them.

**Gate:** RC-01, RC-03, RU-05, AUTH-08, AUTH-09.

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

- E4 not done by 12-11 → cut versioning and FR12 (E6 stories 2–3).
- E5 not done by 12-13 → cut the load-test before/after optimization.

### Coverage

- **FR:** FR1–4 → E1 · FR5, FR8 → E2 · FR6, FR10 → E3 · FR7 → E2/E3/E5 · FR9 → E3/E4 · FR11, FR13, FR15, FR16 → E4 · FR14 → E4/E5 · FR17, FR12 → E6 · FR18 → E5
- **NFR:** NFR1 E7 · NFR2/3/6/10 all · NFR4 E1 · NFR5 E1 infra / E7 full · NFR7 E1 build / E7 GHCR+smoke · NFR8 E1 health / E3 MDC / E5 OBS-01 · NFR9, NFR11 E7 (README grows per epic)
- **P0:** every P0 key maps to exactly one story; ACC-02 is now explicit in E1. Full key → story table built in step 3.

### Decision for the user

- **7 epics (above, Steelmanning) vs 6 epics (Pre-mortem).** The 6-epic variant keeps Admin tuning inside E4 as the final stories, and E5 is resilience only. Both close the loop in E4. 7 epics isolates the cuttable items at the end. 6 epics keeps the rule configuration together with the worker.

### Set aside

- Steelmanning's full vertical-slice reorder (worker + settlement inside E2). The push itself rejected it, because E2 → E3 is sound.

### Outcome

All 10 changes applied; 7-epic structure chosen by the user (2026-12-03). 6-epic variant rejected.

## Round 2

Launched Subtraction, Assumption Audit and Stakeholder Lens (interviewer) on the accepted version; the session ended before they returned. The user chose to continue (C) without them — round 2 abandoned, no changes.
