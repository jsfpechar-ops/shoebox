# 0216: OpenAPI v1 spec and generated Go server interface

Status: todo
Ticket: GO-API-01 | Depends on: 0100 | Base commit: 0c9c758 | Branch: task/0216-openapi-spec-codegen | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Commit the API contract between `apps/web` and the Go backend as `backend/api/openapi.yaml` and generate the Go server interface from it, with a CI check that the generated code is fresh. The contract is the source of truth; nothing on either side is hand-written against it.

## 2. Context

- Plan: "Go exposes an HTTP API described by OpenAPI. The TypeScript client and types are generated from it, never hand-written. CI fails if the generated client is stale." "Money crosses the boundary as a decimal string, never a JSON number."
- Generator: `github.com/oapi-codegen/oapi-codegen/v2` as a Go 1.24 **tool** dependency (`go get -tool`), covered by the owner line of 2026-12-03 ("OpenAPI codegen (versions pinned in the briefs)"). Its generated code imports `github.com/oapi-codegen/runtime`; that is part of the same approval. Pin `@latest` at run time and write both versions in the report. `[verify]` on the oapi-codegen README that `std-http-server` (Go 1.22 `net/http` ServeMux) and `strict-server` are supported options in that version; record the URL.
- No `format: uuid` and no `format: date` (they pull in `google/uuid` and runtime date types); ids and dates are pattern strings. Patterns are documentation and client typing; the Go handlers validate (0222–0225).
- Optional means absent: the API never sends `null`. No `type: number` anywhere; `integer` only for `Problem.status`, `pausalRate`, `pausalDanBand` (0227 lints this).
- The job `go:` in `.github/workflows/ci.yml` (from 0100) has the step `cd backend && go test ./...`; add the freshness step before it.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/api/openapi.yaml | create | full text below |
| backend/api/oapi-codegen.yaml | create | generator config |
| backend/internal/api/gen/generate.go | create | `go:generate` line |
| backend/internal/api/gen/api.gen.go | create | generated, committed |
| backend/go.mod, backend/go.sum | edit | tool + runtime |
| .github/workflows/ci.yml | edit | job `go`: freshness step |
| docs/context/test-map.md | edit | one row |

No other file may change.

## 4. Steps

1. Create `backend/api/openapi.yaml` exactly:
   ```yaml
   openapi: 3.0.3
   info:
     title: Shoebox API
     version: 0.1.0
     description: >-
       Contract between apps/web and the Go backend (docs/tasks/go-migration-plan.md). Source of
       truth: the Go server interface and the TypeScript client are generated from this file. Money
       is a decimal string, never a JSON number. An optional property that is absent means unknown;
       the API never sends null. Errors are application/problem+json with a stable code.
   servers:
     - url: /
   security:
     - bearer: []
   paths:
     /v1/health:
       get:
         operationId: getHealth
         summary: The API runs and the database answers.
         security: []
         responses:
           '200':
             description: Healthy.
             content:
               application/json:
                 schema: { $ref: '#/components/schemas/Health' }
           '503': { $ref: '#/components/responses/Unavailable' }
           default: { $ref: '#/components/responses/Internal' }
     /v1/me:
       get:
         operationId: getMe
         summary: The signed-in user and their memberships, oldest first.
         responses:
           '200':
             description: The user.
             content:
               application/json:
                 schema: { $ref: '#/components/schemas/Me' }
           '401': { $ref: '#/components/responses/Unauthenticated' }
           default: { $ref: '#/components/responses/Internal' }
     /v1/orgs:
       post:
         operationId: createFirm
         summary: Onboarding. Creates the user's one organization.
         requestBody:
           required: true
           content:
             application/json:
               schema: { $ref: '#/components/schemas/CreateFirmRequest' }
         responses:
           '201':
             description: Created.
             content:
               application/json:
                 schema: { $ref: '#/components/schemas/CreateFirmResponse' }
           '400': { $ref: '#/components/responses/InvalidRequest' }
           '401': { $ref: '#/components/responses/Unauthenticated' }
           '409': { $ref: '#/components/responses/Conflict' }
           '422': { $ref: '#/components/responses/Unprocessable' }
           default: { $ref: '#/components/responses/Internal' }
     /v1/orgs/{orgId}/documents:
       parameters:
         - $ref: '#/components/parameters/OrgId'
       get:
         operationId: listInboxDocuments
         summary: The org's latest 100 documents, newest first (Inbox).
         responses:
           '200':
             description: The page.
             content:
               application/json:
                 schema: { $ref: '#/components/schemas/InboxPage' }
           '401': { $ref: '#/components/responses/Unauthenticated' }
           '403': { $ref: '#/components/responses/Forbidden' }
           default: { $ref: '#/components/responses/Internal' }
     /v1/orgs/{orgId}/documents/{documentId}:
       parameters:
         - $ref: '#/components/parameters/OrgId'
         - $ref: '#/components/parameters/DocumentId'
       get:
         operationId: getDocumentDetail
         summary: One document with its VAT recap and open checks.
         responses:
           '200':
             description: The document.
             content:
               application/json:
                 schema: { $ref: '#/components/schemas/DocumentDetail' }
           '401': { $ref: '#/components/responses/Unauthenticated' }
           '403': { $ref: '#/components/responses/Forbidden' }
           '404': { $ref: '#/components/responses/NotFound' }
           default: { $ref: '#/components/responses/Internal' }
   components:
     securitySchemes:
       bearer:
         type: http
         scheme: bearer
         bearerFormat: JWT
         description: The signed-in user's Supabase access token.
     parameters:
       OrgId:
         name: orgId
         in: path
         required: true
         schema: { $ref: '#/components/schemas/Uuid' }
       DocumentId:
         name: documentId
         in: path
         required: true
         schema: { $ref: '#/components/schemas/Uuid' }
     responses:
       Unauthenticated:
         description: No valid access token.
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       Forbidden:
         description: Not a member with the needed role (also for an unknown org).
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       NotFound:
         description: Not found in this org.
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       InvalidRequest:
         description: The request does not match the contract.
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       Conflict:
         description: Conflicts with the current state (code already_has_firm).
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       Unprocessable:
         description: Well-formed but rejected by a business rule (code invalid_profile).
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       Unavailable:
         description: A dependency is down.
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
       Internal:
         description: Unexpected error.
         content:
           application/problem+json:
             schema: { $ref: '#/components/schemas/Problem' }
     schemas:
       Uuid:
         type: string
         pattern: '^[0-9a-f]{8}-[0-9a-f]{4}-[1-8][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
       LegalDate:
         type: string
         description: A calendar date, YYYY-MM-DD.
         pattern: '^[0-9]{4}-[0-9]{2}-[0-9]{2}$'
       Timestamp:
         type: string
         format: date-time
       DecimalString:
         type: string
         description: Money amount, numeric(15,2) as text with exactly two decimals. Never a JSON number.
         pattern: '^-?(0|[1-9][0-9]{0,12})\.[0-9]{2}$'
         example: '1210.00'
       VatRatePct:
         type: string
         pattern: '^(0|[1-9][0-9]{0,2})\.[0-9]{2}$'
         example: '21.00'
       CurrencyCode:
         type: string
         pattern: '^[A-Z]{3}$'
       Amount:
         type: object
         required: [value, currency]
         properties:
           value: { $ref: '#/components/schemas/DecimalString' }
           currency: { $ref: '#/components/schemas/CurrencyCode' }
       MemberRole:
         type: string
         enum: [owner, member, accountant, viewer]
       DocumentStatus:
         type: string
         enum: [received, splitting, classifying, extracting, validating, categorizing, needs_review, ready, finalized, supporting, duplicate, failed]
       DocumentClass:
         type: string
         enum: [received_invoice, received_receipt, received_credit_note, received_advance_tax_doc, received_proforma, issued_invoice, issued_credit_note, platform_statement, settlement_statement, order_confirmation, delivery_note, bank_statement, government_filing, contract, other_supporting, non_document, unknown]
       Severity:
         type: string
         enum: [blocking, warning, info]
       ProblemCode:
         type: string
         enum: [unauthenticated, forbidden, not_found, invalid_request, already_has_firm, invalid_profile, rate_limited, unavailable, internal]
       Problem:
         type: object
         required: [status, code, title, requestId]
         properties:
           status: { type: integer, minimum: 400, maximum: 599 }
           code: { $ref: '#/components/schemas/ProblemCode' }
           title: { type: string, description: 'English, for developers and logs. The web shows the i18n text for code.' }
           requestId: { type: string }
       Health:
         type: object
         required: [status]
         properties:
           status: { type: string, enum: [ok] }
       Membership:
         type: object
         required: [orgId, orgName, role]
         properties:
           orgId: { $ref: '#/components/schemas/Uuid' }
           orgName: { type: string }
           role: { $ref: '#/components/schemas/MemberRole' }
       Me:
         type: object
         required: [userId, memberships]
         properties:
           userId: { $ref: '#/components/schemas/Uuid' }
           memberships:
             type: array
             items: { $ref: '#/components/schemas/Membership' }
       InboxDocument:
         type: object
         required: [id, status, class, createdAt, processing]
         properties:
           id: { $ref: '#/components/schemas/Uuid' }
           status: { $ref: '#/components/schemas/DocumentStatus' }
           class: { $ref: '#/components/schemas/DocumentClass' }
           title: { type: string, description: 'Supplier name, else the original file name.' }
           total: { $ref: '#/components/schemas/Amount' }
           issueDate: { $ref: '#/components/schemas/LegalDate' }
           createdAt: { $ref: '#/components/schemas/Timestamp' }
           processing: { type: boolean }
       InboxPage:
         type: object
         required: [items]
         properties:
           items:
             type: array
             maxItems: 100
             items: { $ref: '#/components/schemas/InboxDocument' }
       PayToAccount:
         type: object
         properties:
           account: { type: string }
           bankCode: { type: string }
           iban: { type: string }
           bic: { type: string }
       VatLine:
         type: object
         required: [ratePct, base, vat]
         properties:
           ratePct: { $ref: '#/components/schemas/VatRatePct' }
           base: { $ref: '#/components/schemas/DecimalString' }
           vat: { $ref: '#/components/schemas/DecimalString' }
       Check:
         type: object
         required: [ruleId, severity, params]
         properties:
           ruleId: { type: string }
           severity: { $ref: '#/components/schemas/Severity' }
           params:
             type: object
             additionalProperties: { type: string }
       DocumentFile:
         type: object
         required: [storagePath, mimeType]
         properties:
           storagePath: { type: string }
           mimeType: { type: string }
           name: { type: string }
       DocumentDetail:
         type: object
         required: [id, status, class, currency, createdAt, vatLines, checks]
         properties:
           id: { $ref: '#/components/schemas/Uuid' }
           status: { $ref: '#/components/schemas/DocumentStatus' }
           class: { $ref: '#/components/schemas/DocumentClass' }
           title: { type: string }
           currency: { $ref: '#/components/schemas/CurrencyCode' }
           createdAt: { $ref: '#/components/schemas/Timestamp' }
           documentNumber: { type: string }
           variableSymbol: { type: string }
           issueDate: { $ref: '#/components/schemas/LegalDate' }
           duzp: { $ref: '#/components/schemas/LegalDate' }
           dueDate: { $ref: '#/components/schemas/LegalDate' }
           totalNet: { $ref: '#/components/schemas/DecimalString' }
           totalVat: { $ref: '#/components/schemas/DecimalString' }
           totalGross: { $ref: '#/components/schemas/DecimalString' }
           payToAccount: { $ref: '#/components/schemas/PayToAccount' }
           vatLines:
             type: array
             items: { $ref: '#/components/schemas/VatLine' }
           checks:
             type: array
             items: { $ref: '#/components/schemas/Check' }
           file: { $ref: '#/components/schemas/DocumentFile' }
       VatStatus:
         type: string
         enum: [neplatce, identifikovana_osoba, platce]
       VatPeriod:
         type: string
         enum: [monthly, quarterly]
       TaxRegime:
         type: string
         enum: [danova_evidence, pausalni_vydaje, pausalni_dan]
       Address:
         type: object
         required: [street, houseNumber, city, zip, country]
         properties:
           street: { type: string, minLength: 1, maxLength: 200 }
           houseNumber: { type: string, minLength: 1, maxLength: 20 }
           orientationNumber: { type: string, maxLength: 20 }
           city: { type: string, minLength: 1, maxLength: 200 }
           zip: { type: string, pattern: '^[0-9]{3} ?[0-9]{2}$' }
           country: { type: string, enum: [CZ] }
       CreateFirmRequest:
         type: object
         required: [name, ico, vatStatus, taxRegime, validFrom, address]
         properties:
           name: { type: string, minLength: 1, maxLength: 200 }
           ico: { type: string, pattern: '^[0-9]{8}$' }
           dic: { type: string, pattern: '^CZ[0-9]{8,10}$' }
           vatStatus: { $ref: '#/components/schemas/VatStatus' }
           vatPeriod: { $ref: '#/components/schemas/VatPeriod' }
           taxRegime: { $ref: '#/components/schemas/TaxRegime' }
           pausalRate: { type: integer, enum: [80, 60, 40, 30] }
           pausalDanBand: { type: integer, enum: [1, 2, 3] }
           validFrom: { $ref: '#/components/schemas/LegalDate' }
           address: { $ref: '#/components/schemas/Address' }
           fuCode: { type: string, maxLength: 10 }
           mainActivityNace: { type: string, maxLength: 10 }
           slugBase: { type: string, pattern: '^[a-z0-9]([a-z0-9-]{0,28}[a-z0-9])?$' }
       CreateFirmResponse:
         type: object
         required: [orgId, inboundEmailSlug, inboundEmailSecret]
         properties:
           orgId: { $ref: '#/components/schemas/Uuid' }
           inboundEmailSlug: { type: string }
           inboundEmailSecret: { type: string }
   ```
2. `cd backend && go get -tool github.com/oapi-codegen/oapi-codegen/v2/cmd/oapi-codegen@latest 2>&1 | tail -5`.
3. `backend/api/oapi-codegen.yaml`:
   ```yaml
   package: gen
   output: api.gen.go
   generate:
     models: true
     std-http-server: true
     strict-server: true
   compatibility:
     always-prefix-enum-values: true
   ```
   (`output` is relative to the directory `go generate` runs in.) If the tool rejects a key, STOP and report the message.
4. `backend/internal/api/gen/generate.go`:
   ```go
   // Package gen is generated from backend/api/openapi.yaml. Do not edit api.gen.go by hand.
   package gen

   //go:generate go tool oapi-codegen -config ../../../api/oapi-codegen.yaml ../../../api/openapi.yaml
   ```
5. `cd backend && go generate ./internal/api/gen && go mod tidy && go build ./... 2>&1 | tail -30`. If `go build` needs `github.com/oapi-codegen/runtime`, `go get` it and record the version.
6. CI job `go`, insert before `cd backend && go test ./...`:
   ```yaml
      - name: Generated API server is fresh (backend/api/openapi.yaml)
        run: cd backend && go generate ./internal/api/gen && git diff --exit-code -- internal/api/gen
   ```
7. test-map row: `| \`backend/api/openapi.yaml\` (API contract) | \`cd backend && go generate ./internal/api/gen && go build ./...\`, then \`pnpm --filter @shoebox/api-client gen\` (after 0226) and both packages' tests |`.
8. Run §6.

## 5. Do not touch

`apps/`, `packages/`, other CI jobs. Rule 1 (no `number` type), rule 7 (only the codegen tool and its runtime).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` → no output
2. `cd backend && go test ./... 2>&1 | tail -30` → ok (nofloat passes: the generated file has no float because the spec has no number)
3. `cd backend && go generate ./internal/api/gen && git diff --stat -- internal/api/gen 2>&1 | tail -5` → empty (idempotent)
4. `grep -c "func.*StrictServerInterface\|type StrictServerInterface" backend/internal/api/gen/api.gen.go` → at least 1
5. `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] Spec committed verbatim; generated code builds; regeneration is a no-op; nofloat passes
- [ ] Report lists the oapi-codegen and runtime versions, and the generated names of the five strict operation methods

## 8. Stop and ask

Stop if: the generator needs a dependency other than its runtime (for example `google/uuid` or `kin-openapi` as a direct import of generated code: report it); the generated file contains `float`; 25 tool calls.

## 9. Report

`docs/tasks/0216-report.md` (600 tokens max), as in 0200, plus versions and method names. Set `Status: review`.

## Risk list

`backend/api/openapi.yaml` (the contract), `.github/workflows/ci.yml`.

## Owner steps

None.
