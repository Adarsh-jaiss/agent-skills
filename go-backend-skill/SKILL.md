---
name: go-backend-skill
description: Scaffold or extend a Go backend with a layered, production-ready architecture — Gin HTTP, pgx/pgxpool (raw SQL, no ORM), Zap structured logging, River (Postgres-backed) jobs, Redis cache-aside caching, env-validated config, per-domain service packages (init/models/dao/service/server), ServiceError error contract, RBAC permission middleware, timestamped SQL migrations. Use when starting a new Go API project with this structure, adding a new service/domain package, a new River job, a new config block, or a migration in such a project.
---

# Go backend skill

Stack: Go 1.25 · gin · jackc/pgx v5 (pgxpool) · go.uber.org/zap · riverqueue/river · redis/go-redis v9 · google/uuid · joho/godotenv · DataDog dd-trace-go v2 (optional) · go-playground/validator via gin binding tags.

No ORM, no DI framework, no codegen. Explicit constructors wired by hand in `main.go`.

Copy-paste templates for every core file live in [references/scaffold.md](references/scaffold.md). Read it when creating a new project or a new service.

## Repository layout

```
<module>/
├── main.go                 # run(): config → logger → tracer → DB → Redis → services → router → serve → drain
├── config/                # env only; validates; never logs, never exits; one file per concern (see Config)
├── database/
│   ├── database.go         # Connect(ctx, cfg, obs) (*pgxpool.Pool, error)
│   ├── pgxdb/pgxdb.go      # DB handle routing to pool OR active tx; WithinTransaction
│   └── schemas/<domain>.sql# full schema snapshot, one Postgres SCHEMA per domain
├── migrations/<unix>_<name>.{up,down}.sql   # BEGIN; … COMMIT; applied by scripts/run_local_migrations.sh
├── logger/logger.go        # InitLogger, SetBase/Base, WithContext/FromContext, ErrorCategoryField
├── observability/tracing.go# StartTracer (no-op when disabled)
├── middlewares/            # request_logger, access_log, recovery, security_headers, authentication,
│                           # authorization (RequirePermission), service_key (machine-to-machine)
├── cache/                 # cache-aside on Redis: GetOrLoad, Delete, Key, singleflight, jitter, circuit breaker (see Caching)
├── authorization/          # leaf pkg: Role, Permission consts, role→permission policy, Actor
├── models/                 # cross-cutting only: ServiceError, BaseModel
├── utils/                  # RespondError, LogServiceError, ParsePathUUID, Get*FromContext, DecodeStrictJSON, NetworkClient, S3
├── validation/             # custom gin binding validators, Register() at boot
├── clients/<provider>/     # thin net/http wrappers for 3rd-party APIs (Config, Client, APIError)
├── jobs/                   # River: args.go (Args+Kind+InsertOpts), enqueuer.go, workers.go (StartWorkers), <feature>.go
├── services/<domain>_service/
├── scripts/                # run_local_migrations.sh, init_local_postgres.sh, setup scripts
├── Dockerfile  docker-compose.local.yml  Makefile  .env.example
└── .github/workflows/      # validation: load schemas → baseline migrations → go test ./... → go vet ./...
```

Package naming: `snake_case` directories with `_service` suffix (`contacts_service`, `disposition_service`). Package name equals directory name. Module path is a bare name (`module b2b-agent-be`), imports are `"<module>/services/x_service"`.

## Service package anatomy

Each domain is one package with a fixed set of files. Only add a file when a concern is big enough to need it.

| File | Owns |
|---|---|
| `init.go` | Package doc comment, `New(...) (Service, *Server)`, `RegisterRoutes(groups..., server)`, optional `RegisterServiceRoutes` / `RegisterPublicRoutes`. This file is the route + permission inventory. |
| `models.go` | Domain structs (`json` + `db` tags, embed `models.BaseModel`), `XxxRequest` (with `binding:` tags), `XxxResponse`, list envelopes, enums as typed string consts. |
| `dao.go` | `Dao` interface, `DaoImpl{db *pgxpool.Pool}`, `NewDao`. Raw SQL. Sentinel errors (`var ErrXNotFound = errors.New(...)`). Returns plain wrapped `error`. |
| `service.go` | `Service` interface, `ServiceImpl`, `NewService(dao, deps...)`. Business rules, validation, error classification, consumer-side interfaces for other services it calls. Returns `*models.ServiceError`. |
| `server.go` | `Server{service Service}`, `NewServer`, one gin handler per route, request helpers at the bottom (path IDs, pagination, query parsing). |
| `list_query.go` | (optional) list option normalization, whitelisted sort → SQL `ORDER BY`, LIKE escaping. |
| `activity.go` | (optional) audit-event emission helpers. |
| `*_test.go` | Unit tests with hand-written fakes; `*_integration_test.go` gated on `TEST_DATABASE_URL`. |

Larger domains split by sub-feature using the same suffixes: `broadcasts_dao.go`, `broadcasts_service.go`, `broadcasts_server.go`, `broadcasts_models.go`. Don't create new files for small additions — put the logic in `service.go`.

## Layer rules (non-negotiable)

1. **Handler → Service → DAO**, `context.Context` threaded through every call (`c.Request.Context()`). Never `context.Background()` inside request work.
2. **DAO** returns `error` wrapped with `fmt.Errorf("verb noun: %w", err)`. Never logs, never builds HTTP responses. `pgx.ErrNoRows` and sentinel errors bubble up unchanged.
3. **Service** returns `*models.ServiceError` (second return value named `serviceErr` at call sites). Never logs failures. Maps `pgx.ErrNoRows` → 404, sentinels → 4xx, `context.Canceled` → 408, `DeadlineExceeded` → 504, everything else → 500. Attaches `component`/`operation`/`phase` + domain-ID zap fields.
4. **Handler** calls `utils.RespondError(c, serviceErr)` exactly once and returns. `RespondError` is the single log point for failures: 5xx → Error, 4xx → Warn. Client sees only `Message` (+ `Details`, `request_id`); the internal `Error` never leaves the server.
5. Success responses: `c.JSON(200, gin.H{"data": result})`; creates/updates: `gin.H{"message": "X created successfully.", "data": x}` with 201 on create; deletes: `gin.H{"message": "..."}`.
6. Handler helpers that fail write the response themselves and return `(value, ok bool)`; callers `if !ok { return }`.
7. Bind JSON with `c.ShouldBindJSON(&req)`; on error respond 400 with a friendly message and wrapped cause. Use `utils.DecodeStrictJSON` when unknown fields must be rejected.
8. Reject unknown query params explicitly on list endpoints; parse `page`/`page_size` as positive ints; validate bounds in the service (`maxPageSize = 100`, `maxPage = 10000`).

## Interfaces and wiring

- Every service and DAO is exposed as an interface + `Impl` struct + `NewX` constructor returning the interface. This exists for test fakes, not for multiple implementations.
- A service that needs another service declares a **narrow consumer-side interface** in its own `service.go` (e.g. `type ContactsService interface { GetOrCreateContactByIdentifier(...) }`) instead of importing the other package's full `Service`.
- Optional/feature-flagged collaborators: pass a nil interface to disable (`var mailingJobs jobs.MailingDeliverer; if cfg.Enabled { mailingJobs = ... }`). Check `!= nil` before use.
- Circular runtime dependencies are broken with **late-binding setters** called from `main.go` (`chatService.SetConversationLifecycle(conversationsService)`), with a comment explaining the order constraint.
- All wiring lives in `main.go` `newRouter(...)`. Each service: `svc, server := x_service.New(db, deps...)` then `x_service.RegisterRoutes(workspaceV2, server)`. Constructor errors bubble as `fmt.Errorf("initialize X: %w", err)`.

## Routing and auth

Router groups built in `main.go`:
- `router` — public: `/healthz`, `/readyz` (runs readiness checks with 2s timeout), webhooks, public widgets.
- `/v2/auth` — public auth endpoints.
- `protectedV2 := router.Group("/v2")` + `AuthenticationMiddleware` (Bearer token → `user_id`, `session_id` in gin ctx; enriches request logger).
- `workspaceV2 := protectedV2.Group("/workspaces/:workspace_id")` + `WorkspaceAccessMiddleware` (membership lookup → `workspace_id`, `workspace_role`, `authorization.Actor` in context).
- Nested resource groups with their own ownership middleware (`/agents/:agent_id` + `AgentWorkspaceAccessMiddleware`).
- `/v2/service/...` — machine-to-machine, guarded by `AgentServiceKeyAuth(key)` (constant-time SHA-256 compare on a header). Registered via `RegisterServiceRoutes(engine, server, key) error`.

Permissions: declare them **beside the route** in `init.go`:
```go
read := middlewares.RequirePermission(authorization.ThingsRead)
write := middlewares.RequirePermission(authorization.ThingsWrite)
things := workspace.Group("/things")
{
    things.GET("", read, server.ListThings)
    things.POST("", write, server.CreateThing)
}
```
Permission constants are `{domain}.{verb}` (`read`/`write`/`manage`, scoped verbs when needed) in `authorization/permissions.go`; the role→permission table is the single source of truth. Row-level checks in services take `authorization.Actor` (from `utils.GetWorkspaceActor(c)`).

Global middleware order: activity sink → tracer → (public routes that need their own CORS) → CORS → `RequestLogger` → `AccessLog` → `Recovery` → `SecurityHeaders`.

## Errors and logging

Full rules in [references/scaffold.md#logging-rules](references/scaffold.md#logging-rules). Essentials:
- Build errors with `models.NewServiceError(status, "Safe client message.", fmt.Errorf("op: %w", err), zap.String("component", "x_service"), zap.String("operation", "create_x"), zap.String("phase", "database_write"), zap.String("x_id", id.String()))`.
- Each service has two private helpers: `xPersistenceError(operation, phase, message, err, fields...)` (maps cancel/timeout) and `xServiceFields(operation, phase, fields...)` (prepends component/operation/phase).
- Logger: `logger.FromContext(ctx)` in request/job work, `logger.Base()` only at startup/shutdown/no-context. Never re-add `request_id`/route/method — middleware adds them.
- Typed zap fields, stable messages (`"email accepted by provider"`, never `"sent email 123"`), snake_case keys, UUIDs and bounded enums only.
- Never log: secrets, tokens, auth headers, cookies, request/response bodies, raw query strings, emails/phones, SQL args.
- No `Panic`/`Fatal` in request or service code. `Recovery` middleware is the panic net.

## Database

- Raw SQL in DAOs with `$1..$n` placeholders, multiline backtick strings, schema-qualified tables (`contacts.contacts`). Scan explicitly into struct fields.
- Every tenant table has `workspace_id` and every query filters by it. Soft delete via `deleted_at IS NULL` filters; `created_at/updated_at/deleted_at TIMESTAMPTZ`, `id UUID PRIMARY KEY DEFAULT uuid_generate_v4()`.
- Transactions: `tx, err := d.db.BeginTx(ctx, pgx.TxOptions{IsoLevel: pgx.RepeatableRead})` + `defer func() { _ = tx.Rollback(ctx) }()` + `tx.Commit(ctx)`. Read-only list+count pairs use a `ReadOnly` RepeatableRead tx so count and page agree.
- Serialization/deadlock retry (`40001`, `40P01`) with a bounded attempt loop; `pg_advisory_xact_lock(hashtextextended('<scope>:' || $1::text, 0))` for per-resource serialization.
- Cross-DAO transactions and job-enqueue-in-tx use `pgxdb.DB` (`WithinTransaction`, `ActiveTx()`).
- List queries: whitelist sort fields in a map, build `ORDER BY col DIR, id DIR` from the whitelist only; escape `\ % _` for `ILIKE ... ESCAPE E'\\'`. Empty filter = `($2 = '' OR ...)`, nullable UUID filter = `($4::uuid IS NULL OR ...)`.
- Return empty slices, not nil (`make([]T, 0)`), so JSON is `[]`.

## Caching

Postgres is the source of truth; Redis is how we keep load off it. **Every new read path must make a caching decision**: cache it with the strategy below, or record why not. Repeated reads of data that rarely changes must not hit Postgres on every request.

### Ask the user first

Before you write a new read path (endpoint, service method, or a job that reads data), ask the user how its data should be cached, and lead with your recommendation. Ask once per feature, bundled with any other questions, not once per method. Use your agent's question tool if it has one, with the recommended option first. The question must stand on its own:

> **Caching for `<feature>`**: it reads `<data>` about `<how often>` and the data changes `<how often>`. I recommend **`<strategy>`**: key `<entity>:<workspace_id>:<id>`, TTL `<ttl>`, cleared by `<which writes>`. Worst case, a user sees `<what>` up to `<ttl>` out of date. Use this, pick another strategy, or don't cache?

- Skip the question only when the user or `AGENTS.md` already decided for this data, or the path only writes.
- If the user says "your call" or doesn't answer, use your recommendation and say so in your summary.
- Write the decision as a one-line comment beside the TTL constant (`// thing detail: cache-aside, cleared on update/delete`).

### Choosing a strategy

| Data | Strategy | TTL | Invalidation |
|---|---|---|---|
| One entity read often, changed rarely (thing detail, user profile, workspace settings) | cache-aside + delete on write | 5–15m | `Delete` every key the write made stale |
| Reference/config data (templates, lookups, per-workspace settings) | cache-aside, long TTL | 1h+ | delete on write |
| Expensive aggregates where a little staleness is fine (dashboards, counts, reports) | cache-aside, TTL only | 1–5m | none; TTL is the freshness contract |
| Hot lists and search results | usually don't cache; if a query is proven hot, short TTL | 30–60s | none |
| Third-party API responses (cost or rate limited) | cache-aside | the provider's freshness | delete when we change the upstream |
| **Don't cache** | auth/session/token checks and permissions (revocation must apply at once), money, billing and quotas, reads inside a write transaction (read-modify-write must read Postgres), per-request data that is never reused, highly sensitive fields (government IDs, health or financial records) unless the user agrees | – | – |

When unsure, recommend cache-aside + delete on write with a 5m TTL.

### How to cache (`cache` package)

```go
// thing detail: cache-aside, cleared on update/delete
const thingCacheTTL = 5 * time.Minute

thing, err := cache.GetOrLoad(ctx, s.cache, cache.Key("thing", actor.WorkspaceID, id), thingCacheTTL,
	func(ctx context.Context) (Thing, error) { return s.dao.GetThing(ctx, actor.WorkspaceID, id) })
// ... after the write commits:
s.cache.Delete(ctx, cache.Key("thing", actor.WorkspaceID, id))
```

- **Only in services**, never in DAOs or handlers. Every `ServiceImpl` has `cache *cache.Cache`; tests pass `nil`, which disables caching.
- **Keys** are `<entity>:<workspace_id>:<id>[:<variant>]` via `cache.Key`. Tenant data always includes the workspace ID.
- **Cache the DAO result** (domain struct), not the HTTP response. Every TTL is a named constant.
- **Delete after the commit**, never inside the transaction, and delete every key the write touched (detail, plus any cached list or aggregate it feeds). A reader can still re-cache an old value in the instant around a write; the TTL bounds how long that lasts, so keep TTLs short for data where staleness hurts.
- **Built in, don't reimplement:**
  - errors (including `pgx.ErrNoRows`) are never cached;
  - each Redis call has a 50ms budget (`CACHE_OP_TIMEOUT`), after which it counts as a miss and the DB answers;
  - concurrent misses on one key share one load (singleflight, per replica);
  - TTLs get 0–10% jitter so keys cached together don't expire together;
  - a circuit breaker (`sony/gobreaker`) skips Redis for 10s after 5 consecutive failures, then lets 2 probes through. Misses and caller cancellations don't count as failures. `Delete` bypasses it so invalidations are never skipped.
- **Redis is not a readiness dependency.** `/readyz` checks Postgres only; a Redis outage degrades to DB reads instead of taking every instance out of the load balancer. A future rate limiter gets its own client and breaker with its own failure policy.

## Migrations and schemas

- One Postgres schema per domain (`CREATE SCHEMA IF NOT EXISTS dispositions;`). `database/schemas/<domain>.sql` is the full current snapshot (used by CI and fresh local DBs).
- Changes go in `migrations/<unix_seconds>_<snake_name>.up.sql` and a matching `.down.sql`, each wrapped in `BEGIN; … COMMIT;`. Update the schema snapshot in the same change.
- `scripts/run_local_migrations.sh` applies `*.up.sql` in version order, records version + sha256 checksum, refuses edited migrations.
- Ask before adding tables/columns the user did not request.

## Config

`config.Load() (Config, error)`: `godotenv.Load()` (missing `.env` OK), then one loader per concern. One file per concern, each owning its struct and its `loadXxxConfig(environment)` and nothing else:

```
config/
├── config.go         # Config{App, HTTP, Database, River, Redis, Observability, Security, Providers, Limits} + Load(): composes the loaders, no parsing
├── app.go            # AppConfig: ENV + Environment* consts, service name/version
├── http.go           # HTTPConfig: PORT, server timeouts, header/body size caps
├── database.go       # DatabaseConfig: DB_* connection, TLS, pool sizes
├── river.go          # RiverConfig: WORKER_ENABLED, queue concurrency, job timeouts
├── redis.go          # RedisConfig: REDIS_* address, TLS, pool
├── observability.go  # ObservabilityConfig: LOG_*, tracing (DD_*/OTEL_*)
├── security.go       # SecurityConfig: TRUSTED_PROXIES, CORS origins, token/session secrets and TTLs, service keys
├── providers.go      # ProvidersConfig: one nested block per 3rd-party API (base URL, key, timeout, XxxEnabled)
├── limits.go         # LimitsConfig: tunable business limits (rate limits, page caps, batch sizes)
└── validation.go     # env readers (required, value, list, boolValue, intInRange, positiveDuration, requiredSecret, requiredURL, oneOf) + validate(cfg) for rules that span blocks
```

- **Placement rule**: a value belongs to the concern that *consumes* it. `PORT` → http; a provider's API key → providers (not security); a secret the API itself signs or verifies with → security. If you can't place it, it's probably a feature block: give it its own file.
- **Blocks never read each other.** A loader gets only `environment` and reads its own env vars. A rule that needs two blocks ("A requires B") goes in `validate(cfg Config) error` in `validation.go`, called last in `Load`.
- **Create a file when its first var arrives.** Don't add empty blocks or stub files; skip the files a project doesn't use (no Redis → no `redis.go`).
- **Consumers take their block, not `Config`**: `database.Connect(ctx, cfg.Database)`, `auth_service.New(db, cfg.Security)`. Only `main.go` sees the whole `Config`.
- `ENV ∈ {development, staging, production}`; stricter rules outside development (https URLs, `DB_SSLMODE=verify-full`, required `TRUSTED_PROXIES`, no console log format).
- Features are flag-gated (`XxxEnabled`): read the flag first, then require the settings it needs. Error messages name the env var.
- Every new var goes into `.env.example` with a comment, grouped under the same concern as its file.
- Keep a `config_test.go` covering defaults and the strict non-development rules.

## Background jobs (River)

- Insert-only `jobs.Enqueuer` (wraps `river.Client[pgx.Tx]`) is shared; `insert` joins the caller's tx when `db.ActiveTx() != nil` so the job commits atomically with the row it refers to.
- `args.go`: one `XxxArgs` struct per job with `Kind() string { return "<domain>.<action>" }` and `InsertOpts()` (queue, `MaxAttempts`, `UniqueOpts{ByArgs: true, ByState: ...}` when duplicates must collapse). One named queue per isolation domain (`const QueueX = "x"`).
- Worker: `type XWorker struct { river.WorkerDefaults[XArgs]; dep XDep }`, `Work(ctx, job) error`, optional `Timeout`. The worker depends on a small interface defined in `jobs/`, implemented by the service. Convert `*ServiceError` with `serviceWorkError`.
- `jobs.StartWorkers(ctx, pool, deps..., zapLogger) (stop func(context.Context), error)` registers workers, queues, periodic jobs (leader-only; `RunOnStart: true` for reconcile sweeps), starts the client. Nil deps skip their workers. Only runs when `cfg.Dispatcher.WorkerEnabled`.
- Jobs must be idempotent: the DB row is the source of truth; a reconcile periodic job re-enqueues anything missed.

## Process lifecycle (main.go)

`main()` → `run() error` (exit 1 on error). In `run`: load config → init zap + `logger.SetBase` + `zap.RedirectStdLog` → start tracer → `signal.NotifyContext(SIGINT, SIGTERM)` → connect DB/Redis with 10s timeouts (defer close) → build router → `runAPI` (http.Server with `ReadHeaderTimeout`, `IdleTimeout`, `MaxHeaderBytes`, graceful `Shutdown` with 20s timeout) → run collected `shutdownHooks` (drain workers) **before** deferred DB/Redis close. `buildVersion` set via `-ldflags "-X main.buildVersion=..."`.

## Third-party clients

`clients/<provider>/client.go`: `Config` struct, `Client` struct, `NewClient(Config) *Client` with defaults (base URL, 30s timeout), plain `net/http`, typed `APIError{StatusCode, Message}`, error bodies capped (`io.LimitReader`, ~4KB). The service depends on a narrow interface the client satisfies. For one-off integrations owned by one domain, keep the client inside the service package (`<provider>_apis.go`).

## Testing

- `go test ./... && go vet ./...` (`make test`).
- Unit tests in-package with hand-written fake structs implementing `Dao`/`Service` (record calls, return canned results). Table-driven with `t.Run`, `t.Parallel()`. `t.Fatalf("fn(%q) = %q, want %q", ...)` style. No mocking frameworks, no assertion libs.
- Handler tests: `gin.SetMode(gin.TestMode)`, `httptest.NewRecorder()`, `gin.CreateTestContext`, set `ctx.Params`/`ctx.Request`, call the handler, decode JSON.
- DB tests named `*_integration_test.go`: `if os.Getenv("TEST_DATABASE_URL") == "" { t.Skip(...) }`, seed with random UUIDs, `defer` cleanup deletes.

## Code style

- Every exported identifier and every package has a doc comment starting with its name. Comments explain *why* (constraints, ordering, races), not *what*.
- Group related interface methods with `// Section.` comments.
- Long signatures: one parameter per line with trailing comma.
- Named constants for limits (`defaultPageSize`, `maxTagNameCharacters`); no magic numbers in logic.
- Deliberate shortcuts carry a `// ponytail: <ceiling>, <upgrade path>` comment.

## Checklists

**New service** (templates in scaffold.md §Service):
1. `services/<name>_service/{init,models,dao,service,server}.go`
2. Permission consts in `authorization/permissions.go` + role policy entry
3. Schema snapshot `database/schemas/<schema>.sql` + migration pair
4. Wire in `main.go`: `New` → `RegisterRoutes` on the right group(s)
5. Config: fields in the matching `config/<concern>.go` (or a new file) + `.env.example`, if it needs settings
6. Caching decision for its read paths, asked with a recommendation (§Caching)
7. Unit test for the non-trivial service logic

**New job**: Args+Kind+InsertOpts in `jobs/args.go` (or `jobs/<feature>.go`), queue const, worker + consumer interface, register in `StartWorkers` (nil-guarded if optional), `Enqueue…` method on `Enqueuer`.

**New endpoint**: request/response types in `models.go` → service method on interface + impl → handler in `server.go` → route + permission in `init.go` → for reads, the caching decision (§Caching): ask the user with a recommendation, then `GetOrLoad` on reads and `Delete` after writes.
