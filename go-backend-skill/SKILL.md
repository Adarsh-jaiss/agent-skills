---
name: go-backend-skill
description: Scaffold or extend a Go backend with a layered service architecture — Gin HTTP, pgx/pgxpool (raw SQL, no ORM), Zap structured logging, River (Postgres-backed) jobs, Redis, env-validated config, per-domain service packages (init/models/dao/service/server), ServiceError error contract, RBAC permission middleware, timestamped SQL migrations. Use when starting a new Go API project "with the same structure" as an existing service of this shape, adding a new service/domain package, a new River job, a new config block, or a migration in such a project.
---

# Go backend skill

Stack: Go 1.25 · gin · jackc/pgx v5 (pgxpool) · go.uber.org/zap · riverqueue/river · redis/go-redis v9 · google/uuid · joho/godotenv · DataDog dd-trace-go v2 (optional) · go-playground/validator via gin binding tags.

No ORM, no DI framework, no codegen. Explicit constructors wired by hand in `main.go`.

Copy-paste templates for every core file live in [references/scaffold.md](references/scaffold.md). Read it when creating a new project or a new service.

## Repository layout

```
<module>/
├── main.go                 # run(): config → logger → tracer → DB → Redis → services → router → serve → drain
├── config/config.go        # Config struct + Load(); env only; validates; never logs, never exits
├── database/
│   ├── database.go         # Connect(ctx, cfg, obs) (*pgxpool.Pool, error)
│   ├── pgxdb/pgxdb.go      # DB handle routing to pool OR active tx; WithinTransaction
│   └── schemas/<domain>.sql# full schema snapshot, one Postgres SCHEMA per domain
├── migrations/<unix>_<name>.{up,down}.sql   # BEGIN; … COMMIT; applied by scripts/run_local_migrations.sh
├── logger/logger.go        # InitLogger, SetBase/Base, WithContext/FromContext, ErrorCategoryField
├── observability/tracing.go# StartTracer (no-op when disabled)
├── middlewares/            # request_logger, access_log, recovery, security_headers, authentication,
│                           # authorization (RequirePermission), service_key (machine-to-machine)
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

## Migrations and schemas

- One Postgres schema per domain (`CREATE SCHEMA IF NOT EXISTS dispositions;`). `database/schemas/<domain>.sql` is the full current snapshot (used by CI and fresh local DBs).
- Changes go in `migrations/<unix_seconds>_<snake_name>.up.sql` and a matching `.down.sql`, each wrapped in `BEGIN; … COMMIT;`. Update the schema snapshot in the same change.
- `scripts/run_local_migrations.sh` applies `*.up.sql` in version order, records version + sha256 checksum, refuses edited migrations.
- Ask before adding tables/columns the user did not request.

## Config

- `config.Load() (Config, error)`: `godotenv.Load()` (missing `.env` OK) then read env. One nested struct per concern (`DatabaseConfig`, `RedisConfig`, `XxxConfig`), each with a `loadXxxConfig(environment, ...)` function.
- Helpers: `required`, `value(key, fallback)`, `boolValue`, `intInRange`, `positiveDuration`, `optionalUUID`, `requiredSecret(key, minBytes)`, `requiredURL`, `oneOf`.
- `ENV ∈ {development, staging, production}`; stricter rules outside development (https URLs, `DB_SSLMODE=verify-full`, required `TRUSTED_PROXIES`, no console log format).
- Features are flag-gated (`XxxEnabled`) and validated for coherent combinations ("A requires B"). Error messages name the env var.
- Every new var goes into `.env.example` with a comment.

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
5. Config block + `.env.example` if it needs settings
6. Unit test for the non-trivial service logic

**New job**: Args+Kind+InsertOpts in `jobs/args.go` (or `jobs/<feature>.go`), queue const, worker + consumer interface, register in `StartWorkers` (nil-guarded if optional), `Enqueue…` method on `Enqueuer`.

**New endpoint**: request/response types in `models.go` → service method on interface + impl → handler in `server.go` → route + permission in `init.go`.
