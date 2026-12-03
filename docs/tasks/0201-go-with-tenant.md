# 0201: Go WithTenant and WithService (worker tenant scope)

Status: todo
Ticket: GO-DB-02 | Depends on: 0200 | Base commit: 0c9c758 | Branch: task/0201-go-with-tenant | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `withTenant` / `withServiceRole` from `packages/db/src/tenant.ts` to Go, with transaction types that only the db tree can create or open. A Go worker query then sees exactly one org, as in TypeScript (AGENTS rule 3).

## 2. Context

- TypeScript source of truth (`packages/db/src/tenant.ts`, read only), verbatim:
  ```ts
  export const SERVICE_ROLE_REASONS = ['retention', 'export', 'admin', 'migration'] as const;
  const UUID_RE = /^[0-9a-f]{8}-[0-9a-f]{4}-[1-8][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
      withTenant(orgId, fn) {
        if (typeof orgId !== 'string' || !UUID_RE.test(orgId)) {
          throw new TypeError('withTenant: orgId must be a UUID');
        }
        return worker.transaction(async (tx) => {
          await tx.execute(sql`select set_config('app.org_id', ${orgId}, true)`);
          return fn(tx as TenantTx);
        });
      },
  ```
- Migration 0003 (`packages/db/migrations/0003_app_worker.sql`): `app_worker` is `login noinherit nobypassrls`; policy `<t>_worker ... for all to app_worker using (org_column = app.current_org_id()) with check (...)`; `app.current_org_id()` is `nullif(current_setting('app.org_id', true), '')::uuid`. Without the setting the worker sees zero rows.
- Go `internal` rule: a package under `backend/internal/db/internal/` can be imported only by code under `backend/internal/db/`. That is how Go enforces "no raw SQL outside the db tree": only the tree can turn a scope into a `pgx.Tx`.
- 05 §10.1: "The service role is used only by migrations, retention/export jobs (which still iterate per org through `withTenant`) and the admin back-office."

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/internal/scope/scope.go | create | the three scope types |
| backend/internal/db/tenant.go | create | WithTenant, WithService, IsUUID, reasons |
| backend/internal/db/export_test.go | create | test-only pool access |
| backend/internal/db/dbtest/dbtest.go | edit | add Exec, Query1, SeedOrg |
| backend/internal/db/tenant_unit_test.go | create | no tag |
| backend/internal/db/tenant_test.go | create | `//go:build dbtest` (full text below) |

No other file may change.

## 4. Steps

1. Create `scope.go` exactly with these names (unexported fields, no exported methods that run SQL):
   ```go
   // Package scope holds the transaction types that prove a query runs in a tenant, user or
   // service scope. Only backend/internal/db/... can import it, so only that tree can create a
   // scope or reach the pgx transaction inside it.
   package scope

   type Tx interface{ pgxTx() pgx.Tx }

   type TenantTx struct{ tx pgx.Tx; orgID string }
   type UserTx struct{ tx pgx.Tx; userID string }   // used from 0203; userID "" = anonymous
   type ServiceTx struct{ tx pgx.Tx; reason string }

   func NewTenant(tx pgx.Tx, orgID string) *TenantTx
   func NewUser(tx pgx.Tx, userID string) *UserTx
   func NewService(tx pgx.Tx, reason string) *ServiceTx
   func (t *TenantTx) OrgID() string
   func (u *UserTx) UserID() string
   func (s *ServiceTx) Reason() string
   // Conn is the only way to the pgx transaction.
   func Conn(t Tx) pgx.Tx
   ```
   (plus the three unexported `pgxTx()` methods).
2. Create `tenant.go`:
   ```go
   type TenantTx = scope.TenantTx
   type ServiceTx = scope.ServiceTx
   type ServiceReason string
   const (
   	ReasonRetention ServiceReason = "retention"
   	ReasonExport    ServiceReason = "export"
   	ReasonAdmin     ServiceReason = "admin"
   	ReasonMigration ServiceReason = "migration"
   )
   var ErrInvalidOrgID = errors.New("db: org id must be a UUID")
   var ErrInvalidReason = errors.New("db: service reason must be retention|export|admin|migration")

   func IsUUID(s string) bool // the UUID_RE above, case-insensitive
   func (d *DB) WithTenant(ctx context.Context, orgID string, fn func(ctx context.Context, tx *TenantTx) error) error
   func (d *DB) WithService(ctx context.Context, reason ServiceReason, fn func(ctx context.Context, tx *ServiceTx) error) error
   ```
   Order inside `WithTenant`: validate (`ErrInvalidOrgID`), then `d.worker == nil` → `ErrNoPool`, then `pgx.BeginTxFunc(ctx, d.worker, pgx.TxOptions{}, ...)`; first statement `select set_config('app.org_id', $1, true)` with orgID as a parameter (never string-built); then `fn(ctx, scope.NewTenant(tx, orgID))`. Any error from fn rolls back and is returned unchanged (`errors.Is` must still match); a panic rolls back and re-panics. `WithService` same shape on `d.service`, reason checked first, no `set_config`.
3. Create `export_test.go` (package `db`): `func (d *DB) WorkerPoolForTest() *pgxpool.Pool { return d.worker }`.
4. Edit `dbtest.go`, add:
   ```go
   // Exec runs one statement as the service role (reason admin); t.Fatal on error.
   func Exec(t testing.TB, d *db.DB, sql string, args ...any)
   // Query1 returns the first column of the first row as text ("" for SQL null), service role.
   func Query1(t testing.TB, d *db.DB, sql string, args ...any) string
   type Member struct{ UserID, Role string }
   // SeedOrg inserts auth.users rows, the organization (slug "go-"+orgID[:8], secret "GOTESTSC")
   // and the memberships; t.Cleanup deletes the org (cascade) and the users.
   func SeedOrg(t testing.TB, d *db.DB, orgID, name string, members ...Member)
   ```
   SeedOrg first deletes leftovers of the same ids (a crashed earlier run), then inserts with `on conflict do nothing`.
5. Create `tenant_unit_test.go` (package `db_test`, no tag): `IsUUID` table (valid v4 lower/upper true; `""`, `"org-c"`, a v0 UUID `00000000-0000-0000-0000-000000000000` false); `WithTenant(ctx, "org-c", ...)` on a lazily opened DB returns `ErrInvalidOrgID` and never calls fn; `WithService(ctx, "cron", ...)` returns `ErrInvalidReason`; `WithTenant` on a DB with only a service URL returns `ErrNoPool`.
6. Create `tenant_test.go`, implement until it passes, do not edit it:
   ```go
   //go:build dbtest

   package db_test

   import (
   	"context"
   	"errors"
   	"testing"

   	"github.com/jsfpechar-ops/shoebox/backend/internal/db"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/db/dbtest"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/db/internal/scope"
   )

   const (
   	orgC   = "c0c0c0c0-0000-4000-8000-00000000000c"
   	orgD   = "d0d0d0d0-0000-4000-8000-00000000000d"
   	ownerC = "c0c0c0c0-0000-4000-8000-0000000c0001"
   	ownerD = "d0d0d0d0-0000-4000-8000-0000000d0001"
   )

   var errBoom = errors.New("boom")

   func seedCD(t *testing.T, d *db.DB) {
   	dbtest.SeedOrg(t, d, orgC, "Org C", dbtest.Member{UserID: ownerC, Role: "owner"})
   	dbtest.SeedOrg(t, d, orgD, "Org D", dbtest.Member{UserID: ownerD, Role: "owner"})
   	dbtest.Exec(t, d, `insert into taxpayer_profiles (org_id, valid_from, vat_status, tax_regime, legal_name, ico, address)
   		values ($1, '2026-01-01', 'neplatce', 'pausalni_vydaje', 'C s.r.o.', '00000001', '{}'),
   		       ($2, '2026-01-01', 'neplatce', 'pausalni_vydaje', 'D s.r.o.', '00000002', '{}')`, orgC, orgD)
   }

   func orgIDs(t *testing.T, ctx context.Context, tx *db.TenantTx) []string {
   	rows, err := scope.Conn(tx).Query(ctx, `select id::text from organizations order by 1`)
   	if err != nil {
   		t.Fatal(err)
   	}
   	defer rows.Close()
   	var ids []string
   	for rows.Next() {
   		var id string
   		if err := rows.Scan(&id); err != nil {
   			t.Fatal(err)
   		}
   		ids = append(ids, id)
   	}
   	return ids
   }

   func TestWorkerWithoutTenantSeesNothing(t *testing.T) {
   	d := dbtest.Open(t)
   	seedCD(t, d)
   	ctx := context.Background()
   	var user string
   	var org *string
   	var n int
   	pool := d.WorkerPoolForTest()
   	if err := pool.QueryRow(ctx, `select current_user::text, app.current_org_id()::text`).Scan(&user, &org); err != nil {
   		t.Fatal(err)
   	}
   	if user != "app_worker" || org != nil {
   		t.Fatalf("want app_worker without org, got %q %v", user, org)
   	}
   	for _, table := range []string{"organizations", "memberships", "taxpayer_profiles"} {
   		if err := pool.QueryRow(ctx, `select count(*) from `+table).Scan(&n); err != nil || n != 0 {
   			t.Fatalf("%s: want 0 rows, got %d (%v)", table, n, err)
   		}
   	}
   }

   func TestWithTenantSeesOnlyItsOrg(t *testing.T) {
   	d := dbtest.Open(t)
   	seedCD(t, d)
   	ctx := context.Background()
   	err := d.WithTenant(ctx, orgC, func(ctx context.Context, tx *db.TenantTx) error {
   		if got := orgIDs(t, ctx, tx); len(got) != 1 || got[0] != orgC {
   			t.Fatalf("want [orgC], got %v", got)
   		}
   		var n int
   		if err := scope.Conn(tx).QueryRow(ctx, `select count(*) from taxpayer_profiles where org_id = $1`, orgD).Scan(&n); err != nil || n != 0 {
   			t.Fatalf("cross-org profiles: %d %v", n, err)
   		}
   		tag, err := scope.Conn(tx).Exec(ctx, `update organizations set name = 'hacked' where id = $1`, orgD)
   		if err != nil || tag.RowsAffected() != 0 {
   			t.Fatalf("update of D: %v rows, %v", tag.RowsAffected(), err)
   		}
   		return nil
   	})
   	if err != nil {
   		t.Fatal(err)
   	}
   	err = d.WithTenant(ctx, orgC, func(ctx context.Context, tx *db.TenantTx) error {
   		_, err := scope.Conn(tx).Exec(ctx, `insert into taxpayer_profiles (org_id, valid_from, valid_to, vat_status, tax_regime, legal_name, ico, address)
   			values ($1, '2020-01-01', '2020-12-31', 'neplatce', 'pausalni_vydaje', 'X', '00000003', '{}')`, orgD)
   		return err
   	})
   	if code := db.PgCode(err); code != "42501" {
   		t.Fatalf("insert for D: want 42501, got %q (%v)", code, err)
   	}
   }

   func TestWithTenantRollsBackOnError(t *testing.T) {
   	d := dbtest.Open(t)
   	seedCD(t, d)
   	err := d.WithTenant(context.Background(), orgC, func(ctx context.Context, tx *db.TenantTx) error {
   		if _, err := scope.Conn(tx).Exec(ctx, `update organizations set name = 'rolled back'`); err != nil {
   			t.Fatal(err)
   		}
   		return errBoom
   	})
   	if !errors.Is(err, errBoom) {
   		t.Fatalf("want errBoom, got %v", err)
   	}
   	if got := dbtest.Query1(t, d, `select name from organizations where id = $1`, orgC); got != "Org C" {
   		t.Fatalf("name changed to %q", got)
   	}
   }

   func TestWithTenantRollsBackOnPanic(t *testing.T) {
   	d := dbtest.Open(t)
   	seedCD(t, d)
   	func() {
   		defer func() {
   			if recover() == nil {
   				t.Fatal("panic was swallowed")
   			}
   		}()
   		_ = d.WithTenant(context.Background(), orgC, func(ctx context.Context, tx *db.TenantTx) error {
   			if _, err := scope.Conn(tx).Exec(ctx, `update organizations set name = 'panicked'`); err != nil {
   				t.Fatal(err)
   			}
   			panic("boom")
   		})
   	}()
   	if got := dbtest.Query1(t, d, `select name from organizations where id = $1`, orgC); got != "Org C" {
   		t.Fatalf("name changed to %q", got)
   	}
   }

   func TestOrgIDDoesNotLeakAfterCommit(t *testing.T) {
   	full := dbtest.Open(t)
   	seedCD(t, full)
   	ctx := context.Background()
   	one, err := db.Open(ctx, db.Config{WorkerURL: dbtest.WorkerURL(t), MaxConns: 1})
   	if err != nil {
   		t.Fatal(err)
   	}
   	defer one.Close()
   	if err := one.WithTenant(ctx, orgC, func(ctx context.Context, tx *db.TenantTx) error { return nil }); err != nil {
   		t.Fatal(err)
   	}
   	var org *string
   	if err := one.WorkerPoolForTest().QueryRow(ctx, `select app.current_org_id()::text`).Scan(&org); err != nil || org != nil {
   		t.Fatalf("app.org_id leaked: %v %v", org, err)
   	}
   	_ = one.WithTenant(ctx, orgD, func(ctx context.Context, tx *db.TenantTx) error {
   		if got := orgIDs(t, ctx, tx); len(got) != 1 || got[0] != orgD {
   			t.Fatalf("want [orgD], got %v", got)
   		}
   		return nil
   	})
   }

   func TestWithServiceSeesEveryOrg(t *testing.T) {
   	d := dbtest.Open(t)
   	seedCD(t, d)
   	seen := map[string]bool{}
   	err := d.WithService(context.Background(), db.ReasonExport, func(ctx context.Context, tx *db.ServiceTx) error {
   		rows, err := scope.Conn(tx).Query(ctx, `select id::text from organizations where id = any($1::uuid[])`, []string{orgC, orgD})
   		if err != nil {
   			return err
   		}
   		defer rows.Close()
   		for rows.Next() {
   			var id string
   			if err := rows.Scan(&id); err != nil {
   				return err
   			}
   			seen[id] = true
   		}
   		return rows.Err()
   	})
   	if err != nil || !seen[orgC] || !seen[orgD] {
   		t.Fatalf("service saw %v (%v)", seen, err)
   	}
   }
   ```
7. Run §6.

## 5. Do not touch

`packages/`, `apps/`, migrations, `backend/internal/db/db.go` (stays as 0200 made it). Hard rules 3 and 4. No new dependency.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` → no output
2. `cd backend && go test ./internal/db/... 2>&1 | tail -30` → `ok`
3. Local DB as in the test-map row `backend/internal/db` (local-pg.sh start, export DATABASE_URL, `pnpm db:migrate`), then `cd backend && go test -tags dbtest -count=1 -p 1 ./internal/db/... 2>&1 | tail -30` → `ok`
4. Prove the guard: temporarily change `set_config('app.org_id', $1, true)` to set nothing (comment the Exec), run 3, expect `TestWithTenantSeesOnlyItsOrg` FAIL; restore; rerun 3 → ok.

## 7. Acceptance

- [ ] All six DB tests and the unit tests pass; step 4 showed the failure and the restore
- [ ] `grep -rn "pgx" backend --include=*.go | grep -v "backend/internal/db/"` prints nothing
- [ ] No exported method on a scope type runs SQL; `scope.Conn` is the only way to the transaction

## 8. Stop and ask

Stop if: an excerpt in §2 differs from the file; a test fails twice; `scope` cannot be imported from `db_test` (report the compiler message); you reach 25 tool calls.

## 9. Report

`docs/tasks/0201-report.md` (600 tokens max): `git diff --stat`, each command's last 5 lines, §7 ticked, deviations. Set `Status: review`.

## Risk list

`backend/internal/db/tenant.go`, `backend/internal/db/internal/scope/scope.go` (tenant isolation).

## Owner steps

None.
