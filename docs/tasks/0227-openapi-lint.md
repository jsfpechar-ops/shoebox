# 0227: Contract lint: no JSON numbers for money, problems everywhere, auth on every route

Status: todo
Ticket: GO-API-12 | Depends on: 0216 | Base commit: 0c9c758 | Branch: task/0227-openapi-lint | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

A Go test that loads `backend/api/openapi.yaml` and fails when a change breaks a contract rule: a number type, an error response that is not a Problem, a route without auth or without 401/403, an amount that is not a `DecimalString`. Later briefs that add endpoints get these rules for free.

## 2. Context

- Parser: `github.com/getkin/kin-openapi/openapi3`, already in `backend/go.sum` as oapi-codegen's own parser (0216). Making it a direct test dependency falls under the 2026-12-03 owner line "OpenAPI codegen"; use **the version already in go.sum** (`cd backend && go list -m github.com/getkin/kin-openapi`) with `go get github.com/getkin/kin-openapi@<that version>`, and report that it moved from indirect to direct. If it is not in go.sum at all, STOP.
- In recent kin-openapi, `Schema.Type` is `*openapi3.Types` with `Is("number")`; older versions use a string. Read the version's API (`go doc github.com/getkin/kin-openapi/openapi3 Schema`) before writing the walk. `[verify]` and report which.
- Rules (from the plan and 0216):
  1. `doc.Validate(ctx)` passes.
  2. No schema anywhere (components, inline, items, properties, additionalProperties, allOf/oneOf/anyOf) has type `number`. Type `integer` only at `Problem.status`, `CreateFirmRequest.pausalRate`, `CreateFirmRequest.pausalDanBand`.
  3. Every operation has an `operationId`. Every operation except `getHealth` uses the global `bearer` security (operation `Security` is nil) and declares `401`. `getHealth` has `security: []`.
  4. Every response with a status ≥ 400 or `default` has exactly one content type `application/problem+json` whose schema is `#/components/schemas/Problem`.
  5. Every operation on a path containing `{orgId}` declares `403`.
  6. These properties must be `$ref: '#/components/schemas/DecimalString'`: `Amount.value`, `VatLine.base`, `VatLine.vat`, `DocumentDetail.totalNet`, `DocumentDetail.totalVat`, `DocumentDetail.totalGross`; and any property whose name matches `(?i)(amount|total|gross|net)` anywhere must be a `DecimalString` ref or an `Amount` ref.
  7. `DecimalString.pattern` equals `^-?(0|[1-9][0-9]{0,12})\.[0-9]{2}$` exactly.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/api/openapi_test.go | create | package `api_contract_test`, the seven rules |
| backend/go.mod, backend/go.sum | edit | kin-openapi direct |

No other file may change.

## 4. Steps

1. Check the version (§2) and `go get` it.
2. `backend/api/openapi_test.go`: one `TestContract` with a subtest per rule; a recursive `walk(name string, s *openapi3.SchemaRef, visit func(path string, s *openapi3.Schema))` with a visited set (refs can repeat). Error messages name the JSON path, e.g. `components.schemas.InboxDocument.properties.total`.
3. Prove each of rules 2, 4, 6 bites: in a scratch copy (`cp api/openapi.yaml "${TMPDIR:-/tmp}/openapi-probe.yaml"`), let the test read the path from env `OPENAPI_FILE` (default `openapi.yaml`), change `Amount.value` to `type: number`, run with `OPENAPI_FILE="${TMPDIR:-/tmp}/openapi-probe.yaml"`, expect rules 2 and 6 to fail; restore and change `Forbidden`'s content type to `application/json`, expect rule 4 to fail. Never edit the real spec.
4. Run §6.

## 5. Do not touch

`backend/api/openapi.yaml` (0216's file; if it breaks a rule, STOP and report), generated code. Rules 1 and 7.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. `cd backend && go test ./api/ 2>&1 | tail -30` → ok
3. `cd backend && go test ./... 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] `TestContract` passes on the spec; the three probe runs failed as expected (outputs in the report)
- [ ] kin-openapi version unchanged from go.sum, now direct

## 8. Stop and ask

Stop if: kin-openapi is not already in go.sum; the real spec fails a rule; a rule needs a spec change; 25 tool calls.

## 9. Report

`docs/tasks/0227-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/api/openapi_test.go` (guards the money-as-string rule).

## Owner steps

None.
