# 0225: `POST /v1/orgs`: onboarding creates the user's firm

Status: todo
Ticket: GO-API-10 | Depends on: 0215, 0221 | Base commit: 0c9c758 | Branch: task/0225-api-create-firm | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation: creates a tenant) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `createFirm`: validate the onboarding request against the contract, call `public.create_firm` as the signed-in user, and answer 201 with the new org and its inbound address parts, or a precise problem code.

## 2. Context

- Contract: `CreateFirmRequest` (required `name, ico, vatStatus, taxRegime, validFrom, address`; patterns and enums in `backend/api/openapi.yaml`), responses 201 `CreateFirmResponse {orgId, inboundEmailSlug, inboundEmailSecret}`, 400 `invalid_request`, 401, 409 `already_has_firm`, 422 `invalid_profile`.
- The generated strict server decodes JSON but does **not** enforce patterns, lengths or enums; the handler validates every field of the spec itself (one function `validateCreateFirm(req) error` returning `problem.E(problem.InvalidRequest, nil)`). Dates: pattern and `time.Parse("2006-01-02")`. Enum values: compare with the generated constants.
- Business rules stay in the database function (0015): `invalid_profile` for e.g. `platce` without `vatPeriod` or `pausalni_dan` with `platce`. The handler does not duplicate them.
- `onboarding.CreateFirm(ctx, tx, FirmInput)`, `ErrAlreadyHasFirm`, `ErrInvalidProfile`, `ErrNotAuthenticated` (0215). Map: already → 409; invalid → 422; not authenticated → 401.
- The web today (`apps/web/src/onboarding/actions.ts`) redirects to the Inbox on `already_has_firm` and builds the address `${slug}-${secret.toLowerCase()}@${domain}`; that stays on the web side.
- Rule 4: never log the request body, the name, ICO, DIČ, address or the returned secret. The access log already logs only method, route, status, duration, request id.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/api/createfirm.go | create | CreateFirm method, validateCreateFirm, mapping |
| backend/internal/api/createfirm_unit_test.go | create | validation table, no tag |
| backend/internal/api/server.go | edit | remove the CreateFirm stub only |
| backend/internal/api/createfirm_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `createfirm.go`: generated signature; principal check; `validateCreateFirm`; map camelCase request → `onboarding.FirmInput` (`houseNumber` → `HouseNumber`, …; `country` stays `"CZ"`); one `WithUser`; map errors as §2; 201 body from `onboarding.Firm`.
2. `createfirm_unit_test.go` (package `api`, to reach `validateCreateFirm`): a valid request (name "Testovací firma", ico "12345679", vatStatus neplatce, taxRegime pausalni_vydaje, pausalRate 60, validFrom "2026-01-01", address street "Ulice", houseNumber "1", city "Praha", zip "110 00", country "CZ") passes. Each of these alone fails: name "" and 201 × "a"; ico "1234567" and "1234567a"; dic "12345678" (no CZ); vatStatus "nope"; taxRegime "ucetnictvi"; pausalRate 50; pausalDanBand 4; validFrom "2026-02-30" and "01.01.2026"; zip "1100"; country "SK"; slugBase "-bad"; fuCode of 11 chars.
3. `server.go`: delete only the `CreateFirm` stub.
4. `createfirm_test.go` (package `api_test`): fake verifier; users prefixed `b8b8b8b8-0000-4000-8000-` inserted into `auth.users` with `dbtest.Exec`; cleanup deletes created orgs (by returned id) and users. Cases:
   - valid → 201; body has `orgId` (UUID), `inboundEmailSlug`, `inboundEmailSecret` (8 chars); `dbtest.Query1` shows the owner membership.
   - same user again → 409 `already_has_firm`.
   - second user, `vatStatus platce` without `vatPeriod` → 422 `invalid_profile`, and no membership row for that user.
   - second user, ico "1234" → 400 `invalid_request` (the database is never called: assert no new `organizations` row).
   - body `{"name":` (broken JSON) → 400 `invalid_request`.
   - no token → 401.
   - The access log buffer (`slog` to a `bytes.Buffer` in `Deps.Logger`) after the valid case contains none of: "Testovací", "12345679", "Ulice", the returned secret.
5. Run §6.

## 5. Do not touch

`gen`, the db tree, migration 0015, `apps/web`. Rules 3 and 4.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` and `cd backend && go test ./internal/api/... 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/api/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] Validation table and all DB cases pass; logs carry no personal data or secret

## 8. Stop and ask

Stop if: a spec rule cannot be checked without changing the spec; `create_firm` behaves differently from 0215's tests; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0225-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/api/createfirm.go` (tenant creation, input validation).

## Owner steps

None.
