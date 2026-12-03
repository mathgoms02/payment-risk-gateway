---
title: "Reconcile review — Architecture spine vs PRD, addendum §A, kickoff, CLAUDE.md"
reviewed: _bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md
date: 2026-11-25
verdict: REVISE (2 high, 4 medium, several low)
---

# Reconcile Review — Architecture Spine

Out of scope, by the user's choice: the stack version override (Boot 4.1, RabbitMQ 4, PostgreSQL 18, MongoDB 8) and the worker owning Rule Configuration with the admin endpoint. Neither is flagged.

## Verdict

**REVISE.** Most of the spine is solid. Q2 (outbox), Q3 (pessimistic locking), the settlement write path (result event), exactly-once settlement, idempotency, error format, the rule config cache, the seed flag, the load-test location and the thin-adapter rule all landed. Two gaps would break PRD requirements at build time:

1. Nothing says where the Payer History comes from for Unusual Amount and Atypical Time.
2. Under the current topology ownership, FR-9 can lose events.

The other findings are smaller but cross-cutting, so the spine should settle them rather than leave them to individual stories.

## Findings

### H1 — History source for Unusual Amount and Atypical Time is undecided (addendum §A "History source"; FR-11, FR-12, Cold Start)

- **What's missing:** Impossible Travel is covered (`previousTransaction` travels in the event, AD-6). Unusual Amount and Atypical Time need the **Payer History**: earlier `COMPLETED` Transactions, their amounts and times of day, and a count to compare against Cold Start N. The worker may not read PostgreSQL (AD-1). The event carries no history. No MongoDB projection is defined. AD-3 says "data a rule needs from an earlier Transaction travels in the event", but the v1 contract carries no such data for these two rules.
- **Why it matters:** two of the three rules cannot be implemented as the spine stands. Stories would each invent a source, which is the drift the spine exists to prevent.
- **Hidden subtlety:** the PRD defines Payer History by **settled** status (`COMPLETED`). If the worker derives history from its own dossiers (decision = `COMPLETED`), a decision parked in `payments.risk-assessed.dlq` counts as history while PostgreSQL still says `PRELIMINARY_APPROVED`. The spine must accept that divergence explicitly or avoid it.
- **Fix:** pick one source and write it down as an AD. Either (a) a worker-owned MongoDB projection (e.g. `payer_history`, or a query over `risk_dossiers` by `payerAccountId` + decision `COMPLETED`, with an index), with the divergence noted as accepted; or (b) add a `payerHistory` summary to `TransactionCreatedEvent` (last M `COMPLETED` amounts and `createdAt`s, plus the count), read inside the creation transaction like `previousTransaction`. Option (b) adds Fast Path read cost (NFR-1). State the M bound.

### H2 — FR-9 "nothing is lost" can fail: messages are unroutable while the consumer-owned queue does not exist yet (AD-9, AD-2; contradicts FR-9)

- **Contradiction:** AD-9 says "the consumer declares its queue, binding, DLX". Take a fresh broker where `fraud-worker` has never started. That is exactly the FR-9 test "with the Fraud Worker stopped, Transactions are still created and nothing is lost", and also the usual Testcontainers setup. `payments.events` has no bound queue, so the relay's publish is **unroutable and silently dropped**. A publisher confirm still acks an unroutable message unless `mandatory` plus a returns callback is used. The relay then sets `published_at`, and the event is gone for good. The same happens to `RiskAssessedEvent` if `payment-api` has not declared `payments.risk-assessed`: the worker acks, the decision is lost, and the Transaction is stuck `PRELIMINARY_APPROVED` with nothing in any DLQ.
- **Secondary:** if the consumer starts before the publisher, binding to an exchange that does not exist yet fails, because only the publisher declares the exchange.
- **Fix:** make topology declaration independent of start order. Either load a RabbitMQ `definitions.json` at broker start, or have both sides declare the full topology idempotently (exchange, queue, binding, DLX). In addition, publish with `mandatory=true` and treat a returned message as not published, so `published_at` stays null.

### M1 — Settlement vs Risk Dossier consistency is only half stated (addendum §A "Settlement vs. Risk Dossier consistency"; FR-16, FR-18)

- **What landed:** worker side. AD-4 (insert the dossier, then publish, and republish the stored decision on redelivery) makes "dossier written, publish failed" safe.
- **What's missing:** API side. When settlement fails permanently and the `RiskAssessedEvent` goes to `payments.risk-assessed.dlq`, the dossier records a "resulting Transaction Status" (FR-16) that PostgreSQL does not have. The spine never says which store is authoritative for status (presumably PostgreSQL) or what the dossier's `decision` means (the decision, not proof of settlement). FR-18 and the README replay procedure also assume one DLQ, but the spine introduces two.
- **Fix:** add one sentence to AD-4 or AD-5: "PostgreSQL is authoritative for Transaction Status; the dossier records the decision; divergence exists only while a `RiskAssessedEvent` is in `payments.risk-assessed.dlq` and closes on replay." Also require the README replay procedure to cover both DLQs.

### M2 — FR-8 replay edge cases: a `5xx` after commit releases the key, so a retry executes twice; a crashed request leaves the key locked for 24 h (AD-8, AD-7)

- **What's missing:** AD-8 inherits "a `5xx` releases the key". It does not say what happens when the PostgreSQL commit succeeded and something after it fails: storing the response in Redis (Redis drops after commit), serialization, or a crash. Releasing the key then lets the client retry and **debit twice**, which breaks FR-8 and FR-7. The reverse case is a process crash after `SET NX EX 86400`: the in-flight marker answers `409` for 24 h, even though the write may or may not have committed. Replay also stores only status and body, but FR-6's `201` carries a `Location` header that the PRD's "original result" implies.
- **Fix:** state that the key is released only on failures **before** the commit (lock timeout, validation, Redis down before the check). After the commit, the response is stored, and if storing fails, the key stays in-flight. Optionally give the in-flight marker a shorter TTL than the stored response. Store and replay `Location` as well.

### M3 — FR-18 visibility and replay: management console "move messages" needs the shovel plugins (AD-9, Stack)

- **What's missing:** FR-18 requires a README procedure that moves a DLQ message back to the main queue through the management console. In RabbitMQ the "Move messages" UI exists only with `rabbitmq_shovel` and `rabbitmq_shovel_management` enabled, and `rabbitmq:4-management` does not enable them. Without them, the operator has to get the message and republish it by hand, and would lose `message-id` (`eventId`), `correlation-id` (`transactionId`) and `content-type`, which AD-6 relies on for tracing.
- **Fix:** have docker compose enable both shovel plugins (an `enabled_plugins` file), and state the replay target: the original exchange plus routing key, or the queue directly. Visibility itself (`<queue>.dlq` in the management UI) is covered.

### M4 — Rule Configuration cache can go stale indefinitely (AD-10; FR-17 "takes effect without restart", SM-1)

- **What's missing:** AD-10 writes through to `rules:current` after the MongoDB append. If the Redis write fails, or Redis is down during a `PUT` and comes back later, the cache keeps the old version with no TTL and no version check. SM-1 sets a known config and then runs UJ-2 right away, so a stale cache makes the Smoke Test flaky.
- **Fix:** on `PUT`, fail the request or delete `rules:current` when the write-through fails, and/or give `rules:current` a short TTL. Add one line to AD-10.

### Low

- **L1 — FR-7 vs AD-7 lock timeout.** FR-7 expects exactly ⌊B/A⌋ successes "and the rest return `422`". AD-7 adds `503` on `lock_timeout` (2 s). This is unlikely at test scale, but the FR-7 test assertion must allow for it, or the spine should note that the timeout is sized so FR-7 never hits it.
- **L2 — NFR-3 vs Spring Security.** `401`/`403` come from security filters, not from `@RestControllerAdvice`. The spine should require an `AuthenticationEntryPoint` and an `AccessDeniedHandler` that emit the same `ProblemDetail` shape in both services.
- **L3 — CLAUDE.md rule 3 / FR-8 "before touching the relational DB".** The spine implies stateless JWT (claims `sub`, `role`) but never says that authentication does no user lookup in PostgreSQL. Make it explicit, because a `UserDetailsService` lookup per request would hit PostgreSQL before Redis.
- **L4 — NFR-5 health checks.** The Actuator convention covers the services. Not stated: health checks for the 4 infrastructure containers, `depends_on: condition: service_healthy`, and whether service health includes the RabbitMQ indicator. If it does, a stopped broker (FR-9 test) marks `payment-api` unhealthy. Mostly story-level; one line on liveness vs dependency indicators would help.
- **L5 — NFR-1 load test.** The location (`load-test/`, k6, committed summary) landed. The profile (50 req/s for 60 s, p95 < 100 ms) and the before/after optimization are story-level. Two architectural notes: the load needs pre-funded accounts and unique keys (a seed dependency), and the `previousTransaction` query in the Fast Path needs an index on `(payer_account_id, created_at)`.
- **L6 — Concurrent duplicate delivery to the worker.** Two deliveries of the same event racing on the dossier insert. The loser should catch the duplicate-key error and fall back to "republish the stored decision" (AD-4). Story-level, but worth one clause.

## Checked and landed (no action)

| Item | Where |
| --- | --- |
| Q2 outbox, FR-9 "rolled back emits no event", broker-down `201` | AD-2 (same txn insert; relay is the only publisher; not from `afterCommit`) |
| Q3 locking + Next steps | AD-7, Deferred |
| Settlement write path (result event) | AD-1, AD-5 |
| FR-14 atomic status + balance; FR-15 exactly-once | AD-5, AD-4, AD-3 |
| FR-13 Previous Transaction definition | AD-6 (read under the payer lock; known pending limitation documented, consistent with the PRD definition) |
| FR-8 key scope, NX, payload hash, status codes | AD-8 (but see M2) |
| FR-16 dossier fields, append-only, config version | AD-4, AD-6, AD-10, MongoDB convention |
| FR-17 versioning, defaults, 403 for holders, timezone | AD-10, AD-11 |
| FR-18 retry/backoff, DLQ per consumer | AD-9 (but see M3) |
| Rule Configuration storage (addendum) | AD-10 |
| NFR-2 OpenAPI / NFR-3 ProblemDetail | Conventions (but see L2) |
| NFR-4 secrets from env | AD-11, Configuration convention |
| NFR-5 seed opt-in (`APP_SEED_ENABLED=false`) | Configuration convention |
| NFR-6 Testcontainers, NFR-7 CI/GHCR | Conventions, Deployment |
| NFR-8 Actuator + transactionId across services | Health + Logging conventions, AD-6 correlation-id |
| FR-10 404-not-403, FR-4 no foreign balances | Story-level (`/accounts/me`, payer-scoped lookup); no spine change needed |
| FR-2 token expiry, FR-1 password rule, NFR-4 adaptive hash, seed contents | Story-level |
| NFR-9/10/11 | Process and README; correctly not architectural |
| Q-D default numbers, DLQ tooling, webhooks, listing/query API | Explicitly deferred |
