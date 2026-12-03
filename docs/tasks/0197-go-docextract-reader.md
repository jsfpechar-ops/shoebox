# 0197: Go doc.extract reader adapter: LLM answer to ReadingWrite (rates fallback, checks, status)

Status: todo
Ticket: GO-37 | Depends on: 0195, 0196 | Base commit: 0374ca9 | Branch: task/0197-go-docextract-reader | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `Reader` (0196): given a file, call the injected extractor, parse, pick VAT rates, run the deterministic checks, map rows and decide the status. This is the point where "AI output is a suggestion" (hard rule 2): the status comes from the deterministic checks, never from the model.

## 2. Context

- TypeScript source: `apps/worker/src/doc-extract/handler.ts` lines 100 to 150 (parse, `ratesFor`, `pragueToday`, `runProtoChecks`, `validationRowsOf`, `statusAfterRead`, the `run` record) and `register.ts` (model default `claude-haiku-5-5`). Any error after the model answered (parse, bad currency, rates) has code `parse`; an upstream HTTP failure has `http_<status>`.
- Collaborators are interfaces so nothing here touches the network or other areas:

```go
type Extraction struct { X extraction.ProtoExtraction; Model string; InputTokens, OutputTokens, CacheReadTokens, CacheWriteTokens, LatencyMs int64 }
type Extractor interface { Extract(ctx context.Context, file []byte, mediaType string) (Extraction, error) } // errors may implement HTTPStatus() int
type Checker func(x extraction.ProtoExtraction, today string, org *OrgIDs) []ValidationRow // validation area: RunProtoChecks + ValidationRowsOf
type OrgIDs struct{ ICO, DIC *string }
type Clock interface{ PragueToday() string }          // YYYY-MM-DD
```
- Implementation target: `NewReader(ex Extractor, check Checker, rules *rules.Set, clock Clock, model, promptVersion string, supports func(string) bool) Reader`. `Read`: `ex.Extract`; error with `HTTPStatus() > 0` gets code `http_<n>`; other errors `error`; then (any failure from here is code `parse`): `RatesFor(rules, duzp or issue_date, today)`, `Checker`, `StatusAfterRead(x.DocumentClass, severities)` from 0182, `DocumentPatchOf`, `VATSummaryOf`, `FieldsOf`; `Run.Attempt` = attempt, `Run.Model` = the model the extractor reported. `OrgIDs` is nil when both ICO and DIC are nil.
- A small error type `type codedError struct{code string}` with `Code() string`; `Error()` returns the code only.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/docextract/reader.go | create | `Extractor`, `Checker`, `Clock`, `NewReader` |
| backend/internal/docextract/reader_test.go | create | tests with fakes |

No other file may change.

## 4. Steps

1. Test first: fake extractor returns an invoice extraction; fake checker returns rows; (a) no blocking row: status `ready`, `Run` tokens copied, `Fields`/`Patch`/`VATSummary` equal the direct calls of 0194/0195; (b) one blocking row: `needs_review`; (c) `non_document`: `supporting` even with a blocking row; (d) `unknown`: `needs_review`; (e) extractor error with `HTTPStatus()` 529: code `http_529`; plain error: `error`; (f) checker panics are not caught (assert the panic propagates: this is a bug path, the worker recovers it as `panic`); (g) a date before the first rule segment uses today for rates; (h) `OrgIDs` nil when the document has neither ICO nor DIC; passed through otherwise (assert via the checker fake); (i) the error text never contains the extraction content.
2. Implement until it passes; do not edit the test. Run §6.

## 5. Do not touch

`apps/`, `packages/`, extraction and validation packages (other areas; use their types only through the interfaces above).

## 6. Commands

- `cd backend && go test ./internal/docextract/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass
- [ ] Status never depends on a model field except `document_class` (read the code: grep for `confidence`, report the result)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0197-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/docextract/reader.go` (status decision, hard rule 2).

## Owner steps

None.
