# 0218: Go API server skeleton: net/http, middleware, health, `cmd/api`

Status: todo
Ticket: GO-API-03 | Depends on: 0217, 0203 | Base commit: 0c9c758 | Branch: task/0218-api-server-skeleton | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

A runnable Go HTTP server that serves the generated contract on the standard library router, with request ids, panic recovery, safe headers, a body limit, privacy-safe access logs, and a working `GET /v1/health`. Every other operation answers `503 unavailable` until its brief lands.

## 2. Context

- Router: `net/http` `ServeMux` (Go 1.22 patterns) through the generated `gen.HandlerWithOptions` / `gen.NewStrictHandlerWithOptions` from 0216; no router dependency (rule 7). Read the generated file for the exact option struct names (`StdHTTPServerOptions`, `StrictHTTPServerOptions`, `StrictServerInterface`); do not edit it.
- Health in TS (`packages/db/src/health.ts`): a `select 1` that "touches no tenant table". In Go: `db.Ping` (0200; after 0203 it falls back to the api pool).
- The API process holds only `API_DATABASE_URL` (role `app_api`, 0202/0203): least privilege, no service or worker URL.
- Rule 4 for logs: method, route pattern (`r.Pattern`), status, duration ms, request id. Never the query string, headers, body, user id, org id, or any document value.
- Errors through `problem.Write` (0217). The strict handler's request/response error hooks write `invalid_request` (400) and `problem.From(err)` respectively.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/api/server.go | create | Deps, NewHandler, handlers stub |
| backend/internal/api/middleware.go | create | RequestID, Recover, SecureHeaders, BodyLimit, AccessLog |
| backend/internal/api/server_test.go | create | no tag |
| backend/internal/api/health_test.go | create | `//go:build dbtest` |
| backend/cmd/api/main.go | create | env, server, graceful stop |
| backend/README.md | edit | "Run the API" paragraph |

No other file may change.

## 4. Steps

1. `middleware.go`:
   ```go
   type ctxKey int
   // RequestIDFrom returns the id RequestID stored ("" outside a request).
   func RequestIDFrom(ctx context.Context) string
   // RequestID keeps an incoming X-Request-Id matching ^[A-Za-z0-9-]{8,64}$, else 16 random bytes
   // (crypto/rand) as hex; sets it on the response header and the context.
   func RequestID(next http.Handler) http.Handler
   // Recover turns a panic into problem internal (500) and logs only "panic" + request id.
   func Recover(log *slog.Logger, next http.Handler) http.Handler
   // SecureHeaders: X-Content-Type-Options nosniff, Cache-Control no-store, Referrer-Policy no-referrer, X-Frame-Options DENY.
   func SecureHeaders(next http.Handler) http.Handler
   // BodyLimit wraps r.Body with http.MaxBytesReader(max).
   func BodyLimit(max int64, next http.Handler) http.Handler
   // AccessLog logs one line per request with the fields of §2 only.
   func AccessLog(log *slog.Logger, next http.Handler) http.Handler
   ```
2. `server.go`:
   ```go
   type Deps struct {
   	DB     *db.DB
   	Logger *slog.Logger
   }
   const MaxBody = 1 << 20
   // NewHandler builds the mux from the generated interface and wraps it:
   // RequestID → AccessLog → Recover → SecureHeaders → BodyLimit → mux.
   func NewHandler(deps Deps) http.Handler
   type handlers struct{ deps Deps } // implements gen.StrictServerInterface
   ```
   `GetHealth`: `db.Ping` with a 2 s timeout → `200 {"status":"ok"}`, else the generated 503 response with `problem.New(problem.Unavailable, id)`. All other operations: return the generated `default` response with status 503 and `problem.Unavailable` (one helper `notYet(ctx)`), never a panic. Unknown routes: `mux.Handle("/", ...)` writes `not_found` 404.
3. `server_test.go` (package `api_test`, no DB: `db.Open` with `APIURL: "postgres://app_api@127.0.0.1:1/x?connect_timeout=1"`):
   - `GET /v1/health` → 503, `Content-Type: application/problem+json`, body code `unavailable`, `X-Request-Id` 32 hex chars.
   - `GET /v1/nope` → 404 `not_found`.
   - Incoming `X-Request-Id: abcdefgh-1234` is echoed; `X-Request-Id: <script>` is replaced.
   - Security headers present on every response above.
   - A handler that panics, wrapped by `api.Recover` → 500 `internal`, and the log buffer (a `slog.NewJSONHandler(&buf, nil)`) contains `panic` and not the panic value `secret-value`.
   - `api.BodyLimit(10, h)` with an 11-byte body: the inner handler's `io.ReadAll` errors.
   - AccessLog on `GET /v1/health?ico=12345678` with header `Authorization: Bearer tok`: the log line has `"status":503` and contains neither `12345678` nor `tok`.
4. `health_test.go` (dbtest): `NewHandler(Deps{DB: dbtest.Open(t)})`, `GET /v1/health` → 200 `{"status":"ok"}`.
5. `cmd/api/main.go`: env `API_ADDR` (default `:8080`), `API_DATABASE_URL` (required; exit 1 with "API_DATABASE_URL must be set", never print its value); `db.Open(ctx, db.Config{APIURL: ...})`; `slog.New(slog.NewJSONHandler(os.Stdout, nil))`; `http.Server{ReadHeaderTimeout: 5s, ReadTimeout: 15s, WriteTimeout: 30s, IdleTimeout: 60s, MaxHeaderBytes: 16 << 10}`; on SIGINT/SIGTERM `Shutdown` with 10 s, then `db.Close`.
6. README: how to run locally (`API_DATABASE_URL=postgresql://app_api@127.0.0.1:54399/shoebox_test go run ./cmd/api`), and that the API holds only the `app_api` URL.
7. Run §6.

## 5. Do not touch

`backend/internal/api/gen`, `backend/api/openapi.yaml`, the db tree. Rules 4 and 7 (stdlib only).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` → no output
2. `cd backend && go test ./internal/api/... 2>&1 | tail -30` → ok
3. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/api/ 2>&1 | tail -30` → ok
4. Smoke: `cd backend && (API_ADDR=127.0.0.1:18080 API_DATABASE_URL=postgresql://app_api@127.0.0.1:54399/shoebox_test go run ./cmd/api &) && sleep 3 && curl -s -i http://127.0.0.1:18080/v1/health | head -12; pkill -f 'cmd/api' ; pkill -f '/exe/api'` → `200` and `{"status":"ok"}`

## 7. Acceptance

- [ ] Unit and DB tests pass; smoke shows 200 and the security headers
- [ ] No router or logging dependency added (`git diff backend/go.mod` empty)

## 8. Stop and ask

Stop if: the generated interface needs a dependency to compile that 0216 did not add; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0218-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/api/middleware.go` (logging and recovery: privacy), `backend/cmd/api/main.go`.

## Owner steps

None.
