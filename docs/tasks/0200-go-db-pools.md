# 0200: Go DB pools, ping and the `dbtest` test lane

Status: todo
Ticket: GO-DB-01 | Depends on: 0100 | Base commit: 0c9c758 | Branch: task/0200-go-db-pools | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/internal/db`, the only Go package that talks to Postgres: two pgx pools (service, worker), a ping, and a SQLSTATE helper, plus a CI lane that runs Go tests tagged `dbtest` against the migrated database. Every later Go DB brief (0201 to 0215) builds on this.

## 2. Context

- Plan (docs/tasks/go-migration-plan.md): "Postgres schema, RLS policies and migrations stay as they are (05 data model). Go reads and writes the same database." **Go never creates, alters or migrates a table.** Migrations stay in `packages/db/migrations` (Drizzle, `pnpm db:migrate`).
- Dependency: `github.com/jackc/pgx/v5`, approved by the owner (decisions.md 2026-12-03: "Go deps: shopspring/decimal, pgx, OpenAPI codegen (versions pinned in the briefs)"). Run `cd backend && go get github.com/jackc/pgx/v5@latest`, keep the exact version go.mod gets, and write it in the report. `[verify]` the module path on pkg.go.dev is the maintained v5 line.
- The TypeScript twin (`packages/db/src/tenant.ts`, read only, do not change):
  ```ts
  export interface DbConnections {
    /** Connection string of role `app_worker` (env `WORKER_DATABASE_URL`). */
    workerUrl: string;
    /** Connection string of the migrating/service role `postgres` (env `DATABASE_URL`). */
    serviceUrl: string;
  }
  const poolOptions = { max: options.max ?? 4, onnotice: () => undefined };
  ```
  and `packages/db/src/health.ts`: "One connection, kept between probes. Touches no tenant table, so it needs no org scope; it only proves the database answers." (`select 1`).
- Local test database (sandbox has no Docker; known issue K-P03: plain Postgres 16 with a Supabase shim): `packages/db/scripts/local-pg.sh start` prints `DATABASE_URL=postgresql://postgres@127.0.0.1:54399/shoebox_test` (trust auth, so `app_worker` needs no password).
- CI job `db:` in `.github/workflows/ci.yml` (excerpt, verbatim):
  ```yaml
      - name: DB suite (migration smoke, RLS, withTenant)
        run: pnpm test:db
      - name: Every journal entry is applied exactly once
  ```
  Its env already has `DATABASE_URL` and `WORKER_DATABASE_URL`. The job `go:` (added by 0100) has a `uses: actions/setup-go@...` step; copy that exact line (same pin).
- Rule text to change in `docs/context/rules.md` (verbatim): `- No raw SQL outside \`packages/db\`. No \`select *\` in app code.`
- Privacy (AGENTS rule 4): an error must never contain a connection string or password.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/go.mod, backend/go.sum | edit | pgx/v5 |
| backend/internal/db/db.go | create | Config, DB, Open, Close, Ping, PgCode |
| backend/internal/db/db_unit_test.go | create | no build tag, no database |
| backend/internal/db/db_test.go | create | `//go:build dbtest` |
| backend/internal/db/dbtest/dbtest.go | create | test helpers |
| backend/README.md | edit | "Database" paragraph |
| .github/workflows/ci.yml | edit | job `db`: setup-go + Go DB tests |
| docs/context/test-map.md | edit | one row |
| docs/context/rules.md | edit | the raw-SQL line |

No other file may change.

## 4. Steps

1. `cd backend && go get github.com/jackc/pgx/v5@latest 2>&1 | tail -5`.
2. Create `backend/internal/db/db.go`, exactly these exported names:
   ```go
   // Package db is the only Go package that talks to Postgres (rules.md Database). The schema and
   // its migrations live in packages/db/migrations (Drizzle); Go never creates or alters a table.
   package db

   // Config names the connection strings. An empty URL means that pool is not opened.
   type Config struct {
   	ServiceURL string // DATABASE_URL: role postgres (BYPASSRLS); WithService only (0201)
   	WorkerURL  string // WORKER_DATABASE_URL: role app_worker; WithTenant only (0201)
   	MaxConns   int32  // per pool; 0 means 4 (as the TypeScript pools)
   }

   // DB holds the pools. Fields stay unexported: no caller outside this tree gets a pgx handle.
   type DB struct {
   	service *pgxpool.Pool
   	worker  *pgxpool.Pool
   }

   var ErrNoPool = errors.New("db: pool not configured")
   var ErrNoURL = errors.New("db: no connection string given")

   func Open(ctx context.Context, cfg Config) (*DB, error)
   func (d *DB) Close()
   func (d *DB) Ping(ctx context.Context) error
   func PgCode(err error) string
   ```
   Behaviour: `Open` returns `ErrNoURL` when both URLs are empty; parses each non-empty URL with `pgxpool.ParseConfig`, sets `MaxConns`, creates the pool with `pgxpool.NewWithConfig` (no eager connect). A parse failure returns `fmt.Errorf("db: invalid %s url", "service"|"worker")` **without wrapping the pgx error** (it can echo the URL). `Close` closes the non-nil pools. `Ping` runs `select 1` on the worker pool, else the service pool, else returns `ErrNoPool`. `PgCode` returns the SQLSTATE of a `*pgconn.PgError` found with `errors.As`, else `""`.
3. Create `backend/internal/db/dbtest/dbtest.go`:
   ```go
   // Package dbtest opens the test database for Go tests built with -tags dbtest.
   package dbtest

   func ServiceURL(t testing.TB) string           // env DATABASE_URL; t.Fatal("DATABASE_URL must be set: see docs/context/test-map.md") when empty
   func WorkerURL(t testing.TB) string            // env WORKER_DATABASE_URL, else SwapUser(ServiceURL(t), "app_worker")
   func SwapUser(raw, user string) string         // net/url: replace user, drop the password
   func Open(t testing.TB) *db.DB                 // db.Open(Config{ServiceURL, WorkerURL, MaxConns: 2}); t.Cleanup(d.Close)
   ```
4. Create `backend/internal/db/db_unit_test.go` (package `db_test`, no tag), implement until it passes, do not edit it afterwards:
   ```go
   package db_test

   import (
   	"context"
   	"errors"
   	"fmt"
   	"strings"
   	"testing"

   	"github.com/jackc/pgx/v5/pgconn"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/db"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/db/dbtest"
   )

   func TestOpenNeedsAURL(t *testing.T) {
   	if _, err := db.Open(context.Background(), db.Config{}); !errors.Is(err, db.ErrNoURL) {
   		t.Fatalf("want ErrNoURL, got %v", err)
   	}
   }

   func TestOpenNeverEchoesTheURL(t *testing.T) {
   	_, err := db.Open(context.Background(), db.Config{ServiceURL: "postgres://u:s3cret@host:notaport/x"})
   	if err == nil || strings.Contains(err.Error(), "s3cret") {
   		t.Fatalf("want an error without the password, got %v", err)
   	}
   }

   func TestOpenIsLazyAndPingFailsOnADeadServer(t *testing.T) {
   	d, err := db.Open(context.Background(), db.Config{WorkerURL: "postgres://app_worker@127.0.0.1:1/x?connect_timeout=1"})
   	if err != nil {
   		t.Fatalf("open must not connect: %v", err)
   	}
   	defer d.Close()
   	if err := d.Ping(context.Background()); err == nil {
   		t.Fatal("ping to port 1 must fail")
   	}
   }

   func TestPgCode(t *testing.T) {
   	wrapped := fmt.Errorf("query: %w", &pgconn.PgError{Code: "42501"})
   	if got := db.PgCode(wrapped); got != "42501" {
   		t.Fatalf("got %q", got)
   	}
   	if got := db.PgCode(errors.New("plain")); got != "" {
   		t.Fatalf("got %q", got)
   	}
   }

   func TestSwapUser(t *testing.T) {
   	got := dbtest.SwapUser("postgresql://postgres:pw@127.0.0.1:54399/shoebox_test", "app_worker")
   	if got != "postgresql://app_worker@127.0.0.1:54399/shoebox_test" {
   		t.Fatalf("got %q", got)
   	}
   }
   ```
5. Create `backend/internal/db/db_test.go` (first line `//go:build dbtest`, package `db_test`): one test `TestPingRealDatabase` that calls `dbtest.Open(t)` and fails if `Ping` errors. Run §6 commands 2–4.
6. `backend/README.md`: append a paragraph "Database": Go never migrates; run `pnpm db:migrate` first; DB tests carry the build tag `dbtest`; the command from step 9.
7. `.github/workflows/ci.yml`, job `db`: directly after the step `DB suite (migration smoke, RLS, withTenant)` insert:
   ```yaml
      - uses: actions/setup-go@<copy the exact pin from job go>
        with:
          go-version-file: backend/go.mod
      - name: Go DB tests (backend, build tag dbtest)
        run: cd backend && go test -tags dbtest -count=1 -p 1 ./... 2>&1 | tail -50
   ```
8. `docs/context/rules.md`: replace the raw-SQL line with `- No raw SQL outside \`packages/db\` and \`backend/internal/db\` (Go: only \`backend/internal/db/...\` imports pgx; enforced by brief 0207). No \`select *\` in app code.`
9. `docs/context/test-map.md`: add after the `packages/db` row:
   `| \`backend/internal/db\` (Go, needs a database) | \`packages/db/scripts/local-pg.sh start\`, \`export DATABASE_URL=postgresql://postgres@127.0.0.1:54399/shoebox_test\`, \`pnpm db:migrate\`, then \`cd backend && go test -tags dbtest -count=1 -p 1 ./internal/db/...\` |`

## 5. Do not touch

`packages/`, `apps/`, any migration, every other CI job. Hard rules 3, 4 and 7 (no second dependency).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` → no output
2. `cd backend && go test ./... 2>&1 | tail -30` → `ok` for `internal/db` and `internal/nofloat`
3. `packages/db/scripts/local-pg.sh start 2>&1 | tail -3 && export DATABASE_URL=postgresql://postgres@127.0.0.1:54399/shoebox_test && pnpm db:migrate 2>&1 | tail -5`
4. `cd backend && go test -tags dbtest -count=1 -p 1 ./internal/db/... 2>&1 | tail -30` → `ok`
5. `python3 scripts/context_lint.py 2>&1 | tail -30` → `context lint: OK`

## 7. Acceptance

- [ ] Unit tests pass without a database; `TestPingRealDatabase` passes with one
- [ ] go.mod pins one new module (pgx/v5) and its own indirect deps only; version in the report
- [ ] CI `db` job runs the Go DB tests after the TS DB suite; test-map row and rules line changed; lint OK

## 8. Stop and ask

Stop if: `local-pg.sh` fails or Go is missing; the anchors in §2 are not found verbatim; pgx needs a second direct dependency; a test fails twice; you reach 25 tool calls.

## 9. Report

`docs/tasks/0200-report.md` (600 tokens max): `git diff --stat`, each command's last 5 lines, §7 ticked, the pgx version, deviations, `[verify]` finding. Set `Status: review`.

## Risk list

`backend/internal/db/db.go` (connection handling), `.github/workflows/ci.yml`.

## Owner steps

None.
