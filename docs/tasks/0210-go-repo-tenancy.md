# 0210: Go repository: memberships of the signed-in user

Status: todo
Ticket: GO-DB-11 | Depends on: 0203, 0113 | Base commit: 0c9c758 | Branch: task/0210-go-repo-tenancy | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the membership lookup the web app does today (`getOrgContext`) to a typed Go repository under the user scope. The API uses it for `GET /v1/me` (0223) and for org resolution (0222).

## 2. Context

- TS today (`apps/web/src/auth/org-context.ts`, verbatim):
  ```ts
      const { data, error } = await supabase
        .from('memberships')
        .select('org_id, role, organizations(name)')
        .eq('user_id', userId)
        .order('created_at', { ascending: true });
  ```
  "Runs under the user's session, so RLS (`memberships_select`: own orgs only) applies; the `user_id` filter keeps other members of the same org out. Fails closed."
- Table `memberships (org_id uuid, user_id uuid, role member_role, invited_by, prefs jsonb, created_at timestamptz, primary key (org_id, user_id))`; `organizations (id uuid, name text not null, ...)` (migration 0002).
- Repos live under `backend/internal/db/` and reach the transaction with `scope.Conn(tx)` (0201). `tx.UserID()` is the verified user; never take the user id as a separate parameter.
- `enums.MemberRole` and its constants come from `backend/internal/enums` (brief 0113; constant names like `enums.MemberRoleOwner`).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/tenancy/tenancy.go | create | MembershipsOf, MembershipIn |
| backend/internal/db/tenancy/tenancy_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `tenancy.go`:
   ```go
   package tenancy

   type Membership struct {
   	OrgID   string
   	OrgName string
   	Role    enums.MemberRole
   }

   // MembershipsOf returns the user's memberships, oldest first (then org id), as apps/web does.
   func MembershipsOf(ctx context.Context, tx *db.UserTx) ([]Membership, error)
   // MembershipIn returns the user's membership in orgID; ok=false when there is none or orgID is not a UUID.
   func MembershipIn(ctx context.Context, tx *db.UserTx, orgID string) (m Membership, ok bool, err error)
   ```
   SQL for `MembershipsOf` (one query, `$1` = `tx.UserID()`):
   ```sql
   select m.org_id::text, o.name, m.role::text
   from memberships m join organizations o on o.id = m.org_id
   where m.user_id = $1
   order by m.created_at asc, m.org_id asc
   ```
   `MembershipIn`: same with `and m.org_id = $2`, `limit 1`; return `ok=false` without a query when `!db.IsUUID(orgID)`. Return an empty non-nil slice when there are no rows. A role not `enums.IsValue("member_role", ...)` is an error.
2. `tenancy_test.go` (package `tenancy_test`): seed with `dbtest.SeedOrg` two orgs (ids prefixed `f1f1f1f1-0000-4000-8000-`): user U is owner of org 1 and viewer of org 2 (insert org 2's membership one second later: `dbtest.Exec(t, d, "update memberships set created_at = now() + interval '1 second' where org_id = $1 and user_id = $2", org2, U)`); user V is member of org 2 only. Cases:
   - U: `MembershipsOf` → `[{org1, "Org F1", owner}, {org2, "Org F2", viewer}]` in that order.
   - V: `MembershipsOf` → only org 2; V never sees U's membership rows even though both are in org 2.
   - U: `MembershipIn(org2)` → viewer, ok; `MembershipIn(<random v4 uuid>)` → ok=false; `MembershipIn("x")` → ok=false, err nil.
   - A user with no membership: empty slice, `len == 0`, not nil.
3. Run §6.

## 5. Do not touch

`backend/internal/db/*.go` (the scopes), migrations. Hard rule 3 (the query runs only through `*db.UserTx`).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/tenancy/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] Four cases pass; no `select *`; every value is a `$n` parameter

## 8. Stop and ask

Stop if: a scope helper from 0201/0203 is missing or named differently; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0210-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/tenancy/tenancy.go` (input to org resolution).

## Owner steps

None.
