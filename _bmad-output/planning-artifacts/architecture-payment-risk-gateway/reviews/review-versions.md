---
review: versions-and-mechanisms
target: ../architecture-payment-risk-gateway.md
date: '2026-11-25'
method: live web check against official sources (spring.io, docs.spring.io, api.spring.io, rabbitmq.com, postgresql.org, mongodb.com, redis.io, hub.docker.com, GitHub releases/source)
verdict: PASS WITH CHANGES
---

# Version & Mechanism Review — Architecture Spine

**Verdict: PASS WITH CHANGES.** Every Stack row is a currently supported version and every named mechanism exists in Spring Boot 4.1 / Spring AMQP 4.1. One spine statement would produce wrong behavior: the retry property name and count semantics changed in Boot 4 (F-1). The other required changes pin or clarify things the spine leaves open, where the Boot 3 habit is now wrong: springdoc major, the AMQP converter class, the Jackson 3 annotations package, how lock_timeout gets set, and the HS256 decoder.

## 1. Stack rows

| Row | Spine | Live status (2026-11-25) | Verdict | Source |
| --- | --- | --- | --- | --- |
| Java | 21 | Boot 4.1.3 requires Java 17+ and supports up to Java 27. 21 is an LTS. | OK | https://docs.spring.io/spring-boot/4.1/system-requirements.html |
| Spring Boot | 4.1.x (latest patch) | Latest 4.1 patch: **4.1.3** (released 2026-11-19). 4.1.x OSS support ends **2027-07-31**, commercial 2028-07-31. **4.2.0 GA shipped 2026-11-19** (OSS to 2027-12-31), so 4.1 is no longer the newest line. | OK (pin 4.1.3; 4.2 optional) | https://api.spring.io/projects/spring-boot/generations · https://github.com/spring-projects/spring-boot/releases · https://spring.io/projects/spring-boot |
| Maven | 3.9.x | Latest **3.9.16** (2026-05-13). Maven 4.0 is still RC (4.0.0-rc-7), not GA. Boot 4.1 needs Maven 3.6.3+. | OK | https://maven.apache.org/docs/history.html · https://docs.spring.io/spring-boot/4.1/system-requirements.html |
| PostgreSQL | 18 | Supported, current minor **18.7**, EOL 2030-11-14. Docker tags `18`, `18.7` exist. PostgreSQL 19.0 was released 2026-11-19, so 18 is no longer the newest major. Boot 4.1.3 manages the JDBC driver at 42.7.14. | OK | https://www.postgresql.org/support/versioning/ · https://hub.docker.com/_/postgres |
| MongoDB | 8.0 | Supported, EOL **2029-10-31**. Latest image tag `8.0.38`. Newer majors: 8.3 (May 2026) and 9.0 (Sep 2026). Boot 4.1.3 manages `mongodb-driver-sync` 5.8.1. | OK | https://www.mongodb.com/legal/support-policy/lifecycles · https://hub.docker.com/_/mongo |
| Redis | 7.4 | Redis Open Source 7.4 is an **Extended** release, supported to **2029-12-01**. Latest tag `7.4.12` (2026-11-24). Newest Extended release is 8.2 (to 2030-09-01); newest release overall is 8.12. Note that 7.4 is RSALv2/SSPLv1 only. Redis 8.x adds an AGPLv3 option. | OK (8.2 optional) | https://redis.io/docs/latest/operate/oss_and_stack/install/version-mgmt/ · https://hub.docker.com/_/redis |
| RabbitMQ | 4.x (`rabbitmq:4-management`) | Supported series: **4.4** (latest 4.4.1, community support to 2027-07-31) and 4.3 (to 2027-01-31). 4.0–4.2 are out of community support. The tag **`rabbitmq:4-management` exists** and was refreshed 2026-11-25. It currently points to 4.4.x and will float to the next 4.x minor. `4.4-management` and `4.4.1-management` exist too. Boot 4.1.3 manages amqp-client 5.37.1. | OK (pin `4.4-management` recommended) | https://www.rabbitmq.com/release-information · https://hub.docker.com/_/rabbitmq/tags?name=4-management |
| Testcontainers | 2.0.x | Latest **2.0.5** (2026-04-20), which is the version Boot 4.1.3 manages. 2.x renamed the module artifacts (for example `org.testcontainers:testcontainers-postgresql`, `testcontainers-mongodb`, `testcontainers-rabbitmq`). | OK | https://github.com/testcontainers/testcontainers-java/releases · https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html |
| k6 | latest | Not verified (out of scope, and not on the JVM). | n/a | — |

Other versions Boot 4.1.3 manages, for reference: Spring Framework 7.0.11, Spring Security 7.1.3, Spring AMQP / spring-rabbit 4.1.3, Spring Data JPA/Redis 4.1.3, Spring Data MongoDB 5.1.3, Hibernate ORM 7.4.15.Final, Flyway 12.4.0, Lettuce 7.5.2, Jackson 3 (`tools.jackson.core:jackson-databind`) 3.1.8. Source: https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html

## 2. Named mechanisms

### F-1 — `spring.rabbitmq.listener.simple.retry.*`: the property exists, but `max-attempts` is gone (REQUIRES SPINE CHANGE)

- Boot 4 replaced Spring Retry with Spring Framework 7 core retry. `RabbitProperties.Retry` (since 4.0.0) exposes only `enabled`, `max-retries`, `initial-interval`, `multiplier`, `max-interval`, and `ListenerRetry` adds `stateless`. **There is no `max-attempts` property.**
- Boot 4.1.3 defaults: `enabled=false`, `max-retries=3` ("Maximum number of retry attempts"), `initial-interval=1000ms`, `multiplier=1`, `max-interval=10000ms`, `stateless=true`.
- `max-retries` counts retries **after** the first delivery attempt. AD-9 says "5 attempts", so the setting is **`max-retries: 4`**, plus `enabled: true`, `initial-interval: 1s`, `multiplier: 2`, `max-interval: 30s`. Boot 3 examples that use `max-attempts: 5` will not bind.
- Correction for AD-9: "`spring.rabbitmq.listener.simple.retry.*` with `enabled=true`, `max-retries=4` (5 delivery attempts in total), `initial-interval=1s`, `multiplier=2`, `max-interval=30s`."
- Sources: https://docs.spring.io/spring-boot/4.1/appendix/application-properties/index.html (search `listener.simple.retry`) · https://docs.spring.io/spring-boot/4.1/api/java/org/springframework/boot/amqp/autoconfigure/RabbitProperties.Retry.html

### `RejectAndDontRequeueRecoverer`: confirmed, fits

- Boot 4.1 docs: "By default, `RejectAndDontRequeueRecoverer` is used, but you can define a `MessageRecoverer` of your own. When retries are exhausted, the message is rejected and either dropped or routed to a dead-letter exchange if the broker is configured to do so." No bean is needed. The DLX/DLQ declaration in AD-9 is what routes the message to `<queue>.dlq`.
- Retries are stateless and in-thread (blocking backoff). With 1+2+4+8 s of backoff (about 15 s per poisoned message), one listener thread is held for that time. This is consistent with deferring broker-side TTL retry in the spine.
- Sources: https://docs.spring.io/spring-boot/4.1/reference/messaging/amqp.html · https://docs.spring.io/spring-amqp/reference/amqp/resilience-recovering-from-errors-and-broker-failures.html

### Publisher confirms: confirmed

- Properties: `spring.rabbitmq.publisher-confirm-type` (`none` | `simple` | `correlated`), `spring.rabbitmq.publisher-returns` (default false), `spring.rabbitmq.template.mandatory`.
- For the outbox relay (AD-2), use `publisher-confirm-type=correlated` with `publisher-returns=true` and `template.mandatory=true`. The relay waits on `CorrelationData.getFuture()` (with a timeout) and sets `published_at` only on an ack with no return. Without `mandatory`/returns, an unroutable message is still acked by the broker. Optional spine clarification: none of this contradicts AD-2.
- Sources: https://docs.spring.io/spring-boot/4.1/appendix/application-properties/index.html · https://docs.spring.io/spring-amqp/reference/amqp/template.html

### `@Lock(PESSIMISTIC_WRITE)` + PostgreSQL `lock_timeout`: works, but the spine should name the mechanism (RECOMMENDED SPINE CHANGE)

- `@Lock(LockModeType.PESSIMISTIC_WRITE)` on a Spring Data JPA repository method is unchanged in Spring Data JPA 4.1 and emits `SELECT … FOR UPDATE` on PostgreSQL.
- PostgreSQL has no per-statement `FOR UPDATE WAIT n`. Hibernate 7.x (Boot 4.1 manages 7.4.15) handles timeout hints on PostgreSQL through `PostgreSQLLockingSupport`, which implements `ConnectionLockTimeoutStrategy` (level `SUPPORTED`). Any timeout other than NOWAIT, SKIP LOCKED, or wait-forever becomes `LockTimeoutType.CONNECTION`, applied by executing `set local lock_timeout = …`. So `@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000"))` on the locking repository method should yield the 2 s timeout. The SPI is marked `@Incubating`, so AD-7 should require an integration test (Testcontainers, two concurrent transactions) that proves the timeout fires.
- Fallbacks if the hint does not apply on the Spring Data query path: run `SET LOCAL lock_timeout = '2s'` natively at the start of the `@Transactional` service method, or set it for the pool (`spring.datasource.hikari.connection-init-sql=SET lock_timeout = '2s'` or the JDBC URL `options=-c%20lock_timeout=2000`). The pool option also affects the outbox relay and Flyway, which may be acceptable.
- On timeout, PostgreSQL returns SQLSTATE `55P03`, which surfaces in Spring as `PessimisticLockingFailureException` / `CannotAcquireLockException`. The `@RestControllerAdvice` should map that to the AD-7 `503`. Not verified against Boot 4.1 translation tables; verify in the same test.
- Correction for AD-7: "lock_timeout is applied with the `jakarta.persistence.lock.timeout` hint (Hibernate 7 issues `SET LOCAL lock_timeout`) on the `@Lock(PESSIMISTIC_WRITE)` query, proven by an integration test."
- Sources: https://github.com/hibernate/hibernate-orm/blob/7.4/hibernate-core/src/main/java/org/hibernate/dialect/lock/internal/PostgreSQLLockingSupport.java · https://github.com/hibernate/hibernate-orm/blob/7.4/hibernate-core/src/main/java/org/hibernate/dialect/lock/spi/ConnectionLockTimeoutStrategy.java · https://www.postgresql.org/docs/18/runtime-config-client.html#GUC-LOCK-TIMEOUT

### `ProblemDetail` (RFC 9457): confirmed

- Spring Framework 7 reference: "`ProblemDetail` — representation for an RFC 9457 problem detail". Extra fields go into the `properties` map (`setProperty("code", …)`, `setProperty("errors", …)`), and `ProblemDetailJacksonMixin` renders them as top-level JSON properties. Extending `ResponseEntityExceptionHandler` in the `@RestControllerAdvice` covers the MVC exceptions. You can also set `spring.mvc.problemdetails.enabled=true`.
- Source: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html

### springdoc-openapi: the spine names no version, and the Boot 3 default (2.x) is wrong (REQUIRES SPINE CHANGE)

- springdoc **2.x targets Boot 3.5**. **springdoc 3.x targets Boot 4.** Release lines: 3.1.0 upgrades to Boot 4.1.0, **3.2.0 is built on Boot 4.1.2**, and 3.2.1 (2026-11-20) is built on Boot 4.2.0.
- Correction for the "API docs" convention: "springdoc-openapi **3.2.x** (`springdoc-openapi-starter-webmvc-ui`), currently **3.2.0** for Boot 4.1.x. Use 3.2.1+ only together with Boot 4.2."
- Source: https://github.com/springdoc/springdoc-openapi/releases

### Spring Security resource server with HS256: works, but needs a custom `JwtDecoder` bean (RECOMMENDED SPINE CLARIFICATION)

- Boot 4.1 `spring.security.oauth2.resourceserver.jwt.*` has `issuer-uri`, `jwk-set-uri`, `public-key-location`, `jws-algorithms` (default `RS256`), `audiences`, `authorities-claim-name`, `authority-prefix`, and `principal-claim-name`. There is **no shared-secret property**, so HS256 cannot be set up from properties alone.
- Spring Security 7 reference, "Trusting a Single Symmetric Key": declare `@Bean JwtDecoder jwtDecoder() { return NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build(); }`. The issuer in `payment-api` uses `NimbusJwtEncoder` with `ImmutableSecret`. The secret must be at least 256 bits for HS256.
- Role mapping: set `spring.security.oauth2.resourceserver.jwt.authorities-claim-name=role` and `authority-prefix=ROLE_` so that `hasRole("ADMIN")` works. Otherwise the default converter reads `scope`/`scp` with the `SCOPE_` prefix and the `role` claim is ignored.
- Sources: https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html · https://docs.spring.io/spring-boot/4.1/appendix/application-properties/index.html

### Jackson 3 package `tools.jackson`: confirmed, with one nuance (RECOMMENDED SPINE CLARIFICATION)

- Boot 4.1: "Jackson 3 is the preferred and default library. Support for Jackson 2 is deprecated and will be removed in a future Spring Boot 4.x release." Docs import `tools.jackson.core.*` and `tools.jackson.databind.*` (`JsonMapper`, `ValueSerializer`, `ValueDeserializer`). The Boot annotation is `@JacksonComponent`, not `@JsonComponent`.
- Nuance: Jackson 3 keeps **annotations** in `com.fasterxml.jackson.annotation` (`@JsonProperty`, `@JsonIgnoreProperties`). Boot 4.1.3 manages `com.fasterxml.jackson.core:jackson-annotations` 2.21 alongside `tools.jackson` 3.1.8. The spine line "Jackson 3 (`tools.jackson`)" should add: "annotations stay `com.fasterxml.jackson.annotation`". This matters for `event-contracts`. Because the module has no Spring dependency, it either uses no Jackson annotations at all or depends only on `jackson-annotations`. With records it can usually avoid annotations.
- Sources: https://docs.spring.io/spring-boot/4.1/reference/features/json.html · https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html

### Spring AMQP JSON converter class in Spring AMQP 4: renamed (REQUIRES SPINE CHANGE)

- In Spring AMQP 4.x the class is **`org.springframework.amqp.support.converter.JacksonJsonMessageConverter`**, which uses Jackson 3. "The `AbstractJackson2MessageConverter`, its implementations and related `Jackson2JavaTypeMapper` API have been deprecated for removal in 4.0", and that includes **`Jackson2JsonMessageConverter`**, the class every Boot 3 example uses.
- Boot auto-wires a `MessageConverter` bean into both `RabbitTemplate` and the listener container factory. The spine should name `JacksonJsonMessageConverter` as the single converter bean in each service (AD-6 / AD-9). Consumers that must "ignore unknown fields" should confirm that the injected `JsonMapper` has `FAIL_ON_UNKNOWN_PROPERTIES` disabled. Jackson 3 already defaults it to false, but this is worth asserting in a contract test.
- Source: https://docs.spring.io/spring-amqp/reference/amqp/message-converters.html (the current docs are 4.2.0; Boot 4.1.3 manages 4.1.3, and the class exists since 4.0)

## 3. Non-blocking observations

- **Spring Boot 4.2.0 is GA** (2026-11-19). Staying on 4.1.3 is fine (OSS support until 2027-07-31). If the project moves to 4.2, use springdoc 3.2.1+.
- **Docker tag drift:** `rabbitmq:4-management` already floats to 4.4. Pin `rabbitmq:4.4-management`, `postgres:18`, `mongo:8.0`, `redis:7.4` so builds are reproducible. Testcontainers images should use the same tags as `docker-compose.yml`.
- **Redis license:** 7.4 is source-available (RSALv2/SSPLv1). For a portfolio or open repo that is fine. Redis 8.2 (Extended, AGPLv3 option) is the long-lived alternative.
- **Testcontainers 2.0:** JUnit 4 support is removed and module artifacts are renamed (`testcontainers-<module>`). Use `@ServiceConnection` from `spring-boot-testcontainers`.
- **RabbitMQ 4.x:** classic mirrored queues no longer exist. The spine's durable classic queues with a DLX are unaffected. If you ever switch to quorum queues, note their default `delivery-limit` of 20.

## 4. Summary of required or recommended spine edits

| ID | Where | Change | Severity |
| --- | --- | --- | --- |
| F-1 | AD-9 | Write the retry config as `max-retries: 4` (5 attempts in total), not attempts. `max-attempts` does not exist in Boot 4 | Required |
| F-2 | Conventions → API docs | springdoc-openapi 3.2.x (3.2.0 for Boot 4.1) | Required |
| F-3 | AD-6/AD-9 or Conventions | AMQP converter `JacksonJsonMessageConverter` (not the deprecated `Jackson2JsonMessageConverter`) | Required |
| F-4 | AD-7 | Name the lock_timeout mechanism (`jakarta.persistence.lock.timeout` hint → Hibernate 7 `SET LOCAL lock_timeout`) plus an integration test | Recommended |
| F-5 | AD-11 | HS256 needs a custom `NimbusJwtDecoder.withSecretKey(...)` bean, and `authorities-claim-name=role` with `authority-prefix=ROLE_` | Recommended |
| F-6 | Stack note | Jackson annotations stay `com.fasterxml.jackson.annotation` | Recommended |
| F-7 | Stack | Pin Boot 4.1.3, and use `rabbitmq:4.4-management` instead of the floating `4-management` | Optional |
