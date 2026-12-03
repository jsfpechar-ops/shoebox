# 0223: `GET /v1/me`: the signed-in user and their memberships

Status: todo
Ticket: GO-API-08 | Depends on: 0210, 0221 | Base commit: 0c9c758 | Branch: task/0223-api-get-me | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `getMe`: return the verified user id and their memberships (org id, name, role), oldest first. The web uses it to build the org switcher and pick the active org, which it does today with a direct Supabase query.

## 2. Context

- Contract (`backend/api/openapi.yaml`): `Me {userId: Uuid, memberships: Membership[]}`, `Membership {orgId, orgName, role}`; responses 200, 401, default.
- `auth.PrincipalFrom(ctx)` (0221), `d.WithUser(ctx, userID, fn)` (0203), `tenancy.MembershipsOf(ctx, tx)` (0210), `problem.From` (0217).
- The handler type is `handlers` in `backend/internal/api/server.go` (0218); it implements the generated strict interface. Read the generated `GetMe` request/response types in `backend/internal/api/gen/api.gen.go`; do not edit that file.
- `memberships` must be `[]` (not `null`) for a user without an org: the web sends such a user to onboarding.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/api/me.go | create | the GetMe method |
| backend/internal/api/server.go | edit | remove the GetMe stub only |
| backend/internal/api/me_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `me.go`: `func (h *handlers) GetMe(ctx context.Context, _ gen.GetMeRequestObject) (gen.GetMeResponseObject, error)` (use the generated names). No principal → the generated 401 response with `problem.Unauthenticated`. Else `WithUser` + `MembershipsOf`; map to `gen.Me`; an error → return it (the strict response error hook from 0218 turns it into a problem).
2. `server.go`: delete only the `GetMe` stub.
3. `me_test.go` (package `api_test`): a fake verifier that maps `Bearer u1` / `Bearer u2` to two user ids; `api.NewHandler(api.Deps{DB: dbtest.Open(t), Auth: fake})`; seed with `dbtest.SeedOrg` (ids prefixed `f6f6f6f6-0000-4000-8000-`): u1 owner of org P1 ("Firma P1"), viewer of org P2 (later `created_at`); u2 has no membership (insert into `auth.users` only). Cases:
   - u1 → 200, JSON exactly `{"userId":"<u1>","memberships":[{"orgId":"<P1>","orgName":"Firma P1","role":"owner"},{"orgId":"<P2>","orgName":"Firma P2","role":"viewer"}]}` (compare after `json.Unmarshal` into `map[string]any`).
   - u2 → 200, `"memberships":[]` literally in the body.
   - no token → 401 `unauthenticated`.
4. Run §6.

## 5. Do not touch

`gen`, the db tree, other handlers. Rule 3.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` and `cd backend && go test ./internal/api/... 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/api/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] Three cases pass; `[]` for no memberships

## 8. Stop and ask

Stop if: the generated types differ so much that the mapping is unclear; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0223-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/api/me.go`.

## Owner steps

None.
