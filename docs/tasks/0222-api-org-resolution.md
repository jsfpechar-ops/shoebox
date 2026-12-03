# 0222: Org resolution and the role matrix in Go

Status: todo
Ticket: GO-API-07 | Depends on: 0210, 0217, 0221 | Base commit: 0c9c758 | Branch: task/0222-api-org-resolution | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation: authorization) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

One Go function every org route calls first: it checks, inside the user's transaction, that the signed-in user is a member of the org in the path with a role allowed for the action, and answers `forbidden` otherwise (never "not found"). RLS stays the second wall; this is the first.

## 2. Context

- Web today (`apps/web/src/auth/authz.ts`, read only), verbatim:
  ```ts
  export const ROLE_MATRIX: Readonly<Record<AuthzAction, readonly MemberRole[]>> = {
    read: ['owner', 'member', 'accountant', 'viewer'],
    documents_write: ['owner', 'member'],
    review_answer: ['owner', 'member', 'accountant'],
    comments: ['owner', 'member', 'accountant'],
    filings: ['owner', 'member'],
    accountant_packages: ['owner', 'member', 'accountant'],
    org_settings: ['owner'],
    org_export: ['owner'],
  };
  /**
   * Deny by default: `ok` only when the user is a member of `orgId` with one of `roles`. A non-member
   * gets `forbidden`, never "not found", so the answer does not reveal whether the org exists (V4.2).
   */
  ```
  "Change only with a spec change" (M12 §4.4). Go keeps a copy until the cut-over deletes the web one; a Go test pins it to the literal above.
- `tenancy.MembershipIn(ctx, tx *db.UserTx, orgID) (Membership, bool, error)` (0210); `problem.E(problem.Forbidden, nil)` (0217); `auth.PrincipalFrom` (0221).
- The check runs inside the same `WithUser` transaction as the route's queries (one transaction per request, no time-of-check gap).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/api/orgauth/orgauth.go | create | Action, Matrix, Org, Require |
| backend/internal/api/orgauth/orgauth_unit_test.go | create | matrix pinned, no tag |
| backend/internal/api/orgauth/orgauth_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `orgauth.go`:
   ```go
   package orgauth

   type Action string
   const (
   	Read               Action = "read"
   	DocumentsWrite     Action = "documents_write"
   	ReviewAnswer       Action = "review_answer"
   	Comments           Action = "comments"
   	Filings            Action = "filings"
   	AccountantPackages Action = "accountant_packages"
   	OrgSettings        Action = "org_settings"
   	OrgExport          Action = "org_export"
   )
   // matrix is M12 §4.4, copied from apps/web/src/auth/authz.ts ROLE_MATRIX. Change only with a spec change.
   var matrix = map[Action][]enums.MemberRole{ /* exactly the literal in §2 */ }
   // Allowed reports whether role may do action (false for an unknown action).
   func Allowed(action Action, role enums.MemberRole) bool

   type Org struct {
   	ID     string
   	UserID string
   	Role   enums.MemberRole
   }
   // Require returns the org when tx's user is a member of orgID with a role allowed for action.
   // Every failure (bad UUID, no membership, role not allowed, unknown action) is problem Forbidden;
   // a database error is returned as is.
   func Require(ctx context.Context, tx *db.UserTx, orgID string, action Action) (Org, error)
   ```
2. `orgauth_unit_test.go`: the 8 × 4 table of `Allowed(action, role)` written out literally from §2 (32 rows); `Allowed("nope", owner)` false.
3. `orgauth_test.go` (package `orgauth_test`): seed org O1 with four users (one per role) and org O2 with an owner (`dbtest.SeedOrg`, ids prefixed `e5e5e5e5-0000-4000-8000-`). For each of the four O1 users and each of the 8 actions, inside `d.WithUser`: `Require(O1, action)` returns `Org{O1, user, role}` when allowed, else an error with `problem.From(err) == problem.Forbidden`. Plus: O1 owner on O2 → Forbidden; O1 owner on a random v4 UUID → Forbidden; on `"not-a-uuid"` → Forbidden and no query (fine to only assert the code); unknown action → Forbidden.
4. Run §6.

## 5. Do not touch

`apps/web/src/auth/authz.ts` (read only), the db tree. Rule 3.

## 6. Commands

1. `cd backend && go test ./internal/api/orgauth/ 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/api/orgauth/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] 32-row matrix test and all DB cases pass; every denial is `forbidden`, never `not_found`

## 8. Stop and ask

Stop if: the TS matrix differs from §2; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0222-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/api/orgauth/orgauth.go` (authorization).

## Owner steps

None.
