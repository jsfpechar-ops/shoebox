# 0203: Go WithUser: user-scoped transactions under the Supabase RLS policies

Status: todo
Ticket: GO-DB-04 | Depends on: 0201, 0202 | Base commit: 0c9c758 | Branch: task/0203-go-with-user | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add `WithUser` and `WithAnonymous` on the `app_api` pool: one transaction that sets the verified user's JWT claims and switches to role `authenticated` (or `anon`). Every HTTP request of the Go API runs its queries here, so owner-only, accountant and viewer rules (05 §10.2) hold exactly as they do for the web app today.

## 2. Context

- The RLS suite does the same in TypeScript (`packages/db/test/rls/helpers.ts`, verbatim):
  ```ts
        const claims = JSON.stringify({ sub: uid, role: 'authenticated' });
        await tx`select set_config('request.jwt.claim.sub', ${uid}, true),
          set_config('request.jwt.claims', ${claims}, true)`;
      }
      await tx`set local role authenticated`;
  ```
- `auth.uid()` (Supabase; the local shim `packages/db/scripts/supabase-shim.sql` copies it):
  ```sql
  select nullif(coalesce(current_setting('request.jwt.claim.sub', true),
    (nullif(current_setting('request.jwt.claims', true), '')::jsonb ->> 'sub')), '')::uuid
  ```
- Policies use `app.user_org_ids()` / `app.user_has_role()`, both reading `auth.uid()` (migration 0002).
- `app_api` (0202): `login noinherit nobypassrls`, member of `authenticated` and `anon`, no table grant; without `set local role` every table raises 42501.
- `userID` must come only from a verified token (0219/0221). This package cannot check that; it only checks the UUID shape.
- Existing names (from 0200/0201): `Config{ServiceURL, WorkerURL, MaxConns}`, `DB{service, worker}`, `ErrNoPool`, `IsUUID`, `scope.NewUser`, `scope.UserTx`, `dbtest.Open/Exec/Query1/SeedOrg/SwapUser`, `export_test.go` with `WorkerPoolForTest`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/db.go | edit | `APIURL`, `api` pool, Ping order |
| backend/internal/db/user.go | create | WithUser, WithAnonymous |
| backend/internal/db/export_test.go | edit | `APIPoolForTest` |
| backend/internal/db/dbtest/dbtest.go | edit | `APIURL`, Open opens three pools |
| backend/internal/db/user_unit_test.go | create | no tag |
| backend/internal/db/user_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `db.go`: add `APIURL string // API_DATABASE_URL: role app_api; WithUser / WithAnonymous only` to `Config`, field `api *pgxpool.Pool` to `DB`; `Open` opens it like the others (error text `db: invalid api url`), `ErrNoURL` only when all three are empty; `Close` closes it; `Ping` order: worker, service, api.
2. Create `user.go`:
   ```go
   type UserTx = scope.UserTx
   var ErrInvalidUserID = errors.New("db: user id must be a UUID")
   var ErrScope = errors.New("db: role switch did not take effect")

   // WithUser runs fn in one transaction on the app_api pool as role authenticated with the JWT
   // claims {sub: userID, role: "authenticated"}. userID must come from a verified token.
   func (d *DB) WithUser(ctx context.Context, userID string, fn func(ctx context.Context, tx *UserTx) error) error
   // WithAnonymous runs fn as role anon without claims; every tenant table reads empty.
   func (d *DB) WithAnonymous(ctx context.Context, fn func(ctx context.Context, tx *UserTx) error) error
   ```
   Inside the transaction, in this order: (a) WithUser only: `select set_config('request.jwt.claims', $1, true), set_config('request.jwt.claim.sub', $2, true)` with `$1` = `json.Marshal(struct{Sub string \`json:"sub"\`; Role string \`json:"role"\`}{userID, "authenticated"})` and `$2` = userID; (b) the constant statement `set local role authenticated` (WithAnonymous: `set local role anon`); (c) `select current_user::text` must equal that role, else return `ErrScope`; (d) `fn(ctx, scope.NewUser(tx, userID))` (`""` for anonymous). Validation and `ErrNoPool` before any connection; error and panic semantics as WithTenant.
3. `export_test.go`: add `func (d *DB) APIPoolForTest() *pgxpool.Pool { return d.api }`.
4. `dbtest.go`: `func APIURL(t testing.TB) string` (env `API_DATABASE_URL`, else `SwapUser(ServiceURL(t), "app_api")`); `Open` passes all three URLs.
5. `user_unit_test.go`: `WithUser(ctx, "nope", fn)` → `ErrInvalidUserID`, fn not called; `WithUser` on a DB without `APIURL` → `ErrNoPool`.
6. Create `user_test.go`, implement until it passes, do not edit it:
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
   	orgU1   = "e0e0e0e0-0000-4000-8000-0000000000e1"
   	orgU2   = "e0e0e0e0-0000-4000-8000-0000000000e2"
   	ownerU1 = "e0e0e0e0-0000-4000-8000-00000e100001"
   	viewU1  = "e0e0e0e0-0000-4000-8000-00000e100004"
   	ownerU2 = "e0e0e0e0-0000-4000-8000-00000e200001"
   	noOrgU  = "e0e0e0e0-0000-4000-8000-00000e900009"
   )

   func seedU(t *testing.T, d *db.DB) {
   	dbtest.SeedOrg(t, d, orgU1, "Org U1",
   		dbtest.Member{UserID: ownerU1, Role: "owner"}, dbtest.Member{UserID: viewU1, Role: "viewer"})
   	dbtest.SeedOrg(t, d, orgU2, "Org U2", dbtest.Member{UserID: ownerU2, Role: "owner"})
   }

   func visibleOrgs(t *testing.T, ctx context.Context, tx *db.UserTx) []string {
   	rows, err := scope.Conn(tx).Query(ctx, `select id::text from organizations order by 1`)
   	if err != nil {
   		t.Fatal(err)
   	}
   	defer rows.Close()
   	var out []string
   	for rows.Next() {
   		var id string
   		if err := rows.Scan(&id); err != nil {
   			t.Fatal(err)
   		}
   		out = append(out, id)
   	}
   	return out
   }

   func TestWithUserSeesOnlyOwnOrgs(t *testing.T) {
   	d := dbtest.Open(t)
   	seedU(t, d)
   	err := d.WithUser(context.Background(), ownerU1, func(ctx context.Context, tx *db.UserTx) error {
   		var user, uid string
   		if err := scope.Conn(tx).QueryRow(ctx, `select current_user::text, auth.uid()::text`).Scan(&user, &uid); err != nil {
   			return err
   		}
   		if user != "authenticated" || uid != ownerU1 || tx.UserID() != ownerU1 {
   			t.Fatalf("got role %q uid %q", user, uid)
   		}
   		if got := visibleOrgs(t, ctx, tx); len(got) != 1 || got[0] != orgU1 {
   			t.Fatalf("want [orgU1], got %v", got)
   		}
   		return nil
   	})
   	if err != nil {
   		t.Fatal(err)
   	}
   }

   func TestWithUserCannotWriteAnotherOrg(t *testing.T) {
   	d := dbtest.Open(t)
   	seedU(t, d)
   	ctx := context.Background()
   	_ = d.WithUser(ctx, ownerU1, func(ctx context.Context, tx *db.UserTx) error {
   		tag, err := scope.Conn(tx).Exec(ctx, `update organizations set name = 'x' where id = $1`, orgU2)
   		if err != nil || tag.RowsAffected() != 0 {
   			t.Fatalf("update U2: %d rows, %v", tag.RowsAffected(), err)
   		}
   		return nil
   	})
   	err := d.WithUser(ctx, ownerU1, func(ctx context.Context, tx *db.UserTx) error {
   		_, err := scope.Conn(tx).Exec(ctx, `insert into taxpayer_profiles (org_id, valid_from, vat_status, tax_regime, legal_name, ico, address)
   			values ($1, '2026-01-01', 'neplatce', 'pausalni_vydaje', 'X', '00000009', '{}')`, orgU2)
   		return err
   	})
   	if code := db.PgCode(err); code != "42501" {
   		t.Fatalf("insert for U2: want 42501, got %q (%v)", code, err)
   	}
   }

   func TestWithUserViewerCannotWrite(t *testing.T) {
   	d := dbtest.Open(t)
   	seedU(t, d)
   	_ = d.WithUser(context.Background(), viewU1, func(ctx context.Context, tx *db.UserTx) error {
   		tag, err := scope.Conn(tx).Exec(ctx, `update organizations set name = 'viewer edit' where id = $1`, orgU1)
   		if err != nil || tag.RowsAffected() != 0 {
   			t.Fatalf("viewer update: %d rows, %v", tag.RowsAffected(), err)
   		}
   		return nil
   	})
   }

   func TestWithUserWithoutMembershipSeesNothing(t *testing.T) {
   	d := dbtest.Open(t)
   	seedU(t, d)
   	_ = d.WithUser(context.Background(), noOrgU, func(ctx context.Context, tx *db.UserTx) error {
   		if got := visibleOrgs(t, ctx, tx); len(got) != 0 {
   			t.Fatalf("want none, got %v", got)
   		}
   		return nil
   	})
   }

   func TestWithAnonymousSeesNothing(t *testing.T) {
   	d := dbtest.Open(t)
   	seedU(t, d)
   	_ = d.WithAnonymous(context.Background(), func(ctx context.Context, tx *db.UserTx) error {
   		var user string
   		if err := scope.Conn(tx).QueryRow(ctx, `select current_user::text`).Scan(&user); err != nil || user != "anon" {
   			t.Fatalf("role %q %v", user, err)
   		}
   		// anon has no grant on tenant tables (0002 grants authenticated only): 42501 or zero rows.
   		_, err := scope.Conn(tx).Exec(ctx, `select 1 from organizations limit 1`)
   		if err != nil && db.PgCode(err) != "42501" {
   			t.Fatalf("unexpected %v", err)
   		}
   		return nil
   	})
   }

   func TestClaimsAndRoleDoNotLeakAfterCommit(t *testing.T) {
   	full := dbtest.Open(t)
   	seedU(t, full)
   	ctx := context.Background()
   	one, err := db.Open(ctx, db.Config{APIURL: dbtest.APIURL(t), MaxConns: 1})
   	if err != nil {
   		t.Fatal(err)
   	}
   	defer one.Close()
   	if err := one.WithUser(ctx, ownerU1, func(ctx context.Context, tx *db.UserTx) error { return nil }); err != nil {
   		t.Fatal(err)
   	}
   	var user, claims string
   	pool := one.APIPoolForTest()
   	if err := pool.QueryRow(ctx, `select current_user::text, coalesce(current_setting('request.jwt.claims', true), '')`).Scan(&user, &claims); err != nil {
   		t.Fatal(err)
   	}
   	if user != "app_api" || claims != "" {
   		t.Fatalf("leaked: role %q claims %q", user, claims)
   	}
   	_, err = pool.Exec(ctx, `select count(*) from organizations`)
   	if code := db.PgCode(err); code != "42501" {
   		t.Fatalf("app_api itself must have no table privilege, got %q (%v)", code, err)
   	}
   }

   func TestWithUserRollsBackOnError(t *testing.T) {
   	d := dbtest.Open(t)
   	seedU(t, d)
   	boom := errors.New("boom")
   	err := d.WithUser(context.Background(), ownerU1, func(ctx context.Context, tx *db.UserTx) error {
   		if _, err := scope.Conn(tx).Exec(ctx, `update organizations set name = 'rolled back' where id = $1`, orgU1); err != nil {
   			t.Fatal(err)
   		}
   		return boom
   	})
   	if !errors.Is(err, boom) {
   		t.Fatalf("want boom, got %v", err)
   	}
   	if got := dbtest.Query1(t, d, `select name from organizations where id = $1`, orgU1); got != "Org U1" {
   		t.Fatalf("name changed to %q", got)
   	}
   }
   ```
7. Run §6.

## 5. Do not touch

`packages/`, `apps/`, migrations, `tenant.go`, `scope.go`. Hard rules 3 and 4. No dependency.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` and `cd backend && go test ./internal/db/... 2>&1 | tail -30`
2. Local DB as in the test-map row `backend/internal/db` (0202 must be merged so `pnpm db:migrate` creates `app_api`), then `cd backend && go test -tags dbtest -count=1 -p 1 ./internal/db/... 2>&1 | tail -30` → ok
3. Prove the guard: temporarily delete the `set local role authenticated` statement, run 2, expect FAIL (42501 or ErrScope); restore; rerun → ok.

## 7. Acceptance

- [ ] All seven DB tests and the unit tests pass; step 3 showed the failure and the restore
- [ ] The claims JSON is built with `encoding/json`, the role statements are constants, nothing is string-concatenated into SQL

## 8. Stop and ask

Stop if: `app_api` does not exist after `pnpm db:migrate` (0202 not merged); a test fails twice; a fix seems to need a migration; 25 tool calls.

## 9. Report

`docs/tasks/0203-report.md` (600 tokens max), as in 0201. Set `Status: review`.

## Risk list

`backend/internal/db/user.go` (user scope, RLS), `backend/internal/db/db.go`.

## Owner steps

None.
