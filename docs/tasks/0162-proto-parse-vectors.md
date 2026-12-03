# 0162: Proto extraction parse vectors from TypeScript

Status: todo
Ticket: GO-26 | Depends on: none | Base commit: 0c9c758 | Branch: task/0162-proto-parse-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Record what `parseProtoExtraction` (the validator and normaliser of the model's JSON) returns for 30 or more hand-built model answers, edge cases of Czech number formats and unicode whitespace included, as a committed JSON file that the Go port (0163) must reproduce.

## 2. Context

- Source (read-only): `packages/extraction/src/proto/schema.ts` lines 313 to 465 (`ProtoParseError`, `DECIMAL_RE`, `DATE_RE`, `CURRENCY_RE`, `textAt`, `normalizeDecimal`, `decimalAt`, `dateAt`, `boolAt`, `parseProtoExtraction`) and the existing test `packages/extraction/test/proto-schema.test.ts` (copy its `wire()` helper, lines 14 to 38).
- Rules the vectors must exercise (all are existing behaviour; do not change it):
  - `textAt`: only strings count; the value is `trim()`-ed (JS trims all Unicode whitespace and line terminators incl. U+00A0, U+FEFF); empty after trim -> null. A number, boolean, array or object at a text field -> null.
  - `normalizeDecimal`: remove every JS `\s` character (incl. U+00A0, U+202F, U+FEFF) then, if the text contains `,`: remove all `.` and turn the first `,` into `.`; then it must match `^-?\d+(\.\d{1,4})?$` (`\d` = ASCII digits), else the path goes to `issues` and the value is null. So `"1 234,56"` -> `1234.56`, `"1.234,56"` -> `1234.56`, `"1234,56"` -> `1234.56`, `"1.23456"` -> issue, `"12,3,4"` -> `12.3,4`?? (observe and record what TypeScript does).
  - `dateAt`: `^\d{4}-\d{2}-\d{2}$` only (no calendar check: `2026-13-45` passes); else issue `dates.<name>`.
  - currency: trimmed, upper-cased, must match `^[A-Z]{3}$`, else issue `currency` and null. Payment method and kind hint must be in the enums, else issue (`payment.method`, `kind_hint`) and `other`/null.
  - `ico` (supplier and buyer): all `\s` removed; `dic`, `vat_id`, `iban`: `\s` removed then upper-cased; `country`: upper-cased; `supplier.name`, `document.number` etc.: trimmed only.
  - `vat_recap`: not an array -> `[]`; each row must have `rate_pct`, `base`, `vat` all valid decimals, else the row is dropped and the issues list gets the failing field paths (`vat_recap[i].base`) and then `vat_recap[i]`; a row that is not an object counts as an empty row.
  - flags: `true` only for the boolean `true` (the string `"true"` is false); `not_tax_document` = `not_tax_document_text || non_vat_payer_text`.
  - root not an object (null, array, string, number) -> throws `ProtoParseError` with message `proto extraction: response is not a JSON object`.
  - Output keys, in order: `schema_version, kind_hint, document_class, supplier, buyer, document, dates, currency, vat_recap, totals, payment, flags, not_tax_document, issues`.
- Vector file `testdata/go-parity/proto-parse-vectors-v1.json`: array of `{ "name", "input": <any JSON value>, "expected": <JSON of the result> | { "error": "<message>" } }`. Inputs must be JSON-representable: write unicode whitespace in the TypeScript source as ` `, ` `, `﻿`, ` `.
- Only synthetic values (rule 4).

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/extraction/test/go-parse-vectors.test.ts | create | builds, compares, rewrites on `GO_VECTORS_UPDATE=1` |
| testdata/go-parity/proto-parse-vectors-v1.json | create | generated, committed |

## 4. Steps

1. Create the test: `import { parseProtoExtraction } from '../src/index'`; a `wire()` helper (copy from the existing test) and a `with(path, value)` helper that returns a deep copy of `wire()` with one path set (use `structuredClone`). `CASES: Array<{name: string; input: unknown}>` with at least these 30: `valid-full`; `empty-object`; `root-null`; `root-array`; `root-string`; `root-number`; `decimal-space-comma` (`"1 234,56"`); `decimal-dot-comma` (`"1.234,56"`); `decimal-comma-only`; `decimal-nbsp` (`"1 234.50"`); `decimal-narrow-nbsp` (` `); `decimal-bom` (`﻿12.5`); `decimal-5-places`; `decimal-negative`; `decimal-two-commas`; `decimal-number-type` (a JSON number 121 in `gross`); `decimal-letters`; `date-ok`; `date-single-digit-month`; `date-dotted`; `date-impossible-but-shaped` (`2026-13-45`); `currency-lower`; `currency-two-letters`; `currency-four-letters`; `kind-unknown`; `kind-missing`; `method-invalid`; `ico-spaces`; `dic-lowercase-spaces`; `iban-spaces-lower`; `country-lower`; `text-whitespace-only`; `text-unicode-trim` (`"  Name  "`); `flags-string-true`; `flags-both-true`; `non-vat-payer-only`; `recap-incomplete-row`; `recap-two-rows-one-bad`; `recap-not-array`; `recap-row-not-object`; `supplier-missing`; `buyer-missing`; `all-kinds` (13 inputs, one per kind hint, named `kind-<hint>`: the 13 values are `invoice, tax_invoice, simplified_receipt, card_slip, credit_note, proforma, advance_tax_document, order_confirmation, statement, government_filing, non_document, unreadable, other`).
2. `build()` returns `CASES.map(c => ({ name, input, expected }))` where `expected` is `JSON.parse(JSON.stringify(parseProtoExtraction(input)))`, or `{ error: e.message }` when it throws; `input` is stored as given (round-trip it through JSON to be sure it is representable: `JSON.parse(JSON.stringify(input))`).
3. The test: writes the file when `GO_VECTORS_UPDATE=1`, then `expect(JSON.parse(readFileSync(OUT,'utf8'))).toEqual(build())` and `expect(build().length).toBeGreaterThanOrEqual(30)`.
4. Generate and re-run: `GO_VECTORS_UPDATE=1 pnpm --filter @shoebox/extraction test -- go-parse-vectors 2>&1 | tail -30`, then without the variable. Spot-check with `grep -c '"name"' testdata/go-parity/proto-parse-vectors-v1.json` (>= 30). Look at the `decimal-two-commas` and `decimal-bom` expected values once (`grep -A12 '"decimal-two-commas"' ... | head -30` is too long: use `python3 -c` to print `expected["totals"]` only) and write both in the report.
5. Run §6.

## 5. Do not touch

`packages/extraction/src/`, existing tests. No dependency. Hard rule 4.

## 6. Commands

- `pnpm --filter @shoebox/extraction test -- go-parse-vectors 2>&1 | tail -30` -> pass
- `pnpm --filter @shoebox/extraction typecheck 2>&1 | tail -30` -> clean

## 7. Acceptance

- [ ] At least 30 vectors incl. the 13 kind hints; test fails if one `expected` is edited (try once, revert)
- [ ] No source file changed

## 8. Stop and ask

Stop if: `parseProtoExtraction` behaves differently from §2 in a way that looks like a bug (record it as it is, report it); 25 tool calls.

## 9. Report

`docs/tasks/0162-report.md`, 600 tokens at most, as in 0100, plus the two observed values.

## Risk list

`testdata/go-parity/proto-parse-vectors-v1.json` (defines how amounts and identifiers are normalised before validation).

## Owner steps

None.
