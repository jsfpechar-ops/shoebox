# 0205: Go RLS suite, part 1: users cannot cross tenants (every table)

Status: todo
Ticket: GO-DB-06 | Depends on: 0204 | Base commit: 0c9c758 | Branch: task/0205-go-rls-users | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Prove through the Go `WithUser` / `WithAnonymous` scopes that, for every tenant table, a user of org A never reads, updates, deletes or inserts org B rows, and an anonymous session or a user without a membership reads nothing. This is AGENTS rule 3 for the Go API path.

## 2. Context

- The TypeScript suite asserts the same (`packages/db/test/rls/isolation.db.test.ts`), verbatim:
  ```ts
    it('every role of org A sees only A rows (or none, where only the owner may select)', async () => {
          const ownerOnly = role !== 'owner' && OWNER_ONLY_SELECT_TABLES.includes(table);
          const expected = ownerOnly ? [] : [ORG_A];
    it('every role of org A gets 42501 on an insert for org B', async () => {
    it('every role of org A updates and deletes 0 rows of org B', async () => {
  ```
- Go has no copy of `OWNER_ONLY_SELECT_TABLES`; the assertions below are role-independent where TS differs per role: a non-owner sees `[A]` **or** `[]`, never B. The owner sees exactly `[A]` (the fixture has an A row in every table).
- Insert probe: copy B's own row (JSON from the service role) and insert it as the A user. Postgres checks the RLS `WITH CHECK` before unique and foreign-key checks, so the expected error is `42501`. `[verify]` in the Postgres docs (CREATE POLICY, "Notes": order of policy checks vs. constraints) and record the URL; if a table returns another code, STOP and report the table and code.
- Helpers from 0204 (`backend/internal/db/rlsfixture_test.go`): `tenantTables`, `requireFixture`, `rowJSON`, `visibleOrgs`, `updateCount`, `deleteCount`, `insertCopy`, `errRollback`, `fixOrgA`, `fixOrgB`, `fixRoles`, `fixUsers`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/rls_users_test.go | create | full text below |

No other file may change.

## 4. Steps

1. Seed and migrate locally (§6 1–2).
2. Create `rls_users_test.go` exactly; do not edit it to make it pass. If it fails, the failure is the finding: STOP and report.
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

   const strangerUser = "99999999-0000-4000-8000-000000000099" // no membership anywhere

   // asUser runs probe as uid inside WithUser and always rolls back.
   func asUser(t *testing.T, d *db.DB, uid string, probe func(ctx context.Context, tx *db.UserTx) error) error {
   	t.Helper()
   	err := d.WithUser(context.Background(), uid, func(ctx context.Context, tx *db.UserTx) error {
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

   func TestRLSUsers(t *testing.T) {
   	d := dbtest.Open(t)
   	tables := tenantTables(t, d)
   	requireFixture(t, d, tables)

   	t.Run("anonymous reads nothing", func(t *testing.T) {
   		for _, tt := range tables {
   			err := d.WithAnonymous(context.Background(), func(ctx context.Context, tx *db.UserTx) error {
   				seen, err := visibleOrgs(ctx, scope.Conn(tx), tt)
   				if err == nil && len(seen) != 0 {
   					t.Errorf("%s: anonymous saw %v", tt.Name, seen)
   				}
   				if err != nil && db.PgCode(err) != "42501" {
   					t.Errorf("%s: anonymous: %v", tt.Name, err)
   				}
   				return errRollback
   			})
   			if !errors.Is(err, errRollback) {
   				t.Errorf("%s: %v", tt.Name, err)
   			}
   		}
   	})

   	t.Run("a user without membership reads nothing", func(t *testing.T) {
   		for _, tt := range tables {
   			err := asUser(t, d, strangerUser, func(ctx context.Context, tx *db.UserTx) error {
   				seen, err := visibleOrgs(ctx, scope.Conn(tx), tt)
   				if err != nil {
   					return err
   				}
   				if len(seen) != 0 {
   					t.Errorf("%s: stranger saw %v", tt.Name, seen)
   				}
   				return nil
   			})
   			if err != nil {
   				t.Errorf("%s: %v", tt.Name, err)
   			}
   		}
   	})

   	t.Run("each role of A sees A rows only; the owner sees exactly A", func(t *testing.T) {
   		for _, tt := range tables {
   			for _, role := range fixRoles {
   				err := asUser(t, d, fixUsers["A"][role], func(ctx context.Context, tx *db.UserTx) error {
   					seen, err := visibleOrgs(ctx, scope.Conn(tx), tt)
   					if err != nil {
   						return err
   					}
   					if slices.Contains(seen, fixOrgB) || slices.Contains(seen, "null") {
   						t.Errorf("%s as %s of A saw %v", tt.Name, role, seen)
   					}
   					if role == "owner" && !slices.Equal(seen, []string{fixOrgA}) {
   						t.Errorf("%s as owner of A: want [A], got %v", tt.Name, seen)
   					}
   					return nil
   				})
   				if err != nil {
   					t.Errorf("%s as %s: %v", tt.Name, role, err)
   				}
   			}
   		}
   	})

   	t.Run("each role of A updates and deletes 0 rows of B", func(t *testing.T) {
   		for _, tt := range tables {
   			for _, role := range fixRoles {
   				// Separate transactions: a 42501 aborts the transaction it happens in.
   				for op, run := range map[string]func(context.Context, *db.UserTx) (int64, error){
   					"update": func(ctx context.Context, tx *db.UserTx) (int64, error) { return updateCount(ctx, scope.Conn(tx), tt, fixOrgB) },
   					"delete": func(ctx context.Context, tx *db.UserTx) (int64, error) { return deleteCount(ctx, scope.Conn(tx), tt, fixOrgB) },
   				} {
   					var n int64
   					err := asUser(t, d, fixUsers["A"][role], func(ctx context.Context, tx *db.UserTx) error {
   						var err error
   						n, err = run(ctx, tx)
   						return err
   					})
   					if err != nil && db.PgCode(err) != "42501" {
   						t.Errorf("%s: %s as %s of A: %v", tt.Name, op, role, err)
   					}
   					if n != 0 {
   						t.Errorf("%s: %s as %s of A touched %d rows of B", tt.Name, op, role, n)
   					}
   				}
   			}
   		}
   	})

   	t.Run("each role of A gets 42501 inserting a copy of a B row", func(t *testing.T) {
   		for _, tt := range tables {
   			row := rowJSON(t, d, tt, fixOrgB)
   			for _, role := range fixRoles {
   				err := asUser(t, d, fixUsers["A"][role], func(ctx context.Context, tx *db.UserTx) error {
   					return insertCopy(ctx, scope.Conn(tx), tt, row)
   				})
   				if code := db.PgCode(err); code != "42501" {
   					t.Errorf("%s: insert of a B row as %s of A: want 42501, got %q (%v)", tt.Name, role, code, err)
   				}
   			}
   		}
   	})

   	t.Run("the owner of B sees exactly B", func(t *testing.T) {
   		for _, tt := range tables {
   			err := asUser(t, d, fixUsers["B"]["owner"], func(ctx context.Context, tx *db.UserTx) error {
   				seen, err := visibleOrgs(ctx, scope.Conn(tx), tt)
   				if err != nil {
   					return err
   				}
   				if !slices.Equal(seen, []string{fixOrgB}) {
   					t.Errorf("%s as owner of B: want [B], got %v", tt.Name, seen)
   				}
   				return nil
   			})
   			if err != nil {
   				t.Errorf("%s: %v", tt.Name, err)
   			}
   		}
   	})
   }
   ```
   Note: `audit_log` has a nullable `org_id`; the fixture rows of A and B carry their org, so `"null"` must never be visible to a user of A.
3. Run §6, including the bite test (§6 step 4), which proves the suite fails on a leaking policy.

## 5. Do not touch

Everything outside §3, in particular migrations and policies (if a policy is wrong, STOP: the fix is a migration brief, not this one). Hard rule 3.

## 6. Commands

1. Local DB per the test-map row `backend/internal/db` (local-pg.sh start, export DATABASE_URL, `pnpm db:migrate`)
2. `pnpm --filter @shoebox/db seed:go-fixture 2>&1 | tail -5`
3. `cd backend && go test -tags dbtest -count=1 -p 1 -run TestRLSUsers ./internal/db/ 2>&1 | tail -30` → ok
4. Bite test (do not commit): `psql "$DATABASE_URL" -c "create policy go_probe_leak on public.partners for select to authenticated using (true)"`, rerun 3, expect FAIL naming `partners`; then `psql "$DATABASE_URL" -c "drop policy go_probe_leak on public.partners"` and rerun 3 → ok.

## 7. Acceptance

- [ ] `TestRLSUsers` passes for every tenant table (report the count); the bite test failed on `partners` and passed after the drop
- [ ] `[verify]` finding on policy-check order recorded with its URL

## 8. Stop and ask

Stop if: any subtest fails (report table, role, code; do not change the test or a policy); the fixture is missing; 25 tool calls.

## 9. Report

`docs/tasks/0205-report.md` (600 tokens max), as in 0200, plus the table count and the bite-test output. Set `Status: review`.

## Risk list

`backend/internal/db/rls_users_test.go` (the tenant-isolation proof for the API path).

## Owner steps

None.
