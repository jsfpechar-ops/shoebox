# 0224: `GET` Inbox documents and document detail

Status: todo
Ticket: GO-API-09 | Depends on: 0211, 0222 | Base commit: 0c9c758 | Branch: task/0224-api-documents | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `listInboxDocuments` and `getDocumentDetail`: org check first, then the typed reads, with every amount sent as a decimal string. These are the two reads the Inbox and the document page need.

## 2. Context

- Contract (`backend/api/openapi.yaml`): `listInboxDocuments` → 200 `InboxPage {items: InboxDocument[]}`, 401, 403; `getDocumentDetail` → 200 `DocumentDetail`, 401, 403, 404. Optional fields are **absent** when unknown, never `null`.
- Order per request, all in one `d.WithUser` transaction: `orgauth.Require(ctx, tx, orgId, orgauth.Read)` (0222) → `documents.ListInbox` / `documents.GetDetail` (0211). Detail: `documentId` not a UUID or not found → 404 `not_found` (the org check already passed, so 404 reveals nothing about other orgs).
- Mapping: `documents.Amount{Value, Currency}` → `Amount{value, currency}`; `*string` → optional; `CreatedAt` → `Timestamp` in UTC; `Check.Params` → `params` (a map of strings, `{}` when empty); `VatLines`/`Checks` → arrays, `[]` when empty.
- Generated names: read `backend/internal/api/gen/api.gen.go`; do not edit it.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/api/documents.go | create | two strict methods + mapping |
| backend/internal/api/server.go | edit | remove the two stubs only |
| backend/internal/api/documents_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `documents.go`: `ListInboxDocuments` and `GetDocumentDetail` (generated signatures), principal check as in 0223, then the transaction above. A `problem.Forbidden` error from `Require` → the generated 403 response; a not-found → 404; other errors returned.
2. `server.go`: delete only those two stubs.
3. `documents_test.go` (package `api_test`): fake verifier as in 0223. Seed exactly like brief 0211 §4 step 3 but with ids prefixed `a7a7a7a7-0000-4000-8000-` (org G1 with documents D1, D2, D3 deleted; org G2 with D4; users U1 owner of G1, V1 viewer of G1, U2 owner of G2). Cases:
   - U1 `GET /v1/orgs/G1/documents` → 200; items D2, D1; D1 `"total":{"value":"1210.00","currency":"CZK"}` (assert on the raw body bytes that `"value":"1210.00"` appears, i.e. a string, and that `1210` never appears without quotes); D2 has no `total` and no `title` key.
   - V1 (viewer) → 200 (read is allowed for every role).
   - U2 `GET /v1/orgs/G1/documents` → 403 `forbidden`; U1 `GET /v1/orgs/<random uuid>/documents` → 403; `GET /v1/orgs/not-a-uuid/documents` → 403.
   - U1 detail G1/D1 → 200 with `totalGross "1210.00"`, `vatLines [{"ratePct":"21.00","base":"1000.00","vat":"210.00"}]`, two checks with `MATH_A` first and `params.expected == "1210.5"`, `file.name == "faktura.pdf"`.
   - U1 detail G1/D4 (another org's document under U1's org) → 404; G1/D3 (deleted) → 404; G1/`x` → 404; U2 detail G1/D1 → 403.
   - No token → 401 on both routes.
4. Run §6.

## 5. Do not touch

`gen`, the db tree, other handlers. Rules 1 and 3.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` and `cd backend && go test ./... 2>&1 | tail -30` (nofloat included)
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/api/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All cases pass; amounts are JSON strings in the raw body; no `null` in any response body (`bytes.Contains(body, []byte("null"))` is false for every 200 above)

## 8. Stop and ask

Stop if: the generated types send `null` for absent optionals (report: the spec or the generator config needs a change, which is 0216's file); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0224-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/api/documents.go` (cross-org reads, amounts).

## Owner steps

None.
