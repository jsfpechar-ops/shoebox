# 0164: Proto score vectors from TypeScript (golden label vs extraction)

Status: todo
Ticket: GO-28 | Depends on: none | Base commit: 0c9c758 | Branch: task/0164-proto-score-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Record what the TypeScript scorer (`compareProtoDocument`, `protoAccuracy`, `normalizeName`, `namesMatch`, `moneyText`, `rateText`) returns for the 20 golden-v1 labels paired with two synthetic extractions each, as a committed JSON file for the Go scorer (0165). The Go eval harness (0176) and the parity report (0177) use this scorer, so it must agree with TypeScript exactly.

## 2. Context

- Source (read-only): `packages/testkit/src/proto/score.ts` (215 lines, read lines 1 to 182), `packages/testkit/src/golden/schema.ts` (`ExpectedDoc` = the label parser, and `GoldenDoc`), `packages/extraction/src/proto/schema.ts` `parseProtoExtraction`, and the existing test `packages/testkit/test/proto-score.test.ts` for how labels and extractions are built. Labels: `testdata/golden-v1/labels.json` (anonymised, committed, 20 documents; do not open the document files).
- What the scorer does, copied: a field list `class, supplier_name, supplier_ico, supplier_dic, document_number, variable_symbol, issue_date, duzp, due_date, currency, total_gross, vat_lines, not_tax_document`; each is scored only when the label carries it (`partner` for the three supplier fields; `document_number !== undefined`, even when `null`, expected `""`); exact string match except `supplier_name` (`namesMatch`: NFD, strip U+0300-U+036F, lower-case, non-`[a-z0-9]` runs to one space, trim; either empty -> equal only if both empty; else equal or one contains the other). Amounts go through `Money.parse(value, currency).toFixed2()` (two decimals, half-up; **only CZK and EUR are currencies**: any other currency makes `moneyText` return null and the raw text is compared). `vat_lines` is the sorted, space-joined list of `rate:base:vat` strings. `not_tax_document` compares `String(label.tax_doc_status === 'not_tax_document')` with `String(got.not_tax_document)`.
- Vector file `testdata/go-parity/proto-score-vectors-v1.json`:
  `{ "names": [{"expected","actual","match", "normalizedExpected"}], "money": [{"value": string|null, "currency", "expected": string|null}], "rates": [{"value","expected"}], "docs": [{"name", "label": <the raw label object exactly as in labels.json>, "wire": <the model JSON given to parseProtoExtraction>, "results": [{"field","expected","actual","match"}]}], "accuracy": {"exact": [{"field","correct","scored","percent"}], "noisy": [...]} }`.
- The two variants per label, built by a helper `wireFromLabel(rawLabel, variant)` in the test (this is test code; keep it short):
  - `exact`: kind hint from the label class (`received_invoice -> tax_invoice`, `received_receipt -> simplified_receipt`, `received_credit_note -> credit_note`, `order_confirmation -> order_confirmation`, `settlement_statement -> statement`, `government_filing -> government_filing`, anything else `other`); supplier `name, ico, dic (CZ DIČ), vat_id, country` from `partner` (null -> `""`); document number and variable symbol (null -> `""`); the three dates (null/absent -> `""`); currency; `totals` strings from the label (`gross` etc.); `vat_recap` from `vat_summary` (`rate_pct` as `String(row.rate_pct)`, base and vat strings); flags all false except `not_tax_document_text` true when `tax_doc_status === 'not_tax_document'`; payment fields `""`, method `""`; buyer all `""`.
  - `noisy`: same, then: supplier name upper-cased with diacritics removed (`normalize('NFD')` and strip U+0300-U+036F), `dic` lower-cased with a space after `cz`, `totals.gross` written in Czech style (`"1 234,50"` form: replace `.` by `,` and insert a space as thousands separator when >= 1000), `dates.duzp` set to `""`, `currency` lower-cased, and the first `vat_recap` row's `vat` changed to `"0.01"` when a recap exists.
- Names list (>= 12): include the example `"Alza.cz a.s."` vs `"ALZA CZ AS"`, empty vs empty, empty vs non-empty, substring both directions, diacritics, `"Čistý Dům servis s.r.o."` vs `"Cisty Dum servis"`, an unrelated pair.
- Money list (>= 12): `("1234.5","CZK")`, `("1234.505","CZK")`, `("-0.001","CZK")` (rounds to `0.00`, never `-0.00`), `("12","EUR")`, `("10.46","USD")` (null: unsupported currency), `("abc","CZK")`, `("1e3","CZK")`, `(null,"CZK")`, `("-12.345","EUR")`, `("0.005","CZK")`, `("999999999999.995","CZK")`, `(" 12","CZK")`. Rates list (>= 5): `"21"`, `"12"`, `"0"`, `"15.5"`, `"abc"` (returns the input).

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/testkit/test/go-score-vectors.test.ts | create | builds, compares, rewrites on `GO_VECTORS_UPDATE=1` |
| testdata/go-parity/proto-score-vectors-v1.json | create | generated, committed |

## 4. Steps

1. Read `packages/testkit/test/proto-score.test.ts` (first 40 lines only) to copy the imports of `ExpectedDoc`/`parseProtoExtraction` and how a `GoldenDoc` is made from a raw label.
2. Create the test. `docs` = every document of `labels.json` x two variants (40 entries, `name = "<file>#exact"` etc.). For each: `label = ExpectedDoc.parse(raw)`, `got = parseProtoExtraction(wire)`, `results = compareProtoDocument(label, got)`. `accuracy.<variant>` = `protoAccuracy(scores for that variant)` with `scores = {file, fields: results}`.
3. Use `GO_VECTORS_UPDATE=1` to write the file, as in the other vector tests (`JSON.parse(JSON.stringify(x))` before writing and comparing). Assert 40 `docs` and that every `exact` doc has all its fields matched except possibly ones you list in the report (print the mismatching `exact` fields by `python3 -c` over the JSON; do not open the labels).
4. Run §6.

## 5. Do not touch

`packages/testkit/src/`, `testdata/golden-v1/`, `packages/extraction/src/`. No dependency. Hard rule 4: the labels are anonymised; the wires only reuse label values.

## 6. Commands

- `pnpm --filter @shoebox/testkit test -- go-score-vectors 2>&1 | tail -30` -> pass
- `pnpm --filter @shoebox/testkit typecheck 2>&1 | tail -30` -> clean

## 7. Acceptance

- [ ] 40 doc vectors, >= 12 name, >= 12 money, >= 5 rate vectors; test fails if an `expected` is edited (try once, revert)
- [ ] The report lists which fields of the `exact` variant do not match the label (an expected small list, for example USD amounts), because those are TypeScript scorer quirks Go must keep

## 8. Stop and ask

Stop if: `ExpectedDoc.parse` rejects a label (do not touch the labels, report it); the test would need a `src/` change; 25 tool calls.

## 9. Report

`docs/tasks/0164-report.md`, 600 tokens at most, as in 0100, plus the list in §7.

## Risk list

`testdata/go-parity/proto-score-vectors-v1.json` (defines the accuracy numbers the parity gate G2 is judged by).

## Owner steps

None.
