# 0206: Go RLS suite, part 2: the worker scope cannot cross tenants (every table)

Status: todo
Ticket: GO-DB-07 | Depends on: 0204 | Base commit: 0c9c758 | Branch: task/0206-go-rls-worker | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Prove through the Go `WithTenant` scope that, for every tenant table, the worker outside a tenant sees nothing, inside `WithTenant(A)` sees only A, and cannot update, delete or insert B rows. The Go worker (stages 3–4 of the plan) relies on this.

## 2. Context

- TS twin `packages/db/test/rls/worker.db.test.ts`, verbatim titles:
  ```ts
    it('without app.org_id every tenant table is empty, also after a tenant transaction ended', async () => {
    it('with app.org_id = A only A rows are visible; B rows cannot be updated or deleted', async () => {
    it('with app.org_id = A an insert for org B raises 42501 and an insert for A succeeds', async () => {
  ```
- Positive control for the insert probe: inserting a copy of an **A** row inside `WithTenant(A)` must pass RLS, so it fails later on a unique key (`23505`) or succeeds (rolled back). Any `42501` there means the probe is broken, not that RLS works.
- Helpers from 0204: `tenantTables`, `requireFixture`, `rowJSON`, `visibleOrgs`, `updateCount`, `deleteCount`, `insertCopy`, `errRollback`, `fixOrgA`, `fixOrgB`. `export_test.go` (0201): `WorkerPoolForTest()`.
- `visibleOrgs`, `updateCount` etc. take a `pgx.Tx`; outside a tenant, open one with `WorkerPoolForTest().Begin(ctx)` and always `Rollback`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/rls_worker_test.go | create | full text below |

No other file may change.

## 4. Steps

1. Create `rls_worker_test.go` exactly; do not edit it to make it pass:
   ```go
   //go:build dbtest

   package db_test

   import (
   	"context"
   	"errors"
   	"slices"
   	"testing"

   	"github.com/jsfpechar-ops/shoebox/backend/internal/db"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/db/dbtest"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/db/internal/scope"
   )

   // inTenant runs probe inside WithTenant(org) and always rolls back.
   func inTenant(t *testing.T, d *db.DB, org string, probe func(ctx context.Context, tx *db.TenantTx) error) error {
   	t.Helper()
   	err := d.WithTenant(context.Background(), org, func(ctx context.Context, tx *db.TenantTx) error {
   		if err := probe(ctx, tx); err != nil {
   			return err
   		}
   		return errRollback
   	})
   	if errors.Is(err, errRollback) {
   		return nil
   	}
   	return err
   }

   func TestRLSWorker(t *testing.T) {
   	d := dbtest.Open(t)
   	tables := tenantTables(t, d)
   	requireFixture(t, d, tables)
   	ctx := context.Background()

   	emptyOutsideTenant := func(t *testing.T) {
   		for _, tt := range tables {
   			tx, err := d.WorkerPoolForTest().Begin(ctx)
   			if err != nil {
   				t.Fatal(err)
   			}
   			seen, err := visibleOrgs(ctx, tx, tt)
   			_ = tx.Rollback(ctx)
   			if err != nil || len(seen) != 0 {
   				t.Errorf("%s: worker without tenant saw %v (%v)", tt.Name, seen, err)
   			}
   		}
   	}

   	t.Run("without a tenant every table is empty", emptyOutsideTenant)

   	t.Run("WithTenant(A) sees exactly A", func(t *testing.T) {
   		for _, tt := range tables {
   			err := inTenant(t, d, fixOrgA, func(ctx context.Context, tx *db.TenantTx) error {
   				seen, err := visibleOrgs(ctx, scope.Conn(tx), tt)
   				if err != nil {
   					return err
   				}
   				if !slices.Equal(seen, []string{fixOrgA}) {
   					t.Errorf("%s: want [A], got %v", tt.Name, seen)
   				}
   				return nil
   			})
   			if err != nil {
   				t.Errorf("%s: %v", tt.Name, err)
   			}
   		}
   	})

   	t.Run("after a tenant transaction the worker is empty again", emptyOutsideTenant)

   	t.Run("WithTenant(A) updates and deletes 0 rows of B", func(t *testing.T) {
   		for _, tt := range tables {
   			var up, del int64
   			err := inTenant(t, d, fixOrgA, func(ctx context.Context, tx *db.TenantTx) error {
   				var err error
   				if up, err = updateCount(ctx, scope.Conn(tx), tt, fixOrgB); err != nil {
   					return err
   				}
   				del, err = deleteCount(ctx, scope.Conn(tx), tt, fixOrgB)
   				return err
   			})
   			if err != nil || up != 0 || del != 0 {
   				t.Errorf("%s: updated %d, deleted %d rows of B (%v)", tt.Name, up, del, err)
   			}
   		}
   	})

   	t.Run("WithTenant(A) gets 42501 inserting a copy of a B row", func(t *testing.T) {
   		for _, tt := range tables {
   			row := rowJSON(t, d, tt, fixOrgB)
   			err := inTenant(t, d, fixOrgA, func(ctx context.Context, tx *db.TenantTx) error {
   				return insertCopy(ctx, scope.Conn(tx), tt, row)
   			})
   			if code := db.PgCode(err); code != "42501" {
   				t.Errorf("%s: want 42501, got %q (%v)", tt.Name, code, err)
   			}
   		}
   	})

   	t.Run("positive control: a copy of an A row passes RLS in WithTenant(A)", func(t *testing.T) {
   		for _, tt := range tables {
   			row := rowJSON(t, d, tt, fixOrgA)
   			err := inTenant(t, d, fixOrgA, func(ctx context.Context, tx *db.TenantTx) error {
   				return insertCopy(ctx, scope.Conn(tx), tt, row)
   			})
   			if code := db.PgCode(err); code == "42501" {
   				t.Errorf("%s: the A copy was refused by RLS (%v): the probe is broken", tt.Name, err)
   			}
   		}
   	})
   }
   ```
2. Run §6. If the positive control fails for a table, STOP and report the table and the full error (it may be a missing grant, e.g. a sequence, which is a migration finding).

## 5. Do not touch

Everything outside §3; migrations and policies. Hard rule 3.

## 6. Commands

1. Local DB per the test-map row `backend/internal/db`, then `pnpm --filter @shoebox/db seed:go-fixture 2>&1 | tail -5`
2. `cd backend && go test -tags dbtest -count=1 -p 1 -run TestRLSWorker ./internal/db/ 2>&1 | tail -30` → ok
3. Bite test (do not commit): `psql "$DATABASE_URL" -c "create policy go_probe_leak on public.partners for select to app_worker using (true)"`, rerun 2, expect FAIL naming `partners`; `psql "$DATABASE_URL" -c "drop policy go_probe_leak on public.partners"`; rerun 2 → ok.

## 7. Acceptance

- [ ] `TestRLSWorker` passes for every tenant table (count in the report); the bite test failed and then passed
- [ ] Positive control: for each table, the error code seen (`23505`, other, or success) listed in the report as one line `table=code`

## 8. Stop and ask

Stop if: any subtest fails (report, do not change the test or a policy); 25 tool calls.

## 9. Report

`docs/tasks/0206-report.md` (600 tokens max), as in 0200, plus the table count, the control codes and the bite-test output. Set `Status: review`.

## Risk list

`backend/internal/db/rls_worker_test.go` (tenant-isolation proof for the worker path).

## Owner steps

None.
