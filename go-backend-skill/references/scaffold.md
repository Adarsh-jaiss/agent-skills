# Scaffold templates

Replace `<module>` with the Go module name and `thing`/`Thing` with the domain noun. These templates are trimmed versions of the real samora-be files. Keep the shape and drop features the new project doesn't need.

## Contents
- [go.mod deps](#gomod-deps)
- [models/](#models)
- [logger/logger.go](#loggerloggergo)
- [utils/response.go](#utilsresponsego)
- [database/database.go](#databasedatabasego)
- [database/pgxdb/pgxdb.go](#databasepgxdbpgxdbgo)
- [config/](#config)
- [middlewares/](#middlewares)
- [main.go](#maingo)
- [Service package](#service-package)
- [jobs/](#jobs)
- [Migration + schema](#migration--schema)
- [Tests](#tests)
- [Makefile / Dockerfile](#makefile--dockerfile)
- [Logging rules](#logging-rules)

---

## go.mod deps

```
github.com/gin-gonic/gin
github.com/gin-contrib/cors
github.com/jackc/pgx/v5
github.com/redis/go-redis/v9
github.com/riverqueue/river
github.com/riverqueue/river/riverdriver/riverpgxv5
github.com/google/uuid
github.com/joho/godotenv
go.uber.org/zap
go.uber.org/zap/exp            # zapslog bridge for River's slog logger
github.com/DataDog/dd-trace-go/v2 (+ contrib/gin-gonic/gin, contrib/jackc/pgx.v5)  # optional
```

---

## models/

```go
// models/service_error.go
package models

import "go.uber.org/zap"

// ServiceError carries a client-safe message and an internal cause across
// service boundaries. The cause must never be written to an HTTP response.
type ServiceError struct {
	Code    int
	Message string
	Error   error
	Details map[string]interface{}
	Fields  []zap.Field
}

func NewServiceError(code int, message string, err error, fields ...zap.Field) *ServiceError {
	return &ServiceError{Code: code, Message: message, Error: err, Fields: fields}
}

func NewServiceErrorWithDetails(code int, message string, details map[string]interface{}, err error, fields ...zap.Field) *ServiceError {
	return &ServiceError{Code: code, Message: message, Error: err, Details: details, Fields: fields}
}
```

```go
// models/base_model.go
package models

import "time"

type BaseModel struct {
	CreatedAt time.Time  `json:"created_at" db:"created_at"`
	UpdatedAt time.Time  `json:"updated_at" db:"updated_at"`
	DeletedAt *time.Time `json:"deleted_at,omitempty" db:"deleted_at"`
}
```

---

## logger/logger.go

```go
package logger

import (
	"context"
	"errors"
	"net"
	"os"
	"strings"
	"sync/atomic"
	"time"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgconn"
	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
)

type contextKey struct{}

var (
	base atomic.Pointer[zap.Logger]
	nop  = zap.NewNop()
)

func SetBase(l *zap.Logger) { if l != nil { base.Store(l) } }

// Base never returns nil.
func Base() *zap.Logger {
	if l := base.Load(); l != nil {
		return l
	}
	return nop
}

func IsConfigured() bool { return base.Load() != nil }

type Config struct {
	Env, Level, Format, ServiceName, Version string // Format: auto|console|json
	Sampling                                 bool   // applies below Warn only
}

func InitLogger(cfg Config) *zap.Logger {
	localDev := strings.EqualFold(cfg.Env, "development")
	level := zap.NewAtomicLevel()
	if err := level.UnmarshalText([]byte(cfg.Level)); err != nil {
		level.SetLevel(zap.InfoLevel)
	}
	enc := zapcore.EncoderConfig{
		TimeKey: "timestamp", LevelKey: "level", NameKey: "logger", CallerKey: "caller",
		FunctionKey: zapcore.OmitKey, MessageKey: "message", StacktraceKey: "stacktrace",
		LineEnding: zapcore.DefaultLineEnding, EncodeTime: zapcore.ISO8601TimeEncoder,
		EncodeLevel: zapcore.LowercaseLevelEncoder, EncodeCaller: zapcore.ShortCallerEncoder,
		EncodeDuration: zapcore.MillisDurationEncoder,
	}
	var encoder zapcore.Encoder = zapcore.NewJSONEncoder(enc)
	if cfg.Format == "console" || (cfg.Format == "auto" && localDev) {
		encoder = zapcore.NewConsoleEncoder(enc)
	}
	out := zapcore.AddSync(os.Stdout)
	var core zapcore.Core
	if cfg.Sampling && !localDev {
		low := zap.LevelEnablerFunc(func(l zapcore.Level) bool { return level.Enabled(l) && l < zap.WarnLevel })
		high := zap.LevelEnablerFunc(func(l zapcore.Level) bool { return level.Enabled(l) && l >= zap.WarnLevel })
		core = zapcore.NewTee(
			zapcore.NewSamplerWithOptions(zapcore.NewCore(encoder.Clone(), out, low), time.Second, 100, 100),
			zapcore.NewCore(encoder.Clone(), out, high),
		)
	} else {
		core = zapcore.NewCore(encoder, out, level)
	}
	l := zap.New(core, zap.AddCaller(), zap.AddStacktrace(zap.DPanicLevel))
	if !localDev {
		host, _ := os.Hostname()
		l = l.With(zap.String("service", cfg.ServiceName), zap.String("env", cfg.Env),
			zap.String("version", cfg.Version), zap.String("host", host))
	}
	return l
}

func WithContext(ctx context.Context, l *zap.Logger) context.Context {
	return context.WithValue(ctx, contextKey{}, l)
}

// FromContext never returns nil; falls back to Base().
func FromContext(ctx context.Context) *zap.Logger {
	if ctx != nil {
		if l, ok := ctx.Value(contextKey{}).(*zap.Logger); ok && l != nil {
			return l
		}
	}
	return Base()
}

// ErrorCategoryField returns a low-cardinality category or zap.Skip().
func ErrorCategoryField(err error) zap.Field {
	if err == nil {
		return zap.Skip()
	}
	switch {
	case errors.Is(err, context.Canceled):
		return zap.String("error_category", "canceled")
	case errors.Is(err, context.DeadlineExceeded):
		return zap.String("error_category", "timeout")
	case errors.Is(err, pgx.ErrNoRows):
		return zap.String("error_category", "database")
	}
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) {
		return zap.String("error_category", "database")
	}
	var netErr net.Error
	if errors.As(err, &netErr) {
		if netErr.Timeout() {
			return zap.String("error_category", "timeout")
		}
		return zap.String("error_category", "network")
	}
	return zap.Skip()
}
```

---

## utils/response.go

```go
package utils

// LogServiceError is the single logging boundary for a ServiceError.
func LogServiceError(c *gin.Context, serviceErr *models.ServiceError) {
	if serviceErr == nil {
		return
	}
	fields := append([]zap.Field{
		zap.Int("status_code", serviceErr.Code),
		zap.String("client_message", serviceErr.Message),
	}, serviceErr.Fields...)
	if serviceErr.Error != nil {
		fields = append(fields, zap.Error(serviceErr.Error), logger.ErrorCategoryField(serviceErr.Error))
	}
	ctx := context.Background()
	if c != nil && c.Request != nil {
		ctx = c.Request.Context()
	}
	if serviceErr.Code >= http.StatusInternalServerError {
		logger.FromContext(ctx).Error("request failed", fields...)
		return
	}
	logger.FromContext(ctx).Warn("request rejected", fields...)
}

// RespondError logs once and writes only the client-safe message. A 5xx caused
// by the client abandoning the request is reported as 408 so it doesn't page.
func RespondError(c *gin.Context, serviceErr *models.ServiceError) {
	if serviceErr == nil {
		return
	}
	if serviceErr.Code >= 500 && errors.Is(serviceErr.Error, context.Canceled) &&
		errors.Is(c.Request.Context().Err(), context.Canceled) {
		cp := *serviceErr
		cp.Code, cp.Message, cp.Details = http.StatusRequestTimeout, "The request was canceled.", nil
		serviceErr = &cp
	}
	LogServiceError(c, serviceErr)
	body := gin.H{"error": serviceErr.Message, "message": serviceErr.Message}
	if serviceErr.Details != nil {
		body["details"] = serviceErr.Details
	}
	if id, ok := c.Get("request_id"); ok {
		body["request_id"] = id
	}
	c.JSON(serviceErr.Code, body)
}
```

Also in `utils/`:
- `auth_context.go`: `GetUserIdFromContext`, `GetWorkspaceIDFromContext`, … — read a `uuid.UUID` from gin ctx, on failure `RespondError` (401/403) and return `uuid.Nil`. `GetWorkspaceActor(c) (authorization.Actor, bool)`.
- `path_params.go`: `ParsePathUUID(c, param, resource, component) (uuid.UUID, bool)` → 400 `"Invalid <resource> ID."`.
- `json_decode.go`: `DecodeStrictJSON(payload, target)` (DisallowUnknownFields + reject trailing values).

---

## database/database.go

```go
// Package database creates the process PostgreSQL connection pool.
package database

// Connect creates and verifies a pool. The caller owns and closes it.
func Connect(ctx context.Context, cfg config.DatabaseConfig) (*pgxpool.Pool, error) {
	q := url.Values{}
	if cfg.SSLMode != "" {
		q.Set("sslmode", cfg.SSLMode)
	}
	dsn := (&url.URL{
		Scheme: "postgres", User: url.UserPassword(cfg.User, cfg.Password),
		Host: net.JoinHostPort(cfg.Host, strconv.Itoa(int(cfg.Port))), Path: cfg.Name, RawQuery: q.Encode(),
	}).String()
	poolCfg, err := pgxpool.ParseConfig(dsn)
	if err != nil {
		return nil, fmt.Errorf("parse database config: %w", err)
	}
	poolCfg.MaxConns, poolCfg.MinConns = cfg.MaxConns, cfg.MinConns
	pool, err := pgxpool.NewWithConfig(ctx, poolCfg) // or pgxtrace.NewPoolWithConfig when tracing
	if err != nil {
		return nil, fmt.Errorf("create database pool: %w", err)
	}
	if err := pool.Ping(ctx); err != nil {
		pool.Close()
		return nil, fmt.Errorf("ping database: %w", err)
	}
	logger.FromContext(ctx).Info("database connection pool initialized",
		zap.String("db_host", cfg.Host), zap.String("db_name", cfg.Name))
	return pool, nil
}
```

---

## database/pgxdb/pgxdb.go

Use when a DAO method must run inside a caller's transaction, or a job must be enqueued atomically with a write.

```go
// Package pgxdb provides a transaction-aware PostgreSQL query handle.
package pgxdb

type DB struct {
	pool *pgxpool.Pool
	tx   pgx.Tx
}

func New(pool *pgxpool.Pool) *DB { return &DB{pool: pool} }

func (db *DB) ActiveTx() pgx.Tx { if db == nil { return nil }; return db.tx }

func (db *DB) Exec(ctx context.Context, q string, args ...any) (pgconn.CommandTag, error) {
	if db.tx != nil { return db.tx.Exec(ctx, q, args...) }
	return db.pool.Exec(ctx, q, args...)
}
func (db *DB) Query(ctx context.Context, q string, args ...any) (pgx.Rows, error) {
	if db.tx != nil { return db.tx.Query(ctx, q, args...) }
	return db.pool.Query(ctx, q, args...)
}
func (db *DB) QueryRow(ctx context.Context, q string, args ...any) pgx.Row {
	if db.tx != nil { return db.tx.QueryRow(ctx, q, args...) }
	return db.pool.QueryRow(ctx, q, args...)
}

// WithinTransaction owns commit/rollback; nested calls become savepoints.
func (db *DB) WithinTransaction(ctx context.Context, opts pgx.TxOptions, op func(*DB) error) error {
	var tx pgx.Tx
	var err error
	if db.tx != nil {
		tx, err = db.tx.Begin(ctx)
	} else {
		tx, err = db.pool.BeginTx(ctx, opts)
	}
	if err != nil {
		return fmt.Errorf("begin transaction: %w", err)
	}
	defer func() { _ = tx.Rollback(ctx) }()
	if err := op(&DB{pool: db.pool, tx: tx}); err != nil {
		return err
	}
	if err := tx.Commit(ctx); err != nil {
		return fmt.Errorf("commit transaction: %w", err)
	}
	return nil
}
```

---

## config/

One file per concern (layout and placement rules in SKILL.md §Config). Each file owns its struct and loader; `config.go` only composes.

### config.go

```go
// Package config loads and validates process configuration from environment
// variables. It performs no logging and never terminates the process.
package config

type Config struct {
	App           AppConfig
	HTTP          HTTPConfig
	Database      DatabaseConfig
	River         RiverConfig
	Redis         RedisConfig
	Observability ObservabilityConfig
	Security      SecurityConfig
	Providers     ProvidersConfig
	Limits        LimitsConfig
}

func (c Config) IsDevelopment() bool { return c.App.Environment == EnvironmentDevelopment }

func Load() (Config, error) {
	if err := godotenv.Load(); err != nil && !errors.Is(err, os.ErrNotExist) {
		return Config{}, fmt.Errorf("load .env: %w", err)
	}
	var cfg Config
	var err error
	if cfg.App, err = loadAppConfig(); err != nil {
		return Config{}, err
	}
	env := cfg.App.Environment
	if cfg.HTTP, err = loadHTTPConfig(); err != nil {
		return Config{}, err
	}
	if cfg.Database, err = loadDatabaseConfig(env); err != nil {
		return Config{}, err
	}
	// ... one line per block, same shape
	if cfg.Providers, err = loadProvidersConfig(env); err != nil {
		return Config{}, err
	}
	return cfg, validate(cfg)
}
```

### app.go

```go
const (
	EnvironmentDevelopment = "development"
	EnvironmentStaging     = "staging"
	EnvironmentProduction  = "production"
)

type AppConfig struct {
	Environment string
}

func loadAppConfig() (AppConfig, error) {
	environment, err := required("ENV")
	if err != nil {
		return AppConfig{}, err
	}
	environment = strings.ToLower(environment)
	if !oneOf(environment, EnvironmentDevelopment, EnvironmentStaging, EnvironmentProduction) {
		return AppConfig{}, errors.New("ENV must be development, staging, or production")
	}
	return AppConfig{Environment: environment}, nil
}
```

### database.go (every concern file has this shape)

```go
type DatabaseConfig struct {
	Host, User, Password, Name, SSLMode string
	Port                                uint16
	MaxConns, MinConns                  int32
}

func loadDatabaseConfig(environment string) (DatabaseConfig, error) {
	var cfg DatabaseConfig
	var err error
	if cfg.Host, err = required("DB_HOST"); err != nil {
		return cfg, err
	}
	// ... DB_USER, DB_PASSWORD, DB_NAME, DB_PORT, pool sizes
	cfg.SSLMode = value("DB_SSLMODE", "disable")
	if environment != EnvironmentDevelopment && cfg.SSLMode != "verify-full" {
		return cfg, errors.New("DB_SSLMODE must be verify-full outside development")
	}
	return cfg, nil
}
```

### providers.go

```go
// ProvidersConfig holds one block per third-party API.
type ProvidersConfig struct {
	Thing ThingConfig
}

type ThingConfig struct {
	Enabled bool
	BaseURL string
	APIKey  string
	Timeout time.Duration
}

func loadProvidersConfig(environment string) (ProvidersConfig, error) {
	thing, err := loadThingConfig(environment)
	return ProvidersConfig{Thing: thing}, err
}

// loadThingConfig: feature flag first, then the settings it requires.
func loadThingConfig(environment string) (ThingConfig, error) {
	enabled, err := boolValue("THING_ENABLED", false)
	if err != nil || !enabled {
		return ThingConfig{}, err
	}
	apiKey, err := required("THING_API_KEY")
	if err != nil {
		return ThingConfig{}, errors.New("THING_ENABLED requires THING_API_KEY")
	}
	baseURL, err := requiredURL("THING_BASE_URL", environment)
	if err != nil {
		return ThingConfig{}, err
	}
	timeout, err := positiveDuration("THING_TIMEOUT", value("THING_TIMEOUT", "30s"))
	if err != nil {
		return ThingConfig{}, err
	}
	return ThingConfig{Enabled: true, BaseURL: baseURL, APIKey: apiKey, Timeout: timeout}, nil
}
```

### validation.go

```go
// validate holds rules that span blocks. Single-block rules stay in their loader.
func validate(cfg Config) error {
	if cfg.Providers.Thing.Enabled && !cfg.River.WorkerEnabled {
		return errors.New("THING_ENABLED requires WORKER_ENABLED")
	}
	return nil
}

func required(key string) (string, error) {
	v := strings.TrimSpace(os.Getenv(key))
	if v == "" {
		return "", fmt.Errorf("%s is required", key)
	}
	return v, nil
}

func value(key, fallback string) string {
	if v := strings.TrimSpace(os.Getenv(key)); v != "" {
		return v
	}
	return fallback
}

// list splits a comma-separated variable, dropping blanks.
func list(key string) []string {
	out := make([]string, 0)
	for _, part := range strings.Split(os.Getenv(key), ",") {
		if part = strings.TrimSpace(part); part != "" {
			out = append(out, part)
		}
	}
	return out
}

func boolValue(key string, fallback bool) (bool, error) {
	raw := strings.TrimSpace(os.Getenv(key))
	if raw == "" {
		return fallback, nil
	}
	v, err := strconv.ParseBool(raw)
	if err != nil {
		return false, fmt.Errorf("%s must be a boolean: %w", key, err)
	}
	return v, nil
}

func intInRange(key, raw string, min, max int) (int, error) {
	v, err := strconv.Atoi(strings.TrimSpace(raw))
	if err != nil || v < min || v > max {
		return 0, fmt.Errorf("%s must be an integer between %d and %d", key, min, max)
	}
	return v, nil
}

func positiveDuration(key, raw string) (time.Duration, error) {
	v, err := time.ParseDuration(strings.TrimSpace(raw))
	if err != nil || v <= 0 {
		return 0, fmt.Errorf("%s must be a positive duration", key)
	}
	return v, nil
}

// requiredURL rejects non-https URLs outside development.
func requiredURL(key, environment string) (string, error) {
	raw, err := required(key)
	if err != nil {
		return "", err
	}
	u, err := url.Parse(raw)
	if err != nil || u.Host == "" || (u.Scheme != "https" && u.Scheme != "http") {
		return "", fmt.Errorf("%s must be an absolute http(s) URL", key)
	}
	if environment != EnvironmentDevelopment && u.Scheme != "https" {
		return "", fmt.Errorf("%s must use https outside development", key)
	}
	return raw, nil
}

func oneOf(v string, allowed ...string) bool { return slices.Contains(allowed, v) }
```

---

## middlewares/

```go
// request_logger.go — first logging middleware. Assigns/propagates X-Request-ID,
// injects a child logger (request_id, method, route, client_ip [+ dd trace ids]).
func RequestLogger(base *zap.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		id := strings.TrimSpace(c.GetHeader("X-Request-ID"))
		if !isValidRequestID(id) { // ASCII [A-Za-z0-9-_.:], <=128
			id = uuid.NewString()
		}
		route := c.FullPath()
		if route == "" {
			route = "unmatched"
		}
		l := base.With(zap.String("request_id", id), zap.String("method", c.Request.Method),
			zap.String("route", route), zap.String("client_ip", c.ClientIP()))
		c.Request = c.Request.WithContext(logger.WithContext(c.Request.Context(), l))
		c.Set("request_id", id)
		c.Writer.Header().Set("X-Request-ID", id)
		c.Next()
	}
}

// access_log.go — exactly one line per request: status_code, latency_ms,
// response_bytes. Skips /healthz,/readyz. Never logs bodies or query strings.
// 5xx/panic → Error, 4xx → Warn, else Info.

// recovery.go — logs panic+stack once via request logger, sets "recovered_panic",
// returns 500 {"error","request_id"} if nothing written yet.

// security_headers.go — nosniff, X-Frame-Options DENY, Referrer-Policy no-referrer,
// CSP default-src 'none', HSTS when not development.

// authentication.go
func AuthenticationMiddleware(auth AccessAuthenticator) gin.HandlerFunc   // Bearer → user_id/session_id
func WorkspaceAccessMiddleware(authz WorkspaceAuthorizer) gin.HandlerFunc // :workspace_id → workspace_id, workspace_role, Actor
func abortServiceError(c *gin.Context, e *models.ServiceError) { c.Abort(); utils.RespondError(c, e) }
func enrichRequestLogger(c *gin.Context, fields ...zap.Field) {
	l := logger.FromContext(c.Request.Context()).With(fields...)
	c.Request = c.Request.WithContext(logger.WithContext(c.Request.Context(), l))
}

// authorization.go
func RequirePermission(p authorization.Permission) gin.HandlerFunc        // 403 if role lacks p
func RequireAnyPermission(ps ...authorization.Permission) gin.HandlerFunc

// service_key.go — machine-to-machine
func AgentServiceKeyAuth(key string) (gin.HandlerFunc, error) {
	if key == "" {
		return nil, errors.New("service key is required")
	}
	want := sha256.Sum256([]byte(key))
	return func(c *gin.Context) {
		got := sha256.Sum256([]byte(c.GetHeader("X-Service-Key")))
		if subtle.ConstantTimeCompare(want[:], got[:]) != 1 {
			c.Abort()
			utils.RespondError(c, models.NewServiceError(http.StatusUnauthorized, "Authentication required",
				errors.New("missing or invalid service key"), zap.String("component", "service_key_authentication")))
			return
		}
		c.Next()
	}, nil
}
```

---

## main.go

```go
// Package main initializes the API process and owns the lifecycle of its
// shared infrastructure clients, HTTP router, and graceful shutdown.
package main

const (
	dependencyConnectTimeout = 10 * time.Second
	readinessTimeout         = 2 * time.Second
	readHeaderTimeout        = 10 * time.Second
	idleTimeout              = 60 * time.Second
	shutdownTimeout          = 20 * time.Second
	maxHeaderBytes           = 1 << 20
)

var buildVersion = "dev" // -ldflags "-X main.buildVersion=..."

type appDependencies struct {
	config          config.Config
	zapLogger       *zap.Logger
	database        *pgxpool.Pool
	redisClient     *redis.Client
	readinessChecks []func(context.Context) error
}

func main() {
	if err := run(); err != nil {
		if logger.IsConfigured() {
			logger.Base().Error("application stopped", zap.Error(err))
		} else {
			log.Printf("FATAL: application stopped with error: %v", err)
		}
		os.Exit(1)
	}
}

func run() error {
	cfg, err := config.Load()
	if err != nil {
		return fmt.Errorf("load configuration: %w", err)
	}
	zapLogger := logger.InitLogger(logger.Config{Env: cfg.Environment, Level: cfg.Logging.Level,
		Format: cfg.Logging.Format, Sampling: cfg.Logging.Sampling,
		ServiceName: cfg.Observability.Service, Version: buildVersion})
	defer func() { _ = zapLogger.Sync() }()
	logger.SetBase(zapLogger)
	defer zap.RedirectStdLog(zapLogger)()
	defer observability.StartTracer(cfg.Observability, cfg.Environment)()

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	connectCtx, cancel := context.WithTimeout(ctx, dependencyConnectTimeout)
	db, err := database.Connect(connectCtx, cfg.Database)
	cancel()
	if err != nil {
		return fmt.Errorf("connect database: %w", err)
	}
	defer db.Close()

	redisClient := redis.NewClient(&redis.Options{Addr: cfg.Redis.Addr, Password: cfg.Redis.Password, DB: cfg.Redis.DB})
	pingCtx, cancel := context.WithTimeout(ctx, dependencyConnectTimeout)
	err = redisClient.Ping(pingCtx).Err()
	cancel()
	if err != nil {
		_ = redisClient.Close()
		return fmt.Errorf("connect redis: %w", err)
	}
	defer redisClient.Close()

	deps := appDependencies{config: cfg, zapLogger: zapLogger, database: db, redisClient: redisClient,
		readinessChecks: []func(context.Context) error{db.Ping,
			func(ctx context.Context) error { return redisClient.Ping(ctx).Err() }}}

	var shutdownHooks []func(context.Context)
	router, err := newRouter(ctx, deps, &shutdownHooks)
	if err != nil {
		return fmt.Errorf("configure router: %w", err)
	}
	apiErr := runAPI(ctx, router, cfg.Port)
	// HTTP stopped; drain workers before deferred DB/Redis close.
	for _, hook := range shutdownHooks {
		drainCtx, cancel := context.WithTimeout(context.Background(), shutdownTimeout)
		hook(drainCtx)
		cancel()
	}
	return apiErr
}

func newRouter(ctx context.Context, deps appDependencies, onShutdown *[]func(context.Context)) (*gin.Engine, error) {
	if deps.config.IsDevelopment() {
		gin.SetMode(gin.DebugMode)
	} else {
		gin.SetMode(gin.ReleaseMode)
	}
	if err := validation.Register(); err != nil {
		return nil, fmt.Errorf("register request validators: %w", err)
	}
	router := gin.New()
	if err := router.SetTrustedProxies(deps.config.HTTP.TrustedProxies); err != nil {
		return nil, fmt.Errorf("set trusted proxies: %w", err)
	}
	router.Use(cors.New(cors.Config{ /* AllowOrigins from config, AllowCredentials, MaxAge 12h */ }))
	router.Use(
		middlewares.RequestLogger(deps.zapLogger),
		middlewares.AccessLog(),
		middlewares.Recovery(),
		middlewares.SecurityHeaders(!deps.config.IsDevelopment()),
	)

	router.GET("/healthz", func(c *gin.Context) { c.JSON(http.StatusOK, gin.H{"status": "ok"}) })
	router.GET("/readyz", func(c *gin.Context) {
		rctx, cancel := context.WithTimeout(c.Request.Context(), readinessTimeout)
		defer cancel()
		for _, check := range deps.readinessChecks {
			if err := check(rctx); err != nil {
				c.JSON(http.StatusServiceUnavailable, gin.H{"status": "unavailable"})
				return
			}
		}
		c.JSON(http.StatusOK, gin.H{"status": "ready"})
	})

	authService, authServer := auth_service.New(deps.database, deps.redisClient, deps.config.Auth)
	publicAuth := router.Group("/v2/auth")
	protectedV2 := router.Group("/v2")
	protectedV2.Use(middlewares.AuthenticationMiddleware(authService))
	workspaceV2 := protectedV2.Group("/workspaces/:workspace_id")
	workspaceV2.Use(middlewares.WorkspaceAccessMiddleware(authService))
	auth_service.RegisterRoutes(publicAuth, protectedV2, workspaceV2, authServer)

	enqueuer, err := jobs.NewEnqueuer(deps.database, deps.zapLogger)
	if err != nil {
		return nil, fmt.Errorf("initialize job enqueuer: %w", err)
	}

	thingService, thingServer := thing_service.New(deps.database, enqueuer)
	thing_service.RegisterRoutes(workspaceV2, thingServer)

	if deps.config.Dispatcher.WorkerEnabled {
		stopWorkers, err := jobs.StartWorkers(ctx, deps.database, thingService, deps.zapLogger)
		if err != nil {
			return nil, fmt.Errorf("start background workers: %w", err)
		}
		*onShutdown = append(*onShutdown, stopWorkers)
	}
	return router, nil
}

func runAPI(ctx context.Context, router *gin.Engine, port int) error {
	server := &http.Server{Addr: fmt.Sprintf(":%d", port), Handler: router,
		ReadHeaderTimeout: readHeaderTimeout, IdleTimeout: idleTimeout, MaxHeaderBytes: maxHeaderBytes}
	serverErr := make(chan error, 1)
	go func() {
		logger.Base().Info("API server starting", zap.String("address", server.Addr))
		err := server.ListenAndServe()
		if errors.Is(err, http.ErrServerClosed) {
			err = nil
		}
		serverErr <- err
	}()
	select {
	case err := <-serverErr:
		if err != nil {
			return fmt.Errorf("serve API: %w", err)
		}
		return nil
	case <-ctx.Done():
		sctx, cancel := context.WithTimeout(context.Background(), shutdownTimeout)
		defer cancel()
		if err := server.Shutdown(sctx); err != nil {
			_ = server.Close()
			return fmt.Errorf("shut down API server: %w", err)
		}
		return <-serverErr
	}
}
```

---

## Service package

### init.go
```go
// Package thing_service manages workspace things.
package thing_service

// New constructs the thing service and its HTTP server.
func New(database *pgxpool.Pool) (Service, *Server) {
	service := NewService(NewDao(database))
	return service, NewServer(service)
}

// RegisterRoutes mounts thing routes on the validated workspace group.
func RegisterRoutes(workspace *gin.RouterGroup, server *Server) {
	read := middlewares.RequirePermission(authorization.ThingsRead)
	write := middlewares.RequirePermission(authorization.ThingsWrite)

	things := workspace.Group("/things")
	{
		things.POST("", write, server.CreateThing)
		things.GET("", read, server.ListThings)
		things.GET("/:thing_id", read, server.GetThing)
		things.PUT("/:thing_id", write, server.UpdateThing)
		things.DELETE("/:thing_id", write, server.DeleteThing)
	}
}
```

### models.go
```go
package thing_service

// Thing is a workspace-scoped thing.
type Thing struct {
	ID          uuid.UUID `json:"id" db:"id"`
	WorkspaceID uuid.UUID `json:"workspace_id" db:"workspace_id"`
	Name        string    `json:"name" db:"name"`
	models.BaseModel
}

// CreateThingRequest creates a thing.
type CreateThingRequest struct {
	Name string `json:"name" binding:"required"`
}

// UpdateThingRequest updates a thing. Pointer fields are optional.
type UpdateThingRequest struct {
	Name *string `json:"name"`
}

// ThingListResponse is one page of things.
type ThingListResponse struct {
	Things      []Thing `json:"things"`
	TotalCount  int     `json:"total_count"`
	Page        int     `json:"page"`
	PageSize    int     `json:"page_size"`
	TotalPages  int     `json:"total_pages"`
	HasNext     bool    `json:"has_next"`
	HasPrevious bool    `json:"has_previous"`
}
```

### dao.go
```go
package thing_service

var ErrThingNameTaken = errors.New("thing name already exists in workspace")

// Dao defines thing persistence operations.
type Dao interface {
	CreateThing(ctx context.Context, workspaceID uuid.UUID, name string) (*Thing, error)
	GetThing(ctx context.Context, workspaceID, thingID uuid.UUID) (*Thing, error)
	ListThings(ctx context.Context, workspaceID uuid.UUID, limit, offset int) ([]Thing, int, error)
	SoftDeleteThing(ctx context.Context, workspaceID, thingID uuid.UUID) error
}

// DaoImpl persists things with PostgreSQL.
type DaoImpl struct {
	db *pgxpool.Pool
}

// NewDao creates the thing data-access layer.
func NewDao(db *pgxpool.Pool) Dao {
	return &DaoImpl{db: db}
}

// CreateThing inserts a thing.
func (d *DaoImpl) CreateThing(ctx context.Context, workspaceID uuid.UUID, name string) (*Thing, error) {
	var t Thing
	err := d.db.QueryRow(ctx, `
		INSERT INTO things.things (workspace_id, name)
		VALUES ($1, $2)
		RETURNING id, workspace_id, name, created_at, updated_at, deleted_at
	`, workspaceID, name).Scan(&t.ID, &t.WorkspaceID, &t.Name, &t.CreatedAt, &t.UpdatedAt, &t.DeletedAt)
	if err != nil {
		var pgErr *pgconn.PgError
		if errors.As(err, &pgErr) && pgErr.Code == "23505" {
			return nil, ErrThingNameTaken
		}
		return nil, fmt.Errorf("insert thing: %w", err)
	}
	return &t, nil
}

// GetThing returns pgx.ErrNoRows when missing.
func (d *DaoImpl) GetThing(ctx context.Context, workspaceID, thingID uuid.UUID) (*Thing, error) {
	var t Thing
	err := d.db.QueryRow(ctx, `
		SELECT id, workspace_id, name, created_at, updated_at, deleted_at
		  FROM things.things
		 WHERE id = $1 AND workspace_id = $2 AND deleted_at IS NULL
	`, thingID, workspaceID).Scan(&t.ID, &t.WorkspaceID, &t.Name, &t.CreatedAt, &t.UpdatedAt, &t.DeletedAt)
	if err != nil {
		return nil, err
	}
	return &t, nil
}

// ListThings counts and pages in one read-only snapshot so they agree.
func (d *DaoImpl) ListThings(ctx context.Context, workspaceID uuid.UUID, limit, offset int) ([]Thing, int, error) {
	tx, err := d.db.BeginTx(ctx, pgx.TxOptions{IsoLevel: pgx.RepeatableRead, AccessMode: pgx.ReadOnly})
	if err != nil {
		return nil, 0, fmt.Errorf("begin list things transaction: %w", err)
	}
	defer func() { _ = tx.Rollback(ctx) }()

	var total int
	if err := tx.QueryRow(ctx, `
		SELECT COUNT(*) FROM things.things WHERE workspace_id = $1 AND deleted_at IS NULL
	`, workspaceID).Scan(&total); err != nil {
		return nil, 0, fmt.Errorf("count things: %w", err)
	}
	rows, err := tx.Query(ctx, `
		SELECT id, workspace_id, name, created_at, updated_at, deleted_at
		  FROM things.things
		 WHERE workspace_id = $1 AND deleted_at IS NULL
		 ORDER BY created_at DESC, id DESC
		 LIMIT $2 OFFSET $3
	`, workspaceID, limit, offset)
	if err != nil {
		return nil, 0, fmt.Errorf("query things: %w", err)
	}
	defer rows.Close()
	out := make([]Thing, 0)
	for rows.Next() {
		var t Thing
		if err := rows.Scan(&t.ID, &t.WorkspaceID, &t.Name, &t.CreatedAt, &t.UpdatedAt, &t.DeletedAt); err != nil {
			return nil, 0, fmt.Errorf("scan thing: %w", err)
		}
		out = append(out, t)
	}
	if err := rows.Err(); err != nil {
		return nil, 0, fmt.Errorf("iterate things: %w", err)
	}
	if err := tx.Commit(ctx); err != nil {
		return nil, 0, fmt.Errorf("commit list things transaction: %w", err)
	}
	return out, total, nil
}

// SoftDeleteThing returns pgx.ErrNoRows when nothing was deleted.
func (d *DaoImpl) SoftDeleteThing(ctx context.Context, workspaceID, thingID uuid.UUID) error {
	tag, err := d.db.Exec(ctx, `
		UPDATE things.things SET deleted_at = NOW(), updated_at = NOW()
		 WHERE id = $1 AND workspace_id = $2 AND deleted_at IS NULL
	`, thingID, workspaceID)
	if err != nil {
		return fmt.Errorf("soft delete thing: %w", err)
	}
	if tag.RowsAffected() == 0 {
		return pgx.ErrNoRows
	}
	return nil
}
```

### service.go
```go
package thing_service

const (
	defaultPageSize     = 20
	maxPageSize         = 100
	maxPage             = 10000
	maxThingNameLength  = 120
)

// Service defines thing business operations.
type Service interface {
	CreateThing(ctx context.Context, workspaceID uuid.UUID, req CreateThingRequest) (*Thing, *models.ServiceError)
	GetThing(ctx context.Context, workspaceID, thingID uuid.UUID) (*Thing, *models.ServiceError)
	ListThings(ctx context.Context, workspaceID uuid.UUID, page, pageSize int) (*ThingListResponse, *models.ServiceError)
	DeleteThing(ctx context.Context, workspaceID, thingID uuid.UUID) *models.ServiceError
}

// ServiceImpl implements Service with a Dao.
type ServiceImpl struct {
	dao Dao
}

// NewService creates the thing business service.
func NewService(dao Dao) Service {
	return &ServiceImpl{dao: dao}
}

// CreateThing validates and creates a thing.
func (s *ServiceImpl) CreateThing(ctx context.Context, workspaceID uuid.UUID, req CreateThingRequest) (*Thing, *models.ServiceError) {
	name := strings.TrimSpace(req.Name)
	if name == "" || utf8.RuneCountInString(name) > maxThingNameLength {
		return nil, models.NewServiceError(http.StatusBadRequest, "Name must be 1 to 120 characters.", nil)
	}
	thing, err := s.dao.CreateThing(ctx, workspaceID, name)
	if errors.Is(err, ErrThingNameTaken) {
		return nil, models.NewServiceError(http.StatusConflict, "A thing with this name already exists.", err,
			thingServiceFields("create_thing", "database_write", zap.String("workspace_id", workspaceID.String()))...)
	}
	if err != nil {
		return nil, thingPersistenceError("create_thing", "database_write", "Failed to create thing.", err,
			zap.String("workspace_id", workspaceID.String()))
	}
	return thing, nil
}

// GetThing returns one thing.
func (s *ServiceImpl) GetThing(ctx context.Context, workspaceID, thingID uuid.UUID) (*Thing, *models.ServiceError) {
	thing, err := s.dao.GetThing(ctx, workspaceID, thingID)
	if errors.Is(err, pgx.ErrNoRows) {
		return nil, models.NewServiceError(http.StatusNotFound, "Thing not found.", err)
	}
	if err != nil {
		return nil, thingPersistenceError("get_thing", "database_read", "Failed to fetch thing.", err,
			zap.String("workspace_id", workspaceID.String()), zap.String("thing_id", thingID.String()))
	}
	return thing, nil
}

// ListThings returns a page of things.
func (s *ServiceImpl) ListThings(ctx context.Context, workspaceID uuid.UUID, page, pageSize int) (*ThingListResponse, *models.ServiceError) {
	offset, serviceErr := validatePagination(page, pageSize)
	if serviceErr != nil {
		return nil, serviceErr
	}
	things, total, err := s.dao.ListThings(ctx, workspaceID, pageSize, offset)
	if err != nil {
		return nil, thingPersistenceError("list_things", "database_read", "Failed to fetch things.", err,
			zap.String("workspace_id", workspaceID.String()))
	}
	totalPages, hasNext, hasPrevious := paginationDetails(total, page, pageSize)
	return &ThingListResponse{Things: things, TotalCount: total, Page: page, PageSize: pageSize,
		TotalPages: totalPages, HasNext: hasNext, HasPrevious: hasPrevious}, nil
}

// DeleteThing soft-deletes a thing.
func (s *ServiceImpl) DeleteThing(ctx context.Context, workspaceID, thingID uuid.UUID) *models.ServiceError {
	err := s.dao.SoftDeleteThing(ctx, workspaceID, thingID)
	if errors.Is(err, pgx.ErrNoRows) {
		return models.NewServiceError(http.StatusNotFound, "Thing not found.", err)
	}
	if err != nil {
		return thingPersistenceError("delete_thing", "database_write", "Failed to delete thing.", err,
			zap.String("workspace_id", workspaceID.String()), zap.String("thing_id", thingID.String()))
	}
	return nil
}

func thingPersistenceError(operation, phase, message string, err error, fields ...zap.Field) *models.ServiceError {
	status := http.StatusInternalServerError
	switch {
	case errors.Is(err, context.Canceled):
		status, message = http.StatusRequestTimeout, "The request was canceled."
	case errors.Is(err, context.DeadlineExceeded):
		status, message = http.StatusGatewayTimeout, "The request timed out."
	}
	return models.NewServiceError(status, message, fmt.Errorf("%s: %w", operation, err),
		thingServiceFields(operation, phase, fields...)...)
}

func thingServiceFields(operation, phase string, fields ...zap.Field) []zap.Field {
	return append([]zap.Field{
		zap.String("component", "thing_service"),
		zap.String("operation", operation),
		zap.String("phase", phase),
	}, fields...)
}

func validatePagination(page, pageSize int) (int, *models.ServiceError) {
	switch {
	case page < 1:
		return 0, models.NewServiceError(http.StatusBadRequest, "Page must be a positive integer.", errors.New("page is less than one"))
	case page > maxPage:
		return 0, models.NewServiceError(http.StatusBadRequest, "Page cannot exceed 10000.", errors.New("page exceeds maximum"))
	case pageSize < 1 || pageSize > maxPageSize:
		return 0, models.NewServiceError(http.StatusBadRequest, "Page size must be between 1 and 100.", errors.New("page_size out of range"))
	}
	return (page - 1) * pageSize, nil
}

func paginationDetails(total, page, pageSize int) (int, bool, bool) {
	totalPages := 0
	if total > 0 {
		totalPages = (total + pageSize - 1) / pageSize
	}
	return totalPages, page*pageSize < total, page > 1 && total > 0
}
```

### server.go
```go
package thing_service

// Server handles thing HTTP requests.
type Server struct {
	service Service
}

// NewServer creates the thing HTTP handler.
func NewServer(service Service) *Server {
	return &Server{service: service}
}

// CreateThing creates a thing.
func (s *Server) CreateThing(c *gin.Context) {
	workspaceID := utils.GetWorkspaceIDFromContext(c)
	if workspaceID == uuid.Nil {
		return
	}
	var req CreateThingRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		respondHandlerError(c, http.StatusBadRequest, "A valid thing is required.", fmt.Errorf("bind request body: %w", err))
		return
	}
	thing, serviceErr := s.service.CreateThing(c.Request.Context(), workspaceID, req)
	if serviceErr != nil {
		utils.RespondError(c, serviceErr)
		return
	}
	c.JSON(http.StatusCreated, gin.H{"message": "Thing created successfully.", "data": thing})
}

// ListThings returns a page of things.
func (s *Server) ListThings(c *gin.Context) {
	workspaceID := utils.GetWorkspaceIDFromContext(c)
	if workspaceID == uuid.Nil {
		return
	}
	page, ok := positiveQueryInt(c, "page", 1)
	if !ok {
		return
	}
	pageSize, ok := positiveQueryInt(c, "page_size", defaultPageSize)
	if !ok {
		return
	}
	things, serviceErr := s.service.ListThings(c.Request.Context(), workspaceID, page, pageSize)
	if serviceErr != nil {
		utils.RespondError(c, serviceErr)
		return
	}
	c.JSON(http.StatusOK, gin.H{"data": things})
}

// GetThing returns one thing.
func (s *Server) GetThing(c *gin.Context) {
	workspaceID := utils.GetWorkspaceIDFromContext(c)
	if workspaceID == uuid.Nil {
		return
	}
	thingID, ok := utils.ParsePathUUID(c, "thing_id", "thing", "thing_service")
	if !ok {
		return
	}
	thing, serviceErr := s.service.GetThing(c.Request.Context(), workspaceID, thingID)
	if serviceErr != nil {
		utils.RespondError(c, serviceErr)
		return
	}
	c.JSON(http.StatusOK, gin.H{"data": thing})
}

// Request helpers.

func positiveQueryInt(c *gin.Context, name string, fallback int) (int, bool) {
	raw := strings.TrimSpace(c.Query(name))
	if raw == "" {
		return fallback, true
	}
	v, err := strconv.Atoi(raw)
	if err != nil || v < 1 {
		respondHandlerError(c, http.StatusBadRequest, name+" must be a positive integer.", fmt.Errorf("parse %s: %q", name, raw))
		return 0, false
	}
	return v, true
}

func respondHandlerError(c *gin.Context, status int, message string, err error) {
	utils.RespondError(c, models.NewServiceError(status, message, err))
}
```

### Cross-service dependency (consumer-side interface)
```go
// In thing_service/service.go — only the methods this service calls.
type ContactsService interface {
	GetContact(ctx context.Context, workspaceID, contactID uuid.UUID) (*contacts_service.Contact, *models.ServiceError)
}

func NewService(dao Dao, contacts ContactsService) Service { ... }
```

### Machine-to-machine routes
```go
func RegisterServiceRoutes(engine *gin.Engine, server *Server, serviceKey string) error {
	auth, err := middlewares.AgentServiceKeyAuth(strings.TrimSpace(serviceKey))
	if err != nil {
		return err
	}
	g := engine.Group("/v2/service")
	g.Use(auth)
	g.GET("/workspaces/:workspace_id/things/:thing_id", server.GetThingForService)
	return nil
}
```

---

## jobs/

```go
// jobs/args.go
const QueueThings = "things"

// ThingSyncArgs syncs one thing. Duplicate live jobs collapse.
type ThingSyncArgs struct {
	WorkspaceID uuid.UUID `json:"workspace_id"`
	ThingID     uuid.UUID `json:"thing_id"`
}

func (ThingSyncArgs) Kind() string { return "things.sync" }

func (ThingSyncArgs) InsertOpts() river.InsertOpts {
	return river.InsertOpts{
		Queue:       QueueThings,
		MaxAttempts: 5,
		UniqueOpts: river.UniqueOpts{ByArgs: true, ByState: []rivertype.JobState{
			rivertype.JobStateAvailable, rivertype.JobStatePending,
			rivertype.JobStateRetryable, rivertype.JobStateScheduled,
		}},
	}
}
```

```go
// jobs/enqueuer.go
type Enqueuer struct{ client *river.Client[pgx.Tx] }

func NewEnqueuer(pool *pgxpool.Pool, zapLogger *zap.Logger) (*Enqueuer, error) {
	client, err := river.NewClient(riverpgxv5.New(pool), &river.Config{
		Logger: slog.New(zapslog.NewHandler(zapLogger.Core())),
	})
	if err != nil {
		return nil, fmt.Errorf("create river insert client: %w", err)
	}
	return &Enqueuer{client: client}, nil
}

// EnqueueThingSync joins db's transaction when it has one.
func (e *Enqueuer) EnqueueThingSync(ctx context.Context, db *pgxdb.DB, workspaceID, thingID uuid.UUID) error {
	return e.insert(ctx, db, ThingSyncArgs{WorkspaceID: workspaceID, ThingID: thingID}, nil)
}

func (e *Enqueuer) insert(ctx context.Context, db *pgxdb.DB, args river.JobArgs, opts *river.InsertOpts) error {
	var err error
	if tx := db.ActiveTx(); tx != nil {
		_, err = e.client.InsertTx(ctx, tx, args, opts)
	} else {
		_, err = e.client.Insert(ctx, args, opts)
	}
	if err != nil {
		return fmt.Errorf("enqueue %s job: %w", args.Kind(), err)
	}
	return nil
}
```

```go
// jobs/workers.go
type ThingSyncer interface {
	SyncThing(ctx context.Context, workspaceID, thingID uuid.UUID) *models.ServiceError
}

type ThingSyncWorker struct {
	river.WorkerDefaults[ThingSyncArgs]
	syncer ThingSyncer
}

func (w *ThingSyncWorker) Timeout(*river.Job[ThingSyncArgs]) time.Duration { return 2 * time.Minute }

func (w *ThingSyncWorker) Work(ctx context.Context, job *river.Job[ThingSyncArgs]) error {
	if serviceErr := w.syncer.SyncThing(ctx, job.Args.WorkspaceID, job.Args.ThingID); serviceErr != nil {
		return serviceWorkError(serviceErr)
	}
	logger.FromContext(ctx).Info("thing synced",
		zap.String("component", "jobs"), zap.String("operation", "thing_sync"),
		zap.String("workspace_id", job.Args.WorkspaceID.String()),
		zap.String("thing_id", job.Args.ThingID.String()), zap.Int("job_attempt", job.Attempt))
	return nil
}

func StartWorkers(ctx context.Context, pool *pgxpool.Pool, things ThingSyncer, zapLogger *zap.Logger) (func(context.Context), error) {
	workers := river.NewWorkers()
	queues := map[string]river.QueueConfig{}
	if things != nil { // nil = feature off
		river.AddWorker(workers, &ThingSyncWorker{syncer: things})
		queues[QueueThings] = river.QueueConfig{MaxWorkers: 2}
	}
	client, err := river.NewClient(riverpgxv5.New(pool), &river.Config{
		Logger:  slog.New(zapslog.NewHandler(zapLogger.Core())),
		Queues:  queues,
		Workers: workers,
		// Periodic jobs run on the elected leader only.
		PeriodicJobs: []*river.PeriodicJob{ /* river.NewPeriodicJob(river.PeriodicInterval(5*time.Minute), ..., &river.PeriodicJobOpts{RunOnStart: true}) */ },
	})
	if err != nil {
		return nil, fmt.Errorf("create river worker client: %w", err)
	}
	if err := client.Start(ctx); err != nil {
		return nil, fmt.Errorf("start river worker client: %w", err)
	}
	return func(stopCtx context.Context) {
		if err := client.Stop(stopCtx); err != nil {
			logger.Base().Warn("river workers stop incomplete", zap.Error(err))
		}
	}, nil
}

func serviceWorkError(serviceErr *models.ServiceError) error {
	if serviceErr.Error != nil {
		return fmt.Errorf("%s: %w", serviceErr.Message, serviceErr.Error)
	}
	return errors.New(serviceErr.Message)
}
```

River's own tables are migrated with the River CLI (`river migrate-up --line main`, run from `Dockerfile.river` in compose).

---

## Migration + schema

`migrations/1795110940_things.up.sql`
```sql
BEGIN;

CREATE SCHEMA IF NOT EXISTS things;

CREATE TABLE things.things (
    id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at   TIMESTAMPTZ,
    workspace_id UUID NOT NULL,
    name         TEXT NOT NULL,
    CONSTRAINT things_name_check CHECK (name = BTRIM(name) AND char_length(name) BETWEEN 1 AND 120)
);

CREATE UNIQUE INDEX things_workspace_name_live_idx
    ON things.things (workspace_id, LOWER(name)) WHERE deleted_at IS NULL;
CREATE INDEX things_workspace_created_idx
    ON things.things (workspace_id, created_at DESC, id DESC) WHERE deleted_at IS NULL;

COMMIT;
```

`migrations/1795110940_things.down.sql`
```sql
BEGIN;
DROP TABLE IF EXISTS things.things;
DROP SCHEMA IF EXISTS things;
COMMIT;
```

Version = `date +%s`. Mirror the final DDL into `database/schemas/things.sql` (with a header comment block describing the schema) and add the schema name to the CI schema-load loop.

---

## Tests

```go
// service_test.go — hand-written fake, table-driven
type fakeThingDao struct {
	created string
	err     error
}

func (f *fakeThingDao) CreateThing(_ context.Context, ws uuid.UUID, name string) (*Thing, error) {
	f.created = name
	return &Thing{ID: uuid.New(), WorkspaceID: ws, Name: name}, f.err
}
// ... other Dao methods return zero values

func TestCreateThingValidatesName(t *testing.T) {
	t.Parallel()
	for _, tc := range []struct {
		name, input string
		wantStatus  int
	}{
		{name: "trimmed", input: "  ok  ", wantStatus: 0},
		{name: "empty", input: "   ", wantStatus: http.StatusBadRequest},
	} {
		tc := tc
		t.Run(tc.name, func(t *testing.T) {
			t.Parallel()
			svc := NewService(&fakeThingDao{})
			_, serviceErr := svc.CreateThing(context.Background(), uuid.New(), CreateThingRequest{Name: tc.input})
			got := 0
			if serviceErr != nil {
				got = serviceErr.Code
			}
			if got != tc.wantStatus {
				t.Fatalf("CreateThing(%q) status = %d, want %d", tc.input, got, tc.wantStatus)
			}
		})
	}
}
```

```go
// dao_integration_test.go
func TestThingDaoIntegration(t *testing.T) {
	url := os.Getenv("TEST_DATABASE_URL")
	if url == "" {
		t.Skip("TEST_DATABASE_URL is not set")
	}
	ctx := context.Background()
	pool, err := pgxpool.New(ctx, url)
	if err != nil {
		t.Fatalf("connect test database: %v", err)
	}
	defer pool.Close()
	workspaceID := uuid.New()
	defer func() { _, _ = pool.Exec(ctx, `DELETE FROM things.things WHERE workspace_id = $1`, workspaceID) }()
	// ... exercise NewDao(pool)
}
```

---

## Makefile / Dockerfile

```make
build:
	@mkdir -p bin
	@go build -o bin/<module> main.go
run: build
	@./bin/<module>
test:
	@go test ./...
	@go vet ./...
local-db:
	docker compose -f docker-compose.local.yml up --build -d
```

Dockerfile: multi-stage `golang:1.25-alpine` builder (`CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.buildVersion=${BUILD_VERSION}"`) → `alpine` runtime with `ca-certificates tzdata postgresql-client`, non-root `app` user, copies binary + `migrations/` + migration script (deploy runs migrations as a one-off task before rolling the API).

docker-compose.local.yml: `pgvector/pgvector:pg16` (mount `database/schemas` + init script), a one-shot migrate container running `run_local_migrations.sh up`, a `river-migrate` container, `redis:7-alpine`.

---

## Logging rules

Ownership by layer:
- DAOs return wrapped `error`. No logging, no HTTP.
- Services return `*models.ServiceError`. No logging of failures.
- Handlers call `utils.RespondError` exactly once. It logs the cause and returns only the safe message.
- AccessLog emits the separate request-completion line.
- Log successful operations only when operationally meaningful (one event at the layer that completed an external side effect), never entry/exit per function.

Context: pass `ctx` handler → service → DAO → clients. `logger.FromContext(ctx)` in request/job work; `logger.Base()` only at startup/shutdown/no-context. Don't repeat request_id/route/method/IP/trace IDs.

Service errors: `Message` is user-friendly and safe. `Error` keeps the cause (`%w`). `Fields` hold non-sensitive context. Use the most accurate status; don't turn everything into 500. Never return raw DB/provider/validation/stack detail to clients. A custom response or redirect calls `utils.LogServiceError` once instead of `RespondError`.

Levels: Debug = local only. Info = startup/shutdown + meaningful success. Warn = rejected requests/4xx. Error = 5xx, dependency failures, data-loss risk. Never Panic/Fatal/DPanic in request/service code.

Fields: typed zap fields; stable messages; snake_case keys (`component`, `operation`, `phase`, `status_code`, `duration`, `attempt`, `<entity>_id`); UUIDs and bounded enums only; `zap.Duration` for durations; `logger.ErrorCategoryField(err)` for classification.

Never log: passwords, secrets, API keys, auth headers, cookies, any tokens, request/response bodies, raw query strings, email bodies/subjects, raw emails/phones/PII, SQL args, provider responses that may echo input. Sanitize upstream errors before putting them in `ServiceError.Error`.

Review checklist:
- [ ] ctx propagated, contextual logger used
- [ ] each failure logged once at its boundary
- [ ] client gets only safe messages
- [ ] causes wrapped with `%w`
- [ ] fields structured, consistent, non-sensitive
- [ ] no bodies/query strings/credentials/tokens/PII logged
- [ ] cancellation and timeout preserved
