---
title: 'Rubric review — Architecture Spine, Payment & Fraud Risk Gateway'
reviewed: _bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md
driver: _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md
date: '2026-11-25'
lens: good-spine checklist
---

# Rubric Review — Architecture Spine

## Verdict

**Revise before epics (small, targeted).** The spine is strong overall: terse, decision-shaped, and it settles the PRD's open questions (Q-B outbox, Q-C pessimistic locking, settlement write path, dossier/settlement consistency, where the rules live). Most ADs have enforceable Rules that actually block their Prevents. Two gaps would let separately built stories diverge or break a PRD guarantee: (1) where the worker gets **Payer History** is never decided, and (2) the queue-ownership rule in AD-9 lets the outbox relay mark events as published when no queue exists to receive them, which breaks FR-9. Add to that a few missing envelope items (shared env-var names, ports, image build) and an unacknowledged stack conflict with `CLAUDE.md`. Each fix is a line or two. Epics can start once they are made.

Context weighting: solo junior dev, 3-week MVP. I did not flag anything that is only "enterprise-grade" polish. Findings are limited to things that change what a story author would build.

## Findings

Severity: **Critical** = breaks a PRD guarantee or lets two units diverge on something structural · **Major** = likely divergence or rework across stories · **Minor** = worth a line, low risk · **Nit**.

### F1 — Critical — Payer History source is undecided (missed divergence point)

- **Where:** AD-1, AD-6, Capability map FR-11/FR-12.
- **Issue:** Unusual Amount and Atypical Time need the Payer History (earlier `COMPLETED` Transactions). The addendum (§A, "History source for rules") lists this explicitly as an Architecture input. AD-1 bars the worker from PostgreSQL, and AD-6 carries only `previousTransaction` in the event. Nothing says where the history comes from. A rules story could read PostgreSQL (violating AD-1), ask payment-api to add history to the event (a contract change), or build a MongoDB projection. Three possible answers, each touching a different unit, is exactly the divergence a spine exists to stop.
- **Fix:** Add a Rule, e.g. to AD-4/AD-10: "Payer History is derived only from `risk_dossiers` where `payerAccountId = X`, `decision = COMPLETED`, and `createdAt < current.createdAt`. It is never read from PostgreSQL or the event. `risk_dossiers` has an index on `(payerAccountId, createdAt)`." This works because AD-1 already makes payment-api apply the decision verbatim, so dossier `COMPLETED` equals settled `COMPLETED`. Add the index to the MongoDB convention row. Note the known side effect: history depends on which dossiers already exist (unordered, AD-3). This is acceptable for the MVP and belongs next to the Impossible Travel limitation.

### F2 — Critical — AD-9 queue ownership can lose events silently (Rule does not achieve FR-9)

- **Where:** AD-9 ("The consumer declares its queue, binding, DLX"), AD-2 (publisher confirms).
- **Issue:** If `fraud-worker` has never started against this broker (fresh `docker compose up` where the worker is slow or crash-looping, or a payment-api Testcontainers test with no worker), `fraud.transaction-created` does not exist. A topic exchange drops unroutable messages, and a publisher confirm still **acks** them unless `mandatory` is set. The relay then sets `published_at`, and the event is gone. This contradicts FR-9 ("With the Fraud Worker stopped … nothing is lost"). The same applies in reverse to `payments.risk-assessed`.
- **Fix:** Replace the ownership sentence with one of these. (a) Both services declare the full topology idempotently from shared constants in `event-contracts`: exchanges, queues, bindings, DLX, and DLQs, with identical arguments. (b) Publishers set `mandatory=true` and treat a returned message as a publish failure, so `published_at` is not set. (c) Load a RabbitMQ `definitions.json` in compose. (a) plus (b) is the most robust. Also move exchange, queue, and routing-key names into `event-contracts` as constants so the two declarations cannot drift.

### F3 — Major — Worker publish in AD-4 has no confirm requirement

- **Where:** AD-4 ("insert the dossier … publish `RiskAssessedEvent`, then ack").
- **Issue:** AD-2 requires publisher confirms for the relay, but AD-4 does not for the worker. If the publish is lost after the insert and the input is acked, the dossier exists, no `RiskAssessedEvent` arrives, and the Transaction stays `PRELIMINARY_APPROVED` forever. Nothing redelivers it, because the message was acked. The Prevents ("a dossier written without a published decision") is not actually prevented.
- **Fix:** Add "publish with publisher confirms (and `mandatory`, see F2) and wait for the confirm before acking. A missing confirm throws, so the retry path republishes the stored decision." Also add "a duplicate-key error on dossier insert is treated as 'dossier exists'". With listener concurrency 2–4 and redelivery, two deliveries can race.

### F4 — Major — Operational envelope: shared config names, ports, image build

- **Where:** Consistency Conventions "Configuration", Structural Seed "Deployment".
- **Issue:** Both services must validate the **same** JWT secret (AD-11), and compose, the Smoke Test, CI, and the README all reference ports and variables. None of these are named. Concrete divergence points:
  - The JWT secret env var name, read by two services (e.g. `APP_JWT_SECRET`), plus `APP_ADMIN_USERNAME` / `APP_ADMIN_PASSWORD`, and which service reads `APP_SEED_ENABLED` (presumably payment-api only).
  - Host ports for payment-api and fraud-worker. The Smoke Test calls both, because the Admin endpoint is on the worker.
  - How compose gets the two images on a fresh clone: `build:` from source, versus pulling the GHCR images that NFR-7 publishes. Also the build method (Dockerfile vs. `spring-boot:build-image`). If CI and compose use different methods, the tagged image is not what the Interviewer runs.
  - Where dev defaults live (`.env.example` committed with `.env` git-ignored, versus defaults inside `application.yml`).
  - Volumes: whether data persists across `docker compose up` runs. SM-1 assumes a fresh clone.
- **Fix:** Add a small "Environment" table: env var → read by → dev default; ports per service; compose uses `build:` with a multi-stage Dockerfile that CI also uses for GHCR; `.env.example` is the only home of dev defaults. Five lines.

### F5 — Major — Stack contradicts CLAUDE.md without recording the override

- **Where:** Stack table, against `CLAUDE.md` "Stack Tecnológica" (Spring Boot 3.x, PostgreSQL 16, MongoDB 7, RabbitMQ 3.x) and the kickoff ("Spring Boot 3").
- **Issue:** The spine picks Boot 4.1, PostgreSQL 18, MongoDB 8.0, RabbitMQ 4.x, and Testcontainers 2.0. Per its own text, Boot 4 brings Spring Security 7 and Jackson 3 (`tools.jackson`), and most tutorials and agent training examples are Boot 3. For a junior with a 3-week timebox, that is schedule risk in exactly the areas the MVP leans on: the security filter chain, JSON contracts, and AMQP config. More importantly, the project's agent instructions still say Boot 3.x, so build agents will get conflicting directives. `k6 latest` is unpinned.
- **Fix:** Pick one and record it as a decision. Either align to `CLAUDE.md` (Boot 3.5.x, PG 16, Mongo 7, RabbitMQ 3.13) or keep Boot 4 and add a single line "Supersedes CLAUDE.md stack versions; CLAUDE.md to be updated", then update CLAUDE.md. Pin k6 to an exact version.

### F6 — Minor — AD-8 in-flight marker TTL of 24 h locks out a crashed request

- **Where:** AD-8 ("in-flight marker is set with `SET NX EX 86400`").
- **Issue:** If the instance dies (or Redis fails on the final write) after `SET NX` and before the result is stored or released, the client gets `409` for 24 h. FR-8's "a `5xx` releases the key" cannot run if the process is gone.
- **Fix:** "In-flight marker TTL is short (e.g. 30 s, configurable). The completed entry is written with a 24 h TTL."

### F7 — Minor — AD-10 write-through cache can stay stale indefinitely

- **Where:** AD-10.
- **Issue:** If the Redis write fails after the MongoDB append on `PUT`, `rules:current` keeps the old version with no TTL. That breaks FR-17 "takes effect without a restart" and the Smoke Test's "set a known Rule Configuration first".
- **Fix:** Either "`PUT` deletes `rules:current` after the MongoDB append (cache-aside), and a failure to delete fails the request", or give `rules:current` a short TTL (e.g. 60 s).

### F8 — Minor — Amount serialization vs. a dependency-free `event-contracts`

- **Where:** AD-6 ("Amounts are decimal strings"), Design Paradigm ("no dependencies").
- **Issue:** If the record field is `BigDecimal` and the module cannot carry Jackson annotations, each service's `ObjectMapper` decides whether it goes out as a number or a string. That is a producer/consumer divergence, which is exactly what AD-6 says it Prevents.
- **Fix:** State one of: "the contract field type is `String`", or "`event-contracts` may depend on `jackson-annotations` only, and amounts use `@JsonFormat(shape = STRING)`".

### F9 — Minor — Outbox payload shape not stated

- **Where:** AD-2, AD-6.
- **Issue:** The relay story and the create-Transaction story meet at `outbox_event`. The spine does not say whether the row stores the serialized event JSON (needed, because `previousTransaction` is read at creation time under the lock) or whether the relay rebuilds the event.
- **Fix:** "`outbox_event.payload` holds the fully serialized event at insert time. The relay publishes it verbatim and never re-reads domain tables."

### F10 — Minor — Error `code` values unconstrained across two services

- **Where:** Conventions "Errors".
- **Issue:** Two `@RestControllerAdvice` classes will invent codes independently. The Smoke Test or the README may assert on them.
- **Fix:** Add "`code` is UPPER_SNAKE_CASE, and the catalog lives in each service's `common/ErrorCode` enum". The actual values stay in the stories.

### F11 — Minor — Stateless retry blocks listener threads (FR-18 "does not block")

- **Where:** AD-9.
- **Issue:** Stateless retry with 5 attempts and 1 s/2 s/4 s/8 s backoff holds a consumer thread for about 15 s or more per poison message. With concurrency 2, two poison messages stall the queue. FR-18 says a poison message "does not block the processing of other events". The spine defers broker-side TTL retry, which is fine, but the residual risk is not acknowledged.
- **Fix:** Either list "poison messages delay (not block) other events by up to the total backoff, with concurrency ≥ 2" under the Known limitation, or raise the minimum concurrency above the expected poison rate. One line.

### F12 — Nit — Mermaid robustness and fidelity

- Every diagram is valid Mermaid as written (flowchart with subgraphs, sequenceDiagram, erDiagram with two named relationships between the same pair). For portability across renderers, prefer `subgraph PA["payment-api"]` and link `PA --> EC` rather than relying on hyphenated subgraph ids as edge endpoints.
- The sequence diagram skips the relay's read of `outbox_event` (it shows `A->>MQ` directly). Adding `A->>PG: relay reads outbox (SKIP LOCKED)` would make AD-2 visible.
- The ER diagram has no `RISK_DOSSIER`. That is fine, because it lives in MongoDB, but a note helps.

## Checklist Scorecard

| Criterion | Result | Notes |
| --- | --- | --- |
| Fixes the real divergence points, misses none | **Partial** | Strong on ownership, contracts, locking, idempotency, settlement, and REST paths. Misses Payer History source (F1), shared topology constants (F2), shared env-var names and ports (F4), outbox payload shape (F9), and amount wire type (F8). |
| Every AD Rule enforceable and prevents its Prevents | **Mostly** | AD-1, 3, 5, 6, 7, 8, 11, and 12 are good and testable. AD-9 fails its FR-9 dependency (F2). AD-4 lacks a confirm, so its Prevents is not met (F3). AD-10 has a stale-cache hole (F7). AD-8 has a TTL edge (F6). |
| Nothing under Deferred lets two units diverge | **Pass** | Every Deferred item is either single-unit (rule numbers, outbox cleanup) or out of scope. "Known limitation" is not a deferral, but it is fine to keep there. |
| Decisions, not rationale; terse | **Pass** | Very little rationale prose. Small trims: the "Adapt Boot 3 examples accordingly" guidance and "They are configurable data, not structure" under Deferred. Neither is harmful. |
| Mermaid valid and conveys structure | **Pass** | See F12 nits. |
| Every owned dimension decided / deferred / open | **Partial** | Deployment (local compose only) and CI/CD (Actions, GHCR on tags) are decided. Config/secrets are only half-decided (F4). Operations: health and the DLQ runbook are covered. Metrics are deferred. Volumes and ports are missing (F4). The stack has an unrecorded conflict (F5). No Open Questions section exists. Either add one or confirm there are none. |
| Nothing over-specified | **Mostly** | Tunables are fixed as defaults: relay at 500 ms, retry 5/1 s/×2/30 s, concurrency 2–4, `lock_timeout` 2 s. Each is marked configurable, which is acceptable, but they could move to a single "Defaults" line or into the stories. The `@Idempotent` annotation name and the exact SQL in AD-5 are borderline but justified, since they *are* the invariant. Listing every REST path is fine, because the Smoke Test depends on it. |

## What Is Good (keep)

- AD-5's conditional `UPDATE … WHERE status = 'PRELIMINARY_APPROVED'` plus "one account per DB transaction" in AD-7 rules out double settlement and deadlocks, and both are testable.
- Reading `previousTransaction` under the Payer lock and shipping it in the event (AD-6/AD-7) cleanly removes the ordering dependency for Impossible Travel.
- The ownership tables (units, Redis prefixes) and the Capability → Architecture map give story authors unambiguous homes.
- The Deferred list is honest and traces back to the PRD §7.2 and README "Next steps".
