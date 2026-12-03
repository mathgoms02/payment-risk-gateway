---
name: 'Payment & Fraud Risk Gateway'
type: architecture-spine
purpose: build-substrate
altitude: initiative
paradigm: 'Two event-driven services with service-owned data; layered, package-by-feature inside each'
scope: 'Payment API + Fraud Worker MVP (PRD FR-1..FR-18, NFR-1..NFR-11)'
status: final
created: '2026-11-25'
updated: '2026-11-25'
binds: [FR-1, FR-2, FR-3, FR-4, FR-5, FR-6, FR-7, FR-8, FR-9, FR-10, FR-11, FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, NFR-1, NFR-2, NFR-3, NFR-4, NFR-5, NFR-6, NFR-7, NFR-8, NFR-9, NFR-10, NFR-11]
sources:
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/prd.md
  - _bmad-output/planning-artifacts/prds/prd-payment-risk-gateway-2026-11-25/addendum.md
  - docs/kickoff.md
  - CLAUDE.md
---

# Architecture Spine — Payment & Fraud Risk Gateway

## Design Paradigm

Two deployable services that talk **only through RabbitMQ events**, each the sole owner of its data. Inside each service: **layered, package-by-feature** (`<feature>/` holds its controller, service, domain, repository). JPA entities are the domain model and carry behavior (e.g. `Account.debit()`).

| Unit | Owns | Never touches |
| --- | --- | --- |
| `payment-api` | PostgreSQL (users, accounts, transactions, deposits, outbox), Redis `idem:*`, JWT issuing | MongoDB, Redis `rules:*` |
| `fraud-worker` | MongoDB (risk dossiers, rule configurations), Redis `rules:*` | PostgreSQL, Redis `idem:*` |
| `event-contracts` | Event records, messaging topology constants | Everything except `jackson-annotations` |

```mermaid
flowchart LR
  subgraph payment-api
    C1[Controller / Listener / Relay] --> S1[Service]
    S1 --> D1[Domain entity]
    S1 --> R1[Repository]
  end
  subgraph fraud-worker
    C2[Controller / Listener] --> S2[Service]
    S2 --> D2[Domain / Rules]
    S2 --> R2[Repository]
  end
  payment-api --> EC[event-contracts]
  fraud-worker --> EC
```

Arrows are the only allowed dependency directions. The two services never depend on each other.

## Invariants & Rules

### AD-1 — Service-owned data; settlement goes through an event

- **Binds:** FR-9, FR-14, FR-15, FR-16, `payment-api`, `fraud-worker`
- **Prevents:** two writers of balances and two copies of lock logic (a distributed monolith).
- **Rule:** `payment-api` is the only writer of PostgreSQL. `fraud-worker` never connects to PostgreSQL. The worker publishes a `RiskAssessedEvent`; `payment-api` consumes it and applies the settlement. `payment-api` applies the worker's `decision` verbatim and never re-evaluates risk. PostgreSQL is authoritative for Transaction Status. A dossier's decision may not be applied yet while its `RiskAssessedEvent` sits in a DLQ.

### AD-2 — Transactional outbox for every event `payment-api` emits

- **Binds:** FR-9, NFR-1, `payment-api`
- **Prevents:** a committed Transaction without an event, or an event for a rolled-back Transaction.
- **Rule:** Each `TransactionCreatedEvent` is serialized once and inserted into `outbox_event.payload` (`jsonb`) in the same PostgreSQL transaction as the debit and the Transaction insert, and in the same transaction context: never through `REQUIRES_NEW`. A `@Scheduled` relay (default interval 500 ms, configurable) is the **only** publisher. It reads batches with `SELECT … FOR UPDATE SKIP LOCKED`, sends `payload` verbatim, and sets `published_at` only for messages that were confirmed and not returned (AD-9). Rows are never deleted by the relay. Nothing publishes from the request thread or from `afterCommit`.

### AD-3 — At-least-once, unordered delivery; idempotent consumers

- **Binds:** FR-9, FR-15, all consumers
- **Prevents:** a consumer that is correct only with exactly-once or in-order delivery.
- **Rule:** Every consumer is idempotent by `transactionId`. Correctness never depends on arrival order. Data the worker needs that only PostgreSQL holds travels in the event (AD-6). The worker's own history comes from its dossiers (AD-13).

### AD-4 — The Risk Dossier is the worker's source of truth

- **Binds:** FR-15, FR-16, `fraud-worker`
- **Prevents:** double evaluation with a different result, and a dossier whose decision is never delivered.
- **Rule:** On each `TransactionCreatedEvent`: if a dossier with `_id = transactionId` exists, republish its stored `resultEvent`. Otherwise evaluate, then **insert** the dossier with the complete `RiskAssessedEvent` embedded as `resultEvent`, and publish that stored event. On `DuplicateKeyException`, read the existing dossier and republish its `resultEvent`. A `resultEvent` is always sent unchanged; it is never rebuilt. The publish uses confirms and `mandatory=true`. The message is acked only after a positive confirm. A nack, return, or timeout throws, so retry and the DLQ apply. Dossiers are insert-only and never updated.

### AD-5 — Exactly-once settlement by conditional transition

- **Binds:** FR-14, FR-15, `payment-api`
- **Prevents:** double credit or double Reversal on redelivery.
- **Rule:** Settlement runs in one PostgreSQL transaction, in this order: (1) `UPDATE transaction SET status = :decision … WHERE id = :id AND status = 'PRELIMINARY_APPROVED'`; (2) only if 1 row was affected, lock the one account and apply the credit (`COMPLETED` → Payee) or the Reversal (`FRAUD_ALERT` → Payer). If 0 rows were affected and the Transaction exists, ack and do nothing. If the `transactionId` is unknown, throw: retry, then DLQ.

### AD-6 — Event contracts v1

- **Binds:** FR-9, FR-11..FR-14, FR-16, NFR-8, `event-contracts`
- **Prevents:** producer and consumer disagreeing on shape, units, or time semantics.
- **Rule:** Contracts are Java records in `event-contracts`, which both services compile against. JSON goes on the wire through Spring AMQP `JacksonJsonMessageConverter` (Jackson 3). Amounts are `BigDecimal` serialized as decimal strings with 2 places (`@JsonFormat(shape = STRING)`). All timestamps are UTC ISO-8601 `Instant`. Evolution is additive within a `schemaVersion`, consumers ignore unknown fields, and a breaking change bumps `schemaVersion`. The AMQP `message-id` is `eventId` and the AMQP `correlation-id` is `transactionId`.

`TransactionCreatedEvent` (exchange `payments.events`, routing key `transaction.created`):

```json
{
  "eventId": "uuid (= outbox row id)",
  "eventType": "TransactionCreated",
  "schemaVersion": 1,
  "occurredAt": "instant",
  "transactionId": "uuid",
  "payerAccountId": "uuid",
  "payeeAccountId": "uuid",
  "amount": "80.00",
  "currency": "BRL",
  "coordinates": { "latitude": -23.5505, "longitude": -46.6333 },
  "createdAt": "instant",
  "previousTransaction": { "transactionId": "uuid", "coordinates": { "latitude": 0, "longitude": 0 }, "createdAt": "instant" }
}
```

`previousTransaction` is `null` when none exists. It is read in the creation transaction **after** the Payer account lock is acquired, and `createdAt` is assigned after the lock too (AD-7). Definition (PRD): the most recent earlier Transaction of the Payer that is not `FRAUD_ALERT`, pending Transactions included.

`RiskAssessedEvent` (exchange `risk.events`, routing key `risk.assessed`):

```json
{
  "eventId": "uuid",
  "eventType": "RiskAssessed",
  "schemaVersion": 1,
  "occurredAt": "instant",
  "transactionId": "uuid",
  "decision": "COMPLETED | FRAUD_ALERT",
  "riskScore": 40,
  "fraudThreshold": 70,
  "ruleConfigVersion": 3
}
```

### AD-7 — Pessimistic locking; one account per database transaction

- **Binds:** FR-5, FR-6, FR-7, FR-14, `payment-api`
- **Prevents:** a negative Balance, lost updates, and deadlocks.
- **Rule:** Every Balance change loads the account through one repository method annotated `@Lock(PESSIMISTIC_WRITE)` with the hint `jakarta.persistence.lock.timeout=2000`, and mutates it through a domain method. Every PostgreSQL transaction mutates **exactly one** account row: creation debits the Payer only, `COMPLETED` credits the Payee only, `FRAUD_ALERT` reverses to the Payer only, and a Deposit credits its own account. `account.balance` has `CHECK (balance >= 0)`. A lock timeout maps to `503` with code `LOCK_TIMEOUT`, and an integration test proves the timeout fires. Optimistic locking is not used.

### AD-8 — One idempotency filter for every critical write

- **Binds:** FR-5, FR-6, FR-8, `payment-api`
- **Prevents:** Deposit and Transaction handling idempotency differently, a write reaching PostgreSQL before the Redis check, a replay that differs from the original response, and a double debit after a commit.
- **Rule:** One servlet `Filter`, ordered after Spring Security, applies to `POST /accounts/me/deposits` and `POST /transactions` and is never re-implemented per endpoint. The key is `idem:{userId}:{method}:{route}:{Idempotency-Key}`. The filter claims the key with `SET NX` holding an owner token, with a 30 s TTL. After the response has been rendered, including by the error advice, it stores the status, body, `Location`, `Content-Type`, and the SHA-256 of the request body, with a 24 h TTL. It finalizes or releases the key only through an owner-checked Lua compare-and-set. A `5xx` releases the key **only if the write transaction did not commit** (a request attribute set by an `afterCommit` synchronization). A `5xx` after the commit is stored like any other response. Otherwise the PRD FR-8 semantics apply as written.

### AD-9 — Messaging topology, delivery guarantees, retry and DLQ

- **Binds:** FR-9, FR-18, both services
- **Prevents:** events silently dropped because a queue was not declared yet, two declarations with clashing arguments, and dead-lettered messages that go nowhere.
- **Rule:**
  - **Declaration.** Exchange, queue, and binding names and arguments are constants in `event-contracts`. **Both** services declare the **full** topology at startup from those constants: exchanges `payments.events` and `risk.events` (topic, durable), the direct exchange `dlx`, queues `fraud.transaction-created` and `payments.risk-assessed` (durable, `x-dead-letter-exchange=dlx`, `x-dead-letter-routing-key=<queue>.dlq`), and `<queue>.dlq`.
  - **Publishing.** Every publisher uses `publisher-confirm-type=correlated`, `publisher-returns=true`, and `mandatory=true`. A nack, return, or confirm timeout is a failed publish. Messages are persistent.
  - **Retry.** Both consumers use Spring AMQP stateless retry: `spring.rabbitmq.listener.simple.retry.enabled=true`, `max-retries=4` (5 attempts in all), `initial-interval=1s`, `multiplier=2`, `max-interval=30s`, all configurable. Exhausted messages go to their DLQ through `RejectAndDontRequeueRecoverer`. Listener concurrency is 2–4.
  - **Replay.** RabbitMQ runs with `rabbitmq_shovel` and `rabbitmq_shovel_management` enabled, so both DLQs can be replayed from the management console.

```mermaid
flowchart LR
  P[payment-api outbox relay] -->|transaction.created| X1((payments.events))
  X1 --> Q1[fraud.transaction-created] --> W[fraud-worker]
  W -->|risk.assessed| X2((risk.events))
  X2 --> Q2[payments.risk-assessed] --> S[payment-api settlement]
  Q1 -.-> DLX((dlx))
  Q2 -.-> DLX
  DLX --> D1[fraud.transaction-created.dlq]
  DLX --> D2[payments.risk-assessed.dlq]
```

### AD-10 — The worker owns the Rule Configuration

- **Binds:** FR-16, FR-17, `fraud-worker`
- **Prevents:** two sources of truth for the rules, a stale cache after an update, and a dossier that cannot name the version it used.
- **Rule:** `GET/PUT /admin/rule-configuration` lives on `fraud-worker`. Each `PUT` appends a new version to MongoDB `rule_configurations`, which is the source of truth and has a unique index on `version`, then deletes Redis `rules:current`. A Risk Analysis reads `rules:current` (TTL 60 s). On a miss or when Redis is unavailable, it reads the latest MongoDB version and repopulates the cache. If the collection is empty at startup, defaults are seeded as version 1. Each dossier records the `ruleConfigVersion` it used. The Atypical Time zone is a Rule Configuration parameter (default `America/Sao_Paulo`).

### AD-11 — Single token issuer; the worker only validates tokens

- **Binds:** FR-1, FR-2, FR-3, FR-8, FR-17, NFR-4
- **Prevents:** two login flows, roles or claims that diverge between services, and authentication touching PostgreSQL before the idempotency check.
- **Rule:** Only `payment-api` issues JWTs (`/auth/login`): HS256 with claims `sub = userId` and `role` (`ACCOUNT_HOLDER` | `ADMIN`). Authentication on protected endpoints is stateless and does no database lookup. Both services build a `JwtDecoder` from `NimbusJwtDecoder.withSecretKey(…).macAlgorithm(HS256)` over `JWT_SECRET`, map `role` to the authority `ROLE_<role>`, and render `401`/`403` as ProblemDetail. `fraud-worker` only validates tokens and requires `ADMIN` on `/admin/**`.

### AD-12 — Thin adapters; transactions only in services

- **Binds:** all, CLAUDE.md rule 4
- **Prevents:** business logic or transaction boundaries leaking into controllers, listeners, or the relay.
- **Rule:** A controller validates its DTO (`jakarta.validation`) and calls exactly one service. AMQP listeners and the outbox relay deserialize and call one service. `@Transactional` appears only on service methods. Controllers and adapters never call repositories.

### AD-13 — Payer History is a query over the worker's dossiers

- **Binds:** FR-11, FR-12, `fraud-worker`
- **Prevents:** rule stories that disagree on the history source, on what "COMPLETED" means, or on field types.
- **Rule:** Payer History is `risk_dossiers` where `payerAccountId` equals the Payer, `decision = COMPLETED`, and `createdAt < event.createdAt`, the current Transaction excluded. Cold Start applies when this returns fewer than N rows. Dossiers store `amount` as `Decimal128` and `createdAt` as `Date`, with a compound index on `(payerAccountId, createdAt)`. A decision counts as soon as its dossier exists, even before settlement is applied.

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Base packages | `com.paymentrisk.paymentapi`, `com.paymentrisk.fraudworker`, `com.paymentrisk.contracts` |
| Identifiers | `UUID`, generated by the application, for every entity and event |
| Money | `BigDecimal` scale 2 · PostgreSQL `NUMERIC(19,2)` · MongoDB `Decimal128` · JSON decimal string · currency `BRL` |
| Time | `Instant` in UTC · PostgreSQL `timestamptz` · MongoDB `Date` · ISO-8601 in JSON |
| Errors | `ProblemDetail` (RFC 9457) with the extra properties `code` (UPPER_SNAKE, e.g. `INSUFFICIENT_BALANCE`) and `errors[]` (field errors). One `@RestControllerAdvice` per service, and Security `401`/`403` in the same shape. No stack traces |
| SQL schema | Flyway in `payment-api/src/main/resources/db/migration`, named `V<yyyyMMddHHmm>__<description>.sql`. `spring.jpa.hibernate.ddl-auto=validate`. Index on `transaction(payer_account_id, created_at)` |
| MongoDB | `risk_dossiers` (`_id = transactionId`, insert-only, embeds `resultEvent`) · `rule_configurations` (append-only, unique `version`) |
| Redis keys | `idem:*` is owned by `payment-api`, `rules:*` by `fraud-worker`. No other prefixes |
| REST paths | `payment-api`: `/auth/register`, `/auth/login`, `/accounts/me`, `/accounts/me/deposits`, `/transactions`, `/transactions/{id}` · `fraud-worker`: `/admin/rule-configuration` |
| API docs | springdoc-openapi 3.2.0 with Swagger UI on each service |
| Logging | MDC key `transactionId`, set by every adapter that handles a Transaction. It is propagated across services through the AMQP `correlation-id` (NFR-8) |
| Health | Actuator `/actuator/health` on both services. Every infrastructure container has a Compose health check, and the services start only once their dependencies are healthy |

### Environment

| Variable / setting | Read by | Dev default (`.env.example`) |
| --- | --- | --- |
| `JWT_SECRET` | both | marked dev-only value |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | `payment-api` | marked dev-only values |
| `APP_SEED_ENABLED` | `payment-api` | `false` |
| HTTP port | `payment-api` / `fraud-worker` | `8080` / `8081` |

Environment variables override `application.yml`. Docker Compose loads `.env`, and the repository commits only `.env.example`.

## Stack

| Name | Version |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.1.3 |
| springdoc-openapi | 3.2.0 |
| Maven | 3.9.x (multi-module) |
| PostgreSQL | 18 |
| MongoDB | 8.0 |
| Redis | 7.4 |
| RabbitMQ | 4.4 (`rabbitmq:4.4-management`) |
| Testcontainers | 2.0.5 (Boot-managed) |
| k6 | pinned in `load-test/` at first use |

This stack supersedes the versions in `CLAUDE.md`, by user decision on 2026-11-25. Spring Boot 4 brings Spring Framework 7, Spring Security 7, and Jackson 3 (`tools.jackson`; annotations stay in `com.fasterxml.jackson.annotation`). Adapt Boot 3 examples accordingly.

## Structural Seed

```mermaid
flowchart LR
  Client -->|JWT, Idempotency-Key| API[payment-api :8080]
  Admin -->|JWT ADMIN| WK[fraud-worker :8081]
  API --> PG[(PostgreSQL)]
  API --> RD[(Redis idem:*)]
  API <--> MQ{{RabbitMQ}}
  WK <--> MQ
  WK --> MG[(MongoDB)]
  WK --> RR[(Redis rules:*)]
```

```mermaid
sequenceDiagram
  participant C as Client
  participant A as payment-api
  participant PG as PostgreSQL
  participant MQ as RabbitMQ
  participant W as fraud-worker
  participant M as MongoDB
  C->>A: POST /transactions
  A->>A: idempotency filter (Redis)
  A->>PG: tx: lock payer, debit, insert transaction + outbox_event
  A-->>C: 201 PRELIMINARY_APPROVED
  A->>MQ: relay publishes TransactionCreatedEvent (confirmed)
  MQ->>W: deliver
  W->>M: insert risk dossier with resultEvent
  W->>MQ: RiskAssessedEvent (confirmed), then ack
  MQ->>A: deliver
  A->>PG: tx: conditional status update + credit or Reversal
```

```mermaid
erDiagram
  APP_USER ||--o| ACCOUNT : owns
  ACCOUNT ||--o{ TRANSACTION : pays
  ACCOUNT ||--o{ TRANSACTION : receives
  ACCOUNT ||--o{ DEPOSIT : receives
  TRANSACTION ||--|| OUTBOX_EVENT : emits
```

Deployment: a single local environment, no cloud. Each service has a multi-stage `Dockerfile`, which both `docker compose` (`build:`) and CI use. `docker compose up` on a fresh clone builds and starts the 2 services plus PostgreSQL, Redis, MongoDB, and RabbitMQ, with health checks (NFR-5). GitHub Actions builds and runs the unit and Testcontainers tests on every push and PR, and on version tags publishes both images to GHCR (NFR-7).

```text
pom.xml                     # parent, modules below
event-contracts/            # event records + topology constants
payment-api/                # auth, account, transaction, settlement, outbox, idempotency, common
  Dockerfile
fraud-worker/               # analysis, rules, dossier, ruleconfig, common
  Dockerfile
docker-compose.yml
.env.example
load-test/                  # k6 script + committed result summary
scripts/smoke-test.sh
.github/workflows/
```

## Capability → Architecture Map

| Capability / Area | Lives in | Governed by |
| --- | --- | --- |
| FR-1..FR-3 Identity & Access | `payment-api/auth` (issuer), `fraud-worker` (validator) | AD-11, AD-12 |
| FR-4, FR-5 Accounts & Deposits | `payment-api/account` | AD-7, AD-8 |
| FR-6, FR-7 Create Transaction, concurrency | `payment-api/transaction` | AD-6, AD-7, AD-8 |
| FR-8 Idempotency | `payment-api/idempotency` | AD-8, AD-11 |
| FR-9 Guaranteed emission | `payment-api/outbox`, `event-contracts` | AD-2, AD-3, AD-9 |
| FR-10 Query Transaction | `payment-api/transaction` | AD-12 |
| FR-11..FR-13 Risk Rules | `fraud-worker/rules` | AD-6, AD-10, AD-13 |
| FR-14, FR-15 Scoring & settlement | `fraud-worker/analysis`, `payment-api/settlement` | AD-1, AD-4, AD-5 |
| FR-16 Risk Dossier | `fraud-worker/dossier` | AD-4, AD-13 |
| FR-17 Rule Configuration | `fraud-worker/ruleconfig` | AD-10, AD-11 |
| FR-18 Retry & DLQ (both DLQs in the README replay procedure) | both consumers | AD-9 |
| NFR-1 Latency | Fast Path | AD-2 (no broker on the request thread), AD-7 |
| NFR-5, NFR-7 Startup & CI/CD | `docker-compose.yml`, `Dockerfile`s, `.github/workflows/` | Environment, Structural Seed |
| NFR-8 Traceability | all adapters | AD-6, Logging convention |

## Deferred

- **Default rule numbers** (PRD Q-D: weights, threshold, N, factors, max speed). Decided in the first Risk Analysis story. They are configurable data, not structure.
- **Outbox cleanup** of published rows. Revisit if table growth matters.
- **Optimistic locking** and a lock-strategy benchmark (README "Next steps").
- **Broker-side TTL retry queues.** Today the backoff holds one listener thread (README "Next steps").
- **DLQ replay tooling** beyond the management console (PRD §7.2).
- **Known limitations, documented in the README:**
  - A fraudulent Transaction that is still pending is the `previousTransaction` of the next legitimate one and can fire Impossible Travel on it.
  - Payer History counts a `COMPLETED` decision whose settlement is still in a DLQ.
- **Horizontal scaling.** `SKIP LOCKED`, idempotent consumers, and shared declarations make it safe, but it is not exercised.
- **Metrics and tracing** beyond Actuator health and correlated logs.
- **Secrets management** beyond environment variables, plus JWT key rotation and refresh tokens.
- **Spring Boot 4.2** (GA on 2026-11-19). Upgrade after the MVP. 4.1.x is supported until 2027-07.
- **Webhooks, Risk Dossier query API, Transaction listing, UI.** PRD §7.2.
