# Login Tracking — Design Choices (interview review)

## 1. Database

### Database choice: PostgreSQL
- Login tracking in RegTech is an audit trail: losing records is not acceptable → durable DB, not in-memory.
- Relational gives idempotency for free: unique constraint (primary key) + transactions. In Cassandra, `INSERT … IF NOT EXISTS` is an expensive lightweight transaction.
- LSM stores win at very high write volume; one company's login events are far below what PostgreSQL handles.
- Later compliance reports need queries (index on `customerId` already exists), and teams know how to run PostgreSQL.

### PostgreSQL vs MySQL
- Precise idempotent insert: `ON CONFLICT (message_id) DO NOTHING` targets only the primary key. MySQL offers `INSERT IGNORE` (swallows NOT NULL and conversion errors) or `ON DUPLICATE KEY UPDATE` (any unique index, no target).
- Strict and native: `uuid` type, CHECK constraints always enforced, invalid data fails instead of being converted.
- Timeouts:
  - PostgreSQL `statement_timeout` limits every statement, `INSERT` included.
  - MySQL `max_execution_time` covers only `SELECT`; `innodb_lock_wait_timeout` limits only the wait for a row lock.
  - Both support a client-side JDBC `setQueryTimeout`, but a server-side limit also protects against clients that don't set one or set it too high.
- Transactional DDL:
  - PostgreSQL: a failed changeSet rolls back completely, and a rerun just works.
  - MySQL: every DDL statement commits implicitly, so a half-applied changeSet stays in the DB without a `DATABASECHANGELOG` entry; the rerun fails and needs manual cleanup.
  - The MySQL workaround (one DDL per changeSet + preconditions) makes every migration more complex.
- Sequences: allow Hibernate batch inserts for generated keys; MySQL has only AUTO_INCREMENT (IDENTITY), which disables Hibernate batching.
- MySQL pros:
  - No VACUUM: InnoDB updates rows in place (undo log), so update-heavy tables don't bloat; PostgreSQL needs autovacuum.
  - Clustered primary key: fast PK lookups and range scans (but random UUIDs as PK cause page splits on insert).
  - Lighter connections (thread per connection); PostgreSQL uses a process per connection and needs a pooler like PgBouncer at scale.
  - Simple to run, very widespread, built-in replication.

### Liquibase vs Flyway
- Both are standard and both are good; I've worked with Liquibase, so it was the faster choice.
- Liquibase: DB-independent changelogs, can generate a changelog from an existing schema. Flyway (Redgate): plain SQL, simpler, tied to one dialect.
- Watch-out: open-source Liquibase silently ignores some attributes (e.g. `checkConstraint`), so I added the check constraint as plain SQL and verified it in a test.

### `Persistable` vs `@Version` / surrogate key
- Spring's `save()` treats an entity with an assigned ID as existing → `merge` (SELECT + UPDATE): a duplicate would silently overwrite the row.
- `@Version` or a surrogate key would fix it only to satisfy the framework: technology-driven, not domain-driven.
- `Persistable` keeps the schema as the domain needs it: plain INSERT, a duplicate fails on the primary key.

## 2. Delivery guarantees

### Idempotency
- Duplicates come from redelivery after a crash before the offset commit and from REST retries when the response is lost but the write succeeded.
- Track is idempotent on `messageId` (primary key): a duplicate returns 200, the stored row is never overwritten.
- Catching the duplicate instead of `ON CONFLICT DO NOTHING`: portable, no native SQL, and the warning is a signal. Regular duplicates mean something upstream is wrong; `DO NOTHING` hides it.
- The idempotent producer covers only its internal retries, so the result topic can still get duplicates; consumers dedupe by `messageId`.

### At-least-once, commit per poll vs per record vs exactly-once
- Commit per record (`AckMode.RECORD`) gives no gain:
  - It doesn't give exactly-once: a crash between publish and commit still produces a duplicate result.
  - It only lowers throughput (a broker round trip per message), so the default commit per poll is more efficient.
- Kafka transactions could work here: track is idempotent, so the consumer offset and the published result could commit in one transaction → exactly-once for the Kafka part.
- The gain is small: we don't control the input topic, it can already contain duplicates (same `messageId`), so consumers must dedupe by `messageId` anyway.
- The cost is real:
  - Lower throughput and higher latency (transaction coordinator, commit markers).
  - External consumers must read with `isolation.level=read_committed`, and we don't control them.

### `.join()`: synchronous publish
- Without transactions, an async send isn't tied to the offset commit: if it fails after the commit, the result is lost: only an error log line, no DLT, no redelivery.
- `join()` ties them: the offset is committed only after the broker ack (`acks=all`); a failure → DLT or redelivery.
- Alternative: Kafka transactions, where the commit waits for all async sends. Rejected above (small gain, real cost), and with a record listener it's one transaction per record anyway.
- The cost of `join()` is negligible: the same processing already makes a synchronous REST call.

## 3. REST call

### HTTP Service Client + shared contract (`login-api`)
- One HTTP interface: the server implements it, the client gets a generated proxy, tests use the same → path, method, JSON and validation can't drift apart.
- Cost: higher coupling. A contract change means version bumps everywhere, and a changed rule (e.g. size 50 → 100) can break old clients, so changes must be backward compatible.
- Error handling, often raised as a concern, is solvable today: status and body are accessible, and the response can be buffered and read again. It's no reason against the approach.
- The contract holds no client concerns (no retry, no auth): each client decides.

### Resilience4j vs Spring 7 `@Retryable` / `@ConcurrencyLimit`
- Spring 7 has native retry and concurrency limits, but no circuit breaker.
- One library for retry + circuit breaker: one config style, metrics in Micrometer, a defined aspect order (Retry outside, CircuitBreaker inside).
- Mixing libraries still gives one proxy per bean, but the order between them must be controlled by hand.

### Open circuit breaker = `unsuccessful`
- Simplification for the assessment: the result is `unsuccessful` right away, without a call.
- Production: pause the Kafka listener while the breaker is open, so events wait in Kafka; resume on half-open/closed.
- Needs automatic transition open → half-open, otherwise a paused listener never triggers the transition back.

## 4. Other

### Authentication: OAuth2 client credentials vs Basic
- Basic over TLS isn't broken, but it sends a long-lived shared secret with every request: no expiry, no scopes. If it leaks (logs, proxy, heap dump), it's valid until someone rotates it.
- The processing service sends its secret only to Keycloak (~every 4 min) and gets a short-lived JWT with audience `track-login-service` and scope `logins:write`.
- Track never sees the secret: 401 without a token, 403 without the scope.
- "You still have a client secret?": it never reaches track, and rotation and revocation are in one place. Stricter: `private_key_jwt` or mTLS.

### Local token validation vs introspection
- Track validates the JWT locally: signature (Keycloak's public keys fetched once, cached), expiry, issuer, audience.
- No call to Keycloak per request: no latency, and Keycloak is no runtime dependency of every request.
- Trade-off: a revoked client keeps working until its token expires (5 min); introspection would revoke immediately, at the cost of a call per request.

### Independent builds vs multi-module
- For an assessment, multi-module would have been simpler; I chose independent builds on purpose, to stay close to production.
- Each service has its own version, build and release cycle: decoupled, as if in separate repositories.
- Shared parts (parent POM, `login-api`) are consumed as normal versioned dependencies.

### Username not stored
- Data minimization (GDPR): store only what the purpose needs; `customerId` already identifies the customer.
- The IP is personal data too, but it's the most valuable field for login tracking (security, fraud); in production it needs a retention period.
- `username` still travels in the request (shared contract), but it's never persisted or logged.
