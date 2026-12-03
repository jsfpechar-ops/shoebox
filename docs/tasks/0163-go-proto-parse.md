# 0163: Go parse and normalise of the model's extraction JSON

Status: todo
Ticket: GO-27 | Depends on: 0161, 0162 | Base commit: 0c9c758 | Branch: task/0163-go-proto-parse | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `parseProtoExtraction` to `backend/internal/extraction/proto/parse.go`: same validation, same normalisation, same `issues` list, proven by every vector of 0162. Amounts stay decimal **strings**; nothing is converted to a number.

## 2. Context

- Rules and edge cases are listed in `docs/tasks/0162-proto-parse-vectors.md` section 2 (the executor reads only this brief: the essentials follow).
- Output type, field order and JSON names (exact; this is the TypeScript `ProtoExtraction`):

```go
type Extraction struct {
	SchemaVersion string `json:"schema_version"`
	KindHint      string `json:"kind_hint"`
	DocumentClass string `json:"document_class"`
	Supplier      struct {
		Name, Ico, Dic, VatID, Country *string
	} `json:"supplier"`
	...
}
```
  Write it out fully with explicit tags (`name`, `ico`, `dic`, `vat_id`, `country`), then `Buyer{name, ico, dic}`, `Document{number, variable_symbol}`, `Dates{issue_date, duzp, due_date}`, `Currency *string`, `VatRecap []VatLine{rate_pct, base, vat string}` (never nil: empty slice marshals `[]`), `Totals{net, vat, gross *string}`, `Payment{account_number, bank_code, iban, method *string}`, `Flags{not_tax_document_text, non_vat_payer_text, reverse_charge_text, paid_text bool}`, `NotTaxDocument bool json:"not_tax_document"`, `Issues []string json:"issues"` (never nil). Pointers marshal `null`.
- JavaScript whitespace is not Go whitespace. Use exactly this helper (it is the JS `\s` and `trim()` set):

```go
func isJSSpace(r rune) bool {
	switch r {
	case '\t', '\n', '\v', '\f', '\r', ' ', 0xA0, 0x1680, 0x2028, 0x2029, 0x202F, 0x205F, 0x3000, 0xFEFF:
		return true
	}
	return r >= 0x2000 && r <= 0x200A
}
func jsTrim(s string) string      { return strings.TrimFunc(s, isJSSpace) }
func stripSpace(s string) string  { return strings.Map(func(r rune) rune { if isJSSpace(r) { return -1 }; return r }, s) }
```
- Regexes (Go `regexp`, `\d` is ASCII-only like JS): decimal `^-?\d+(\.\d{1,4})?$`, date `^\d{4}-\d{2}-\d{2}$`, currency `^[A-Z]{3}$`.
- `toUpperCase`: use `strings.ToUpper`; the one known difference (JS `ß` -> `SS`) is accepted and must be listed in the report (no vector covers it).
- Input: `ParseExtraction(raw []byte) (Extraction, error)`; decode with `UseNumber` into `any`; a JSON string/number/bool/array/null at the root, or invalid JSON, returns `*ParseError` with `Error()` = `proto extraction: response is not a JSON object` (for invalid JSON use the same text; the vectors only have valid JSON roots).
- Kind hints and payment methods: use `prompt.Meta()` (0161), never retype the lists.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/proto/parse.go | create | types, helpers, `ParseExtraction` |
| backend/internal/extraction/proto/parse_test.go | create | vector replay and helper tests |

## 4. Steps

1. Write `parse_test.go` first (package `proto`):
   - `TestParseVectors`: read `../../../../testdata/go-parity/proto-parse-vectors-v1.json` (from `backend/internal/extraction/proto` the repo root is four levels up; verify with `ls ../../../../testdata/go-parity` before relying on it). For each vector marshal `input` back to bytes, call `ParseExtraction`; when `expected` has an `error` key compare the message, else marshal the `Extraction`, decode both sides with `UseNumber` and compare with `reflect.DeepEqual`. Fail with the vector name. Log `parse vectors: N`.
   - `TestJSSpace`: `jsTrim("  x  ")=="x"`, `jsTrim("﻿x")=="x"`, `jsTrim("\u0085x")=="\u0085x"` (U+0085 is not JS whitespace), `stripSpace("1 234 5")=="12345"`.
   - `TestNormalizeDecimal` table: `"1 234,56"->"1234.56"`, `"1.234,56"->"1234.56"`, `"1234,56"->"1234.56"`, `"12.5"->"12.5"`, `"1,2,3"->"1.2,3"` (first comma becomes the dot, as TypeScript does).
   - `TestEmptyListsAreNotNull`: parse `{}`; marshalled JSON contains `"vat_recap":[]` and `"issues":[`...`]` (not `null`).
2. Write `parse.go`, implementing as the TypeScript does, in this order: root check; `textAt` (string only, `jsTrim`, empty -> nil); kind (valid -> keep, present but invalid -> `other` plus issue `kind_hint`, absent -> `other`); objects (`objectAt`: a JSON object else empty); currency; method; recap rows (rows build `path = vat_recap[i]`; failing decimals append `vat_recap[i].rate_pct|base|vat` as they are evaluated, in that order, then the row path); flags; top-level fields in struct order; `issues` collected in evaluation order **exactly as TypeScript does** (the vectors check the order). Implement until the vectors pass; do not edit the test file.
3. Run §6.

## 5. Do not touch

`request.go`, the prompt package, `packages/`, `testdata/`. No float: amounts never leave string form (nofloat test). Hard rule 1.

## 6. Commands

- `cd backend && go test ./internal/extraction/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] 100 % of the parse vectors pass, count logged (30 or more)
- [ ] `grep -rn "ParseFloat\|Atoi\|float" backend/internal/extraction/proto/parse.go | head` prints nothing
- [ ] The `ß` difference is listed in the report

## 8. Stop and ask

Stop if: a vector cannot be matched after two attempts (report vector name, expected vs got, the `issues` arrays only); TypeScript behaviour in a vector looks like a bug (report it, do not diverge); 25 tool calls.

## 9. Report

`docs/tasks/0163-report.md`, 600 tokens at most, as in 0100, plus the vector count.

## Risk list

`backend/internal/extraction/proto/parse.go` (every extracted amount, date and identifier passes through it before validation).

## Owner steps

None.
