---
title: Adversarial review — Architecture Spine, Payment & Fraud Risk Gateway
target: _bmad-output/planning-artifacts/architecture-payment-risk-gateway/architecture-payment-risk-gateway.md
context: _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md (+ addendum.md)
lens: story pairs that obey every AD literally yet build incompatibly; correctness of the concurrency / exactly-once design
date: 2026-11-25
verdict: NOT READY — 3 critical, 8 high, 9 medium holes. The overall shape (outbox, insert-only dossier, conditional transition, one-account-per-tx) is sound; the holes are at the seams the ADs leave open.
---

# Adversarial review — Architecture Spine

## Verdict

**Not ready for Epics & Stories.** The spine picks the right mechanisms, but it leaves several seams where two stories can each obey every AD to the letter and still produce a system that loses events, double-executes a write, or evaluates rules against data nobody agreed on. Three of those are critical:

1. **Payer History has no source.** Two rules depend on it, AD-3 forbids the obvious answer, and the event does not carry it.
2. **Unroutable publishes are confirmed by RabbitMQ.** Under AD-2 and AD-9 as written, a fresh stack silently loses events. This breaks FR-9.
3. **The worker's publish of `RiskAssessedEvent` has no delivery guarantee.** The worker also has no outbox, so a dropped decision leaves a Transaction pending forever, with no DLQ entry.

Each finding below gives the divergent pair, why both sides comply with the spine, the consequence, and a proposed AD rule in one or two lines.

Severity scale: **Critical**: loses money, events, or a PRD guarantee. **High**: two stories will very likely diverge and the integration breaks or misbehaves. **Medium**: divergence is plausible and causes a wrong or flaky edge behavior.

---

## Critical

### C-1. Payer History: no source, and AD-3 contradicts the only workable one

- **Pair:** *Unusual Amount / Atypical Time rule story* vs *TransactionCreatedEvent / outbox story* (and the *dossier story*).
- **Divergence:** FR-11 and FR-12 need the Payer History, meaning the Payer's earlier `COMPLETED` Transactions. AD-1 bars the worker from PostgreSQL. AD-3 says "data a rule needs from an earlier Transaction travels in the event (AD-6)", but the AD-6 contract carries only `previousTransaction`. The addendum explicitly asked Architecture to decide the history source (addendum line 11), and the spine never does. This leaves two equally compliant builds:
  - Rule story A queries `risk_dossiers` for the Payer's earlier `COMPLETED` dossiers. That is a worker-side projection, and it depends on having seen earlier events, which AD-3 forbids ("a consumer never assumes it saw an earlier event").
  - Rule story B reads AD-3 literally and expects the history inside the event. The outbox story then adds `payerHistory[]` (amounts plus timestamps) to the payload, or it does not, because AD-6 v1 is frozen.
- **Further divergence even if dossiers are chosen:**
  - What "earlier" means: `createdAt < current.createdAt` or insertion order. With unordered delivery (AD-3) these give different results.
  - What "COMPLETED" means: the dossier's `decision` is not the settled status. A `COMPLETED` dossier whose settlement sits in `payments.risk-assessed.dlq` is still pending, and the PRD says pending Transactions never count.
  - Field types: `amount` as a string (copied from the event) or as `Decimal128`; `createdAt` as `Date` at millisecond precision or as a string.
  - The index needed for the query.
- **Consequence:** the rules cannot be built until someone makes an architectural decision mid-story, and whichever story makes it breaks the other's assumptions.
- **Proposed rule (new AD-13):** *Payer History is a worker-side projection: `risk_dossiers` where `payerAccountId = :payer`, `decision = COMPLETED`, `createdAt < event.createdAt`, `_id ≠ transactionId`, most recent M, served by the index `{payerAccountId:1, decision:1, createdAt:-1}`. Dossiers store `amount` as `Decimal128` and `createdAt` as `Date`. AD-3's clause becomes "data a rule needs from PostgreSQL travels in the event". The resulting history is best-effort and order-dependent, and the dossier records the ids of the history entries it used. The two deviations from the PRD (decided-but-unsettled counts as history; late arrivals are missed) are documented as known limitations.*

### C-2. Unroutable publishes are acked: a fresh stack loses events (FR-9)

- **Pair:** *Outbox relay story* (AD-2: publish with confirms, then set `published_at`) vs *Worker consumer story* (AD-9: the consumer declares its queue and binding).
- **Divergence:** RabbitMQ sends a positive publisher confirm for a message that matched no queue. If `payment-api` starts before the worker has ever run, as on a fresh clone, in CI, or in the FR-9 scenario "with the Fraud Worker stopped", `fraud.transaction-created` does not exist yet. The relay publishes, gets an ack, sets `published_at`, and the event is gone for good. The same applies to `risk.assessed` if the worker publishes before `payment-api` has declared `payments.risk-assessed`. A further break: if the consumer declares its binding before the publisher has declared the exchange, the declaration fails with `NOT_FOUND`, and the startup order in Docker Compose decides which happens.
- **Consequence:** FR-9 ("nothing is lost") and SM-1 (Smoke Test on a fresh clone) fail in a way that depends on timing.
- **Proposed rule (tighten AD-9):** *Every publisher uses `mandatory=true` and treats a `ReturnedMessage` as a failed publish: no `published_at`, retry next tick. Both services declare the full topology (exchanges, queues, bindings, DLX, DLQs) with identical arguments from one `Topology` constant set in `event-contracts`.* An acceptable alternative is to load RabbitMQ `definitions.json` at broker start.

### C-3. The worker's `RiskAssessedEvent` publish has no delivery guarantee

- **Pair:** *Worker analysis story* (AD-4: insert dossier, publish, ack) vs *Settlement story* (expects every dossier to produce exactly one settlement).
- **Divergence:** AD-2 requires publisher confirms only for the relay. A worker story can call `rabbitTemplate.convertAndSend` (fire-and-forget, no confirm, no `mandatory`), return, and let the listener auto-ack. If the broker drops the message (unroutable, see C-2, or a connection blip before the write is flushed), the dossier exists and the source message has been acked. Nothing will ever redeliver it, and AD-4's "republish on redelivery" never fires. The Transaction stays `PRELIMINARY_APPROVED` forever, and it is not in any DLQ, so FR-18's manual replay cannot find it.
- **Proposed rule (tighten AD-4):** *The worker publishes `RiskAssessedEvent` with publisher confirms and `mandatory=true`, and waits for the confirm (timeout configurable) before the listener returns. A nack, a return, or a timeout throws, so AD-9 retry and DLQ apply, and the redelivery republishes from the dossier.*

---

## High

### H-1. Concurrent duplicate deliveries: Mongo insert race, and what the loser does

- **Pair:** *Worker analysis story* vs *Resilience/retry story*.
- **Divergence:** The relay can double-publish (crash between confirm and `published_at`). With listener concurrency 2–4, both copies can be processed at the same time. AD-4 is check-then-act: both see no dossier and both evaluate. They may even get different results if a `PUT` lands in between or the history changed. One `insert` wins, and the other gets `DuplicateKeyException`. The spine does not say what the loser does:
  - (a) Throw. This goes through 5 retries with backoff, and each retry republishes the winner's decision (a needless delay; acceptable).
  - (b) Classify it as fatal, sending it to the DLQ. This is a false poison message.
  - (c) Publish its own freshly computed decision. This violates "a dossier written without a published decision" in reverse: the decision published differs from the dossier.
- **Proposed rule (tighten AD-4):** *The decision is published only from the persisted dossier. On `DuplicateKeyException`, the worker reads the existing dossier and republishes it in the same attempt. A computed result that was not persisted is never published.*

### H-2. Republish must be byte-identical; the dossier does not store the event

- **Pair:** *Dossier story* vs *Worker republish path* vs *Settlement story*.
- **Divergence:** AD-4 stores only the `eventId` and the "decision". On a republish, one story rebuilds `RiskAssessedEvent` from the dossier with `occurredAt = now()`. Another re-reads `fraudThreshold` and `ruleConfigVersion` from the current config. A third stores the full JSON. A settlement or audit story that logs or compares these fields sees different values for the same `eventId`.
- **Proposed rule:** *The dossier embeds the exact `RiskAssessedEvent` it published (field `resultEvent`). A republish sends that payload unchanged, with the same AMQP `message-id` and `correlation-id`.*

### H-3. Outbox payload: what is stored, and who serializes it

- **Pair:** *Transaction creation story* (inserts the outbox row) vs *Outbox relay story* (publishes it).
- **Divergence:** AD-2 does not say what an `outbox_event` row contains.
  - Creation story A stores a full serialized `TransactionCreatedEvent` (`jsonb`).
  - Creation story B stores `aggregate_id` plus `event_type`, and the relay rebuilds the event from the `transaction` row at publish time. By then, `previousTransaction` cannot be recomputed as of the moment of creation (it was read under the Payer lock), and `occurredAt` drifts.
  - Even with a stored JSON payload, `jsonb` reorders keys and normalizes numbers, so a payload of `80.00` written as a JSON number comes back as `80.0`/`80`. Story A also might write it with the JPA mapper and the relay might re-serialize it with a different mapper.
  - Spring AMQP's `JacksonJsonMessageConverter` adds a `__TypeId__` header with the producer's class name. If the worker's converter is configured to trust it, mapping to its own type breaks.
- **Proposed rule (tighten AD-2/AD-6):** *The outbox row stores `payload` as `text` holding the serialized contract record (serialized once, at insert, by the shared contract mapper), plus `routing_key`. The relay sends those bytes verbatim with `content-type: application/json` and no `__TypeId__`. Consumers bind by listener parameter type.*

### H-4. `event-contracts` has "no dependencies", so the wire format is left to each service's ObjectMapper

- **Pair:** *Payment API serializer* vs *Worker deserializer/serializer*.
- **Divergence:** AD-6 requires amounts as decimal strings and timestamps as ISO-8601. Without `jackson-annotations` on the records (forbidden by "no dependencies"), each service has to configure Jackson 3 itself. One service sets `BigDecimal` as a string, the other does not. One uses Boot's auto-configured `JsonMapper` for AMQP, the other a `new` converter whose defaults differ for unknown properties and dates. "Consumers ignore unknown fields" then holds in only one service.
- **Proposed rule:** *`event-contracts` may depend on `jackson-annotations` only. Amount fields are `BigDecimal` with `@JsonFormat(shape = STRING)`, and the module exports one `ContractJson.mapper()` (unknown properties ignored, ISO instants, `BigDecimal` written plain) that both services use for AMQP and for the outbox.* Alternatively, type amounts as `String` in the records and convert at the edges.

### H-5. Idempotency interceptor placement vs `@Transactional`, and post-commit 5xx

- **Pair:** *Idempotency component story* vs *Deposit story* / *Transaction creation story*.
- **Divergence:** AD-8 says "one annotation and one interceptor" but not the layer.
  - **Inside the transaction:** an AOP aspect on a `@Transactional` service method, with the wrong `@Order`, stores `201` in Redis before the commit. If the commit then fails, for example on the `CHECK (balance >= 0)` constraint or a serialization error, the stored replay says `201` for a write that never happened.
  - **Around the controller, without the advice's output:** an aspect on the controller method sees an exception, not a status code. It has to re-map exceptions (`InsufficientBalance` → `422`) separately from `@RestControllerAdvice`, which gives two mapping tables that will drift. A `HandlerInterceptor` sees the status but cannot read the body without a `ContentCachingResponseWrapper`.
  - **5xx after commit:** "A 5xx releases the key" (FR-8) becomes a double debit whenever the 5xx happens after the commit, for example when response rendering or the Redis finalize call fails. The client retries, the key is free, and the write executes again.
- **Proposed rule (tighten AD-8):** *Idempotency is a servlet `Filter`, ordered after Spring Security, that wraps the response in `ContentCachingResponseWrapper` and stores the final status, body, and `Location`/`Content-Type` headers after `@RestControllerAdvice` has rendered them. `@Idempotent` goes on controller methods only. The key is released only when the service signals a rollback (exception thrown before commit). A failure after commit stores a `500` replay entry and is logged at ERROR; it never releases the key.*

### H-6. Replays lose the `Location` header; deposit and transaction share one key namespace

- **Pair:** *Idempotency story* vs *Transaction creation story* (FR-6 requires `Location`) and vs the *Deposit story*.
- **Divergence:**
  - AD-8 stores "status code and response body" only, so a replayed `201` has no `Location` header, which violates FR-6 on replay. The Smoke Test's idempotent-retry check may assert it.
  - `idem:{userId}:{key}` is shared across `/accounts/me/deposits` and `/transactions`. Reusing a key across the two endpoints returns `422` (hash mismatch) in one build, or, if one story hashes only selected fields, replays a Deposit response on the Transaction endpoint.
- **Proposed rule:** *The key is `idem:{userId}:{METHOD}:{route-template}:{Idempotency-Key}`. The fingerprint is SHA-256 of the canonical JSON of the validated DTO, not of the raw bytes. The stored entry includes `Location` and `Content-Type`.*

### H-7. In-flight marker TTL is 24 h, so a crash leaves the key returning `409` for a day; release is not owner-checked

- **Pair:** *Idempotency story* vs *Resilience/ops expectations* (and the Smoke Test's retry case).
- **Divergence:** AD-8 sets the in-flight marker with `EX 86400`. If the JVM dies mid-request, the key answers `409 in flight` for 24 h. FR-8's `409` means "still in flight", which is no longer true. Separately, a plain `DEL` on release can delete a marker another request legitimately set, for example after expiry and re-acquisition.
- **Proposed rule:** *The in-flight marker carries a random owner token and a short TTL (default 30 s, greater than `lock_timeout` plus the request budget). Finalize replaces it with the 24 h result entry, and release deletes it, both through a Lua compare-and-set on the token.*

### H-8. Dead-letter routing is under-specified: dead-lettered messages can be dropped

- **Pair:** *Worker consumer topology story* vs *API settlement consumer topology story* (the same pattern, built twice).
- **Divergence:** AD-9 says "the consumer declares DLX and `<queue>.dlq`" but not the DLX type or the dead-letter routing key. `RejectAndDontRequeueRecoverer` dead-letters a message with its **original** routing key (`transaction.created`). A story that declares a direct DLX with `<queue>.dlq` bound by queue name, and no `x-dead-letter-routing-key`, has dead-lettered messages dropped as unroutable. That happens silently, and FR-18 is lost. The other story, using a fanout DLX, works. Both obey AD-9.
- **Proposed rule:** *The DLX is the default exchange (`""`), with `x-dead-letter-exchange=""` and `x-dead-letter-routing-key=<queue>.dlq` on every main queue. Integration tests assert that a poison message lands in the DLQ.*

---

## Medium

### M-1. Settlement: unknown `transactionId` and contradictory redelivery

- **Pair:** *Settlement story* vs *Resilience story* vs *Smoke/manual QA*.
- **Divergence:** Under AD-5, "0 rows affected → ack and do nothing" covers three different cases with one behavior:
  1. Already settled with the same decision (a legitimate duplicate).
  2. Already settled with a **different** decision. This should be impossible, and it means H-1 or H-2 was violated.
  3. No such Transaction at all: a test fixture, a DB reset, or a wrong environment.

  One story acks all three silently. Another throws on case 3 and sends it through 5 retries to the DLQ. The spine allows both. Cases 2 and 3 are integrity signals that disappear without trace.
- **Proposed rule (tighten AD-5):** *On 0 rows, re-read the row: absent → log ERROR and reject without requeue (straight to the DLQ, no retry); settled with a different status → log ERROR `SETTLEMENT_CONFLICT` and ack; same status → ack at DEBUG. An unknown `decision` value → DLQ.*

### M-2. `lock_timeout`: how it is set, what exception results, and retry vs `503`

- **Pair:** *Transaction creation / Deposit story* (`503` and release the key) vs *Settlement story* (the AMQP retry path).
- **Divergence:**
  - **How it is set:** a JPA hint (`jakarta.persistence.lock.timeout`, which Hibernate on PostgreSQL emulates or ignores depending on the version), Hikari `connection-init-sql: SET lock_timeout`, or `SET LOCAL` per transaction. Only the session-level option also covers settlement's step-1 `UPDATE` waiting on a concurrently redelivered settlement.
  - **What surfaces:** `CannotAcquireLockException` vs `PessimisticLockingFailureException` vs `JpaSystemException`. The advice maps one of them to `503`, and the others leak as `500`. The idempotency filter releases on any 5xx, so this stays safe, but the response code is wrong.
  - **Retry:** the Fast Path must not retry internally (that would break the latency target). Settlement must retry, and with only 5 attempts over about 31 s, a hot payee account under load can push a legitimate settlement into the DLQ.
- **Proposed rule (tighten AD-7):** *`lock_timeout` is set per connection through Hikari `connection-init-sql`. SQLState `55P03` is translated in one place to `LockTimeoutException`. The REST advice maps it to `503 LOCK_TIMEOUT`, and listeners classify it as retriable. Fast Path services never retry.*

### M-3. Retriable vs fatal classification is undefined

- **Pair:** *Worker consumer* vs *API consumer*.
- **Divergence:** Stateless retry retries everything by default, including deserialization failures, `schemaVersion` mismatches, and validation errors. One consumer burns 31 s on a poison message, holding one of only 2–4 listener threads. The other wraps such errors in `AmqpRejectAndDontRequeueException`. FR-18's "a poison message does not block" is met only partly by the first.
- **Proposed rule (tighten AD-9):** *Both consumers share one retry policy that marks `MessageConversionException`, `UnsupportedSchemaVersionException`, `ConstraintViolationException`, and `AmqpRejectAndDontRequeueException` as non-retriable (sent to the DLQ at once). Everything else gets the 5-attempt backoff.*

### M-4. Rule Configuration `PUT`: Redis write-through failure, version races, stale cache

- **Pair:** *Rule config story* vs *Analysis story* (reads `rules:current`).
- **Divergence:**
  - **Redis `SET` fails after the Mongo insert:**
    - Story A returns `500`. The admin retries, which creates a duplicate version.
    - Story B returns `200` and leaves `rules:current` at the old version with no TTL. Every analysis then uses the stale config indefinitely, which violates FR-17 ("takes effect without a restart").
  - **Two concurrent `PUT`s:** both compute `max(version)+1`, which gives duplicate versions. Without a unique index nothing stops it. Write-through can also land out of order, leaving Redis on v4 while v5 is the latest.
  - **Startup seeding:** a seeding race when more than one worker starts.
- **Proposed rule (tighten AD-10):** *`rule_configurations.version` has a unique index; insert retries on duplicate. After the insert, the worker does `DEL rules:current` (not `SET`), so the next read repopulates from Mongo's latest. A cache failure is logged and the `PUT` still returns `200` with the new version. `rules:current` has a TTL (default 60 s) as a backstop.*

### M-5. `previousTransaction` misses quick-succession pairs: the `createdAt` timing is unspecified

- **Pair:** *Transaction creation story* (reads `previousTransaction`) vs *Impossible Travel rule story* (FR-13, quick succession).
- **Divergence:** AD-6 says `previousTransaction` is read while the Payer account is locked, but not when `createdAt` is assigned. If the DTO-to-entity mapping sets `createdAt = Instant.now()` before the lock wait, then for two concurrent requests T1 and T2 from the same Payer, T2 can get an earlier `createdAt` than T1 but commit after it. T2's query (`created_at < T2.created_at`) does not see T1, and T1 did not see T2 (uncommitted). The São Paulo/Berlin pair fired in the same second escapes Impossible Travel, which is exactly the attack the "pending counts" clause targets. Ties on `created_at` also make "most recent" nondeterministic.
- **Proposed rule:** *`Transaction.createdAt` is assigned after the Payer lock is acquired. `previousTransaction` is the latest committed Payer Transaction ordered by `(created_at DESC, id DESC)`, excluding self and `FRAUD_ALERT`, served by the index `(payer_account_id, created_at DESC)`.*

### M-6. Cross-feature ownership inside `payment-api`: Transaction and Account each have two writers

- **Pair:** *Settlement story* (`payment-api/settlement`) vs *Transaction story* (`payment-api/transaction`) vs *Account story* (`payment-api/account`).
- **Divergence:** Package-by-feature plus "services call repositories" leaves open whether `settlement` may use `TransactionRepository` and `AccountRepository` directly. Each story could then grow its own JPA entity, JPQL bulk `UPDATE`, or `balance = balance + :x` native query, which bypasses `Account.credit()` (AD-7's domain method) and leaves stale persistence-context state after a bulk update. Separately, if the transaction story calls an `AccountService.debit()` annotated `@Transactional(propagation = REQUIRES_NEW)`, the debit commits separately from the outbox insert, which silently breaks AD-2's atomicity while every AD still reads as satisfied.
- **Proposed rule (new, under AD-12):** *Each entity has one owning feature package that holds its entity class, repository, and Flyway table. Other features call that feature's service, never its repository. Money paths use only `Propagation.REQUIRED`, and `REQUIRES_NEW` is forbidden in `payment-api`. The conditional status transition is a single owner method, `TransactionService.settle(id, decision)`.*

### M-7. The JWT filter may hit PostgreSQL before the idempotency check

- **Pair:** *Auth story* vs *Idempotency story* (FR-8, CLAUDE.md rule 3: "checked in Redis before hitting the relational database").
- **Divergence:** The typical Spring Security JWT pattern loads `UserDetails` from the database on every request. An auth story that does this obeys AD-11 and breaks FR-8's ordering. It also slows the Fast Path (NFR-1).
- **Proposed rule (tighten AD-11):** *Resource-server authentication builds the principal from JWT claims only (`sub`, `role`), with no database lookup on any authenticated request. Account resolution happens inside the service, after idempotency.*

### M-8. Flyway version collisions across parallel story branches

- **Pair:** any two `payment-api` stories built on separate branches (NFR-10 mandates one branch per story), for example *Deposit* and *Outbox*.
- **Divergence:** Both add `V3__...sql`. The second merge fails validation, or worse, gets renumbered after it has already been applied in someone's local database.
- **Proposed rule (Consistency Conventions):** *Flyway files are named `V<yyyyMMddHHmm>__<story-key>_<desc>.sql`. A migration is never edited after it has been merged.*

### M-9. Relay transaction scope, partial confirms, and publish timeout

- **Pair:** *Outbox relay story* vs *Creation story* (latency) and the *broker-down scenario* (FR-9).
- **Divergence:**
  - **Long transaction:** with `FOR UPDATE SKIP LOCKED`, the row locks live for the whole service transaction, which then spans network publishes. With the broker down and no confirm timeout, the scheduler thread blocks indefinitely while holding the transaction and its connection, and the creation path competes for the same Hikari pool.
  - **Partial batch confirms:** one story marks the whole batch published once the last confirm arrives. Another marks rows one by one. If row 3 of 10 is nacked, the first build either marks it published (losing it) or republishes 10.
- **Proposed rule (tighten AD-2):** *The relay waits for each confirm with a bounded timeout (default 5 s) and sets `published_at` only on rows individually confirmed (and not returned, see C-2). The batch size is bounded (default 100). A broker failure ends the tick without exceptions escaping the scheduler.*

---

## Checked and found sound (no action)

- **Lock ordering and deadlocks:**
  - Creation locks the Payer account and then inserts. It never locks existing `transaction` rows.
  - Settlement locks one `transaction` row and then one account.
  - A Deposit locks one account.

  No cycle is possible, so AD-7's one-account rule does its job.
- **AD-5's conditional `UPDATE`** gives exactly-once settlement against any number of redeliveries, provided the decision is stable, which is what H-1 and H-2 secure.
- **Settlement takes the amount from the PostgreSQL row**, not from the event, so `RiskAssessedEvent` correctly omits `amount`.
- **Mongo insert-only `_id = transactionId`** is the right dedup primitive. Only the loser's behavior (H-1) was missing.

## Not flagged (story-level, cannot cause divergence)

Default rule numbers (deferred, Q-D), DTO field names of REST responses, Swagger grouping, k6 script shape, and README structure.
