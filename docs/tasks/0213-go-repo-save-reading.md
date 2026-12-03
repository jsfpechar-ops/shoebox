# 0213: Go repository: save a successful reading (amounts, VAT recap, fields, checks)

Status: todo
Ticket: GO-DB-14 | Depends on: 0211, 0212 | Base commit: 0c9c758 | Branch: task/0213-go-repo-save-reading | PR base: main
Executor: Opus 5.5 (reason: critical, money-moving path: writes totals and the VAT recap) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `saveDocumentReading` to Go: in one tenant transaction it records the extraction run and writes the document's amounts, VAT recap, extracted fields and open checks. Amounts are exact decimal strings and the database can never round them silently.

## 2. Context

- TS source of truth (`packages/db/src/document-reading.ts`, read only). Order of writes, verbatim in substance:
  1. `insert into extraction_runs (org_id, document_id, stage 'extract', method 'llm', ok true, model, prompt_version, attempt, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, latency_ms) returning id`
  2. `update documents set ...patch, class, status where id = documentId and org_id = orgId`
  3. `delete from document_vat_summary where org_id and document_id`; insert each recap row `(org_id, document_id, vat_rate_type, vat_rate_pct, base, vat)`
  4. `update document_fields set is_current = false where org_id and document_id and is_current`; insert each field `(org_id, document_id, field_key, value_text, source 'llm', extraction_run_id = run id, is_current true)`
  5. `delete from validation_results where org_id and document_id and state = 'open'`; insert each check `(org_id, document_id, rule_id, rule_version, severity, params)` **on conflict do nothing**
  6. return the run id
  The TS `ReadingPatch` fields: `class, classSource 'llm', direction 'in', taxDocStatus ('full_tax_document'|'not_tax_document'|'unknown'), partnerSnapshot, buyerSnapshot (Record<string,string|null>|null), documentNumber, variableSymbol, issueDate, duzp, dueDate, currency, totalNet, totalVat, totalGross (string|null), paymentMethod ('bank_transfer'|'card'|'cash'|'cod'|'other'|null), payToAccount (Record|null), isPaidPerDocument (boolean|null)`; document `status` is `'ready'|'needs_review'|'supporting'`.
- **Cross-tenant hazard to close:** the foreign keys of `extraction_runs`, `document_vat_summary`, `document_fields`, `validation_results` reference `documents(id)` only; an FK check does not see RLS, so a document id of another org would create rows of org A pointing at org B's document. Go therefore starts with `select 1 from documents where id = $1 and org_id = $2 and deleted_at is null for update` and returns `ErrNotFound` before any write. (The TS function has the same gap; note it in the report under Questions.)
- **Update (2026-12-03):** the TypeScript function gets the same guard in brief 0254, which merges first. Go and TypeScript must then behave the same; the vectors/tests for the guard come from 0254. `recordFailedRead` has the same foreign-key gap and is not covered by 0254: guard it the same way here and report it.
- **No silent rounding:** Postgres casts `'12.345'` to `numeric(15,2)` as `12.35` without an error. Go accepts an amount only if it matches `^-?(0|[1-9][0-9]{0,12})(\.[0-9]{1,2})?$` (at most two decimals) and a VAT rate only `^(0|[1-9][0-9]{0,2})(\.[0-9]{1,2})?$`; otherwise `ErrBadAmount`, nothing written. Amounts go in as `$n::numeric`. No float, no `pgtype.Numeric`. TS accepts more; list this difference in the report.
- Currency: `^[A-Z]{3}$`. Dates: `^[0-9]{4}-[0-9]{2}-[0-9]{2}$` and `time.Parse("2006-01-02")` ok. `params`: a `json.RawMessage` that must be a JSON object (`json.Valid` and first non-space byte `{`), passed as `$n::jsonb`; snapshots and pay-to marshal from `map[string]*string`.
- Org from `tx.OrgID()` only (as 0212).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/reading/save.go | create | SaveDocumentReading + validation |
| backend/internal/db/reading/save_unit_test.go | create | validation table, no tag |
| backend/internal/db/reading/save_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `save.go`:
   ```go
   type ReadingPatch struct {
   	Class             enums.DocumentClass
   	TaxDocStatus      enums.TaxDocStatus // full_tax_document | not_tax_document | unknown only
   	PartnerSnapshot   map[string]*string
   	BuyerSnapshot     map[string]*string
   	DocumentNumber    *string
   	VariableSymbol    *string
   	IssueDate, Duzp, DueDate *string
   	Currency          string
   	TotalNet, TotalVat, TotalGross *string
   	PaymentMethod     *string // bank_transfer | card | cash | cod | other
   	PayToAccount      map[string]*string
   	IsPaidPerDocument *bool
   }
   type VatRow struct{ RateType enums.VatRateType; RatePct, Base, Vat string }
   type Field struct{ Key, ValueText string }
   type CheckRow struct {
   	RuleID      string
   	RuleVersion int
   	Severity    enums.Severity // blocking | warning
   	Params      json.RawMessage
   }
   type Run struct {
   	Model, PromptVersion string
   	Attempt, InputTokens, OutputTokens, CacheReadTokens, CacheWriteTokens, LatencyMs int
   }
   type ReadingWrite struct {
   	DocumentID  string
   	Status      enums.DocumentStatus // ready | needs_review | supporting
   	Patch       ReadingPatch
   	VatSummary  []VatRow
   	Fields      []Field
   	Validations []CheckRow
   	Run         Run
   }
   var ErrNotFound = errors.New("reading: document not found in this org")
   var ErrBadAmount = errors.New("reading: amount or rate is not an exact decimal with at most 2 places")
   var ErrBadWrite = errors.New("reading: invalid reading")

   // SaveDocumentReading validates w, then writes it in the caller's tenant transaction; returns the run id.
   func SaveDocumentReading(ctx context.Context, tx *db.TenantTx, w ReadingWrite) (string, error)
   ```
   The update sets `class_source = 'llm'` and `direction = 'in'` as constants (as TS). Validation happens fully before the first statement. Token counts and latency: 0..2147483647; attempt 1..32767; rule version ≥ 1.
2. `save_unit_test.go`: table over a valid `ReadingWrite` with one field changed each: amount `"12.345"`, `"1e3"`, `"1 210.00"`, `""` → `ErrBadAmount`; `"1210"`, `"1210.5"`, `"-0.50"` → accepted; rate `"21"` accepted, `"1000"` rejected; currency `"czk"` → `ErrBadWrite`; date `"2026-02-30"` → `ErrBadWrite`; status `received` → `ErrBadWrite`; severity `info` → `ErrBadWrite`; params `[]`/`"x"` → `ErrBadWrite`. (Expose validation as unexported `validate(w) error` and test it from `package reading`.)
3. `save_test.go` (package `reading_test`): seed as in 0212 (orgs prefixed `c3c3c3c3-0000-4000-8000-`). Through `d.WithTenant(R1)`:
   - Save a reading for docR1 (status `ready`, totals `"1000.00" "210.00" "1210.00"`, one VAT row standard `21.00`, two fields, one blocking check with params `{"expected":"1210.00"}`) → run id is a UUID; `dbtest.Query1` shows `total_gross::text = '1210.00'`, `status = 'ready'`, `class_source = 'llm'`, 1 recap row, 2 current fields linked to the run, 1 open check.
   - Save again with a different recap (`12.00`) and one field, no checks → 1 recap row (`12.00`), 1 current field + 2 not current, 0 open checks, 2 runs.
   - Totals `"1210.5"` stored as `1210.50` (exact, no rounding).
   - R1 scope with docR2 (org R2's document) → `ErrNotFound`, and `select count(*) from extraction_runs where document_id = docR2` is 0.
   - A failing statement mid-way: two `VatRow`s with the same `standard` / `21.00` (primary key `(document_id, vat_rate_type, vat_rate_pct)`) → `db.PgCode(err) == "23505"` returned from `WithTenant`, and afterwards the document still has the state of the previous case (run count unchanged, totals unchanged): the caller's transaction rolled back everything.
4. Run §6.

## 5. Do not touch

`packages/db/src/document-reading.ts` (read only), `backend/internal/db/reading/reading.go` (0212), the scopes, migrations. Rules 1, 3, 4.

## 6. Commands

1. `cd backend && go test ./... 2>&1 | tail -30` (unit + nofloat)
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/reading/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All unit and DB cases pass; no float, no `pgtype.Numeric`, no string-built SQL
- [ ] The cross-org case writes nothing; the report lists the differences from TS (org check, strict decimals) and the TS gap as a question

## 8. Stop and ask

Stop if: the TS order of writes differs from §2; a validation rule would reject a value the TS pipeline produces today (report the value shape, do not loosen); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0213-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/reading/save.go` (amounts, VAT recap, cross-org guard).

## Owner steps

None.
