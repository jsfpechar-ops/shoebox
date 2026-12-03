# 0173: Go text extractors, part 2: labelled dates, service period, totals, currency, flags, payment method

Status: todo
Ticket: GO-37 | Depends on: 0171, 0172 | Base commit: 0c9c758 | Branch: task/0173-go-regex-labelled | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Finish the text-layer extractors of M02 4.4.4: dates found next to their labels (issue, DUZP, due), the service period, totals (amount due, printed total, rounding), currency, the legal flag phrases (not a tax document, reverse charge, simplified tax document, not a VAT payer, paid) and the payment method. These are the deterministic grounding for LLM values and the only source for documents that carry no ISDOC or QR.

## 2. Context

- Spec: M02 4.4.4 rows and the flag list, copied below. Same package, types and rules as 0172 (`Doc`, `Page` with `Orig`, `Folded`, `Back`; patterns run on `Folded`; quote = `Orig` around the match, 40 characters each side, at most 120 in total; `Source = field.SrcPDFText`; integer confidences). Money is never a float: amounts come from `numparse.ParseAmount` (0171), dates from `numparse.ParseDate`.
- Context struct (new, exact): `type LabelCtx struct{ Locale numparse.Locale; Order numparse.Order; Ref numparse.Ref; Language string; Currencies map[string]bool }`. `Currencies` is the set of valid ISO 4217 codes (an injected set; the test supplies `CZK EUR USD GBP PLN CHF HUF SEK NOK DKK RON BGN JPY`).
- Rows (folded text; label alternatives are regexes; "row" = one line of the page text; a line break is `\n`):
  - **issue date**: label `datum vystaveni|vystaveno|date of issue|invoice date|^datum:` (the last only at the start of a row), conf 85.
  - **DUZP**: `datum (?:uskut\.?|uskutecneni) zdan\.?(?:itelneho)? plneni|datum zdan\.? plneni|duzp|datum plneni|tax point|date of supply`, conf 85 (note: `datum uskut. zdan. plneni` folds to exactly that shape).
  - **due date**: `datum splatnosti|splatnost|splatno|platba splatna|date due|due date`, conf 85.
  - Value of a date label: on the same row, the first date (any form `numparse.ParseDate` accepts: find candidate spans with a date-shaped regex first) to the right of the label and before the next label of any kind on that row; if none, the first date on the next row. A row may hold two columns of label/value pairs (`Číslo účtu 3198474247/3030  Forma úhrady Převodem  Datum vystavení 07. 09. 2026`): the cut at the next label handles it.
  - **service period**: label `obdobi|fakturacni obdobi|billing period|period` followed by a date range (`ParseDateRange`) -> `dates.service_from`, `dates.service_to`, conf 85; or the phrase `za (?:mesic )?(<month name>) (\d{4})` (month names as in 0171, nominative and genitive, folded; also `fakturovane za mesic srpen 2026`) -> first and last day of that month, conf 70; the candidate keeps `Source = field.SrcPDFText` and `Raw` is `"derived:<phrase>"`.
  - **totals**: `celkem k uhrade|k uhrade|k zaplaceni celkem|amount due` -> `totals.amount_due`; `celkem(?: vc\.? dph)?|total|soucet` -> `totals.printed_total`; `zaokrouhleni|rounding` -> `totals.rounding`. Value = the nearest amount to the right on the same row; if none, the first amount on the next row whose column lies within +/-10 % of the row width of the label's column (columns = character index in the line; row width = length of the longest line of the page). Longest label wins at the same position (`celkem k uhrade` before `celkem`). Conf 75.
  - **currency**: count currency tokens: `kc`, `czk` -> CZK; `eur`, `€` -> EUR; `usd`, `$` -> USD; `gbp`, `£` -> GBP; any other standalone upper-case 3-letter word in `Orig` that is in `Currencies`. The most frequent wins; a tie -> `CZK` when `Language` is `cs` or `sk`, else no candidate. Field `currency`, conf 90.
  - **flags** (folded text, any page; `Value` `"true"`, `Raw` the quote): `flags.not_tax_document_text`: `(?:toto\s+)?neni\s+danov[yi]\s+doklad`, `nema\s+nalezitosti\s+danoveho\s+dokladu`, `not\s+a\s+(?:valid\s+)?tax\s+invoice`. `flags.reverse_charge_text`: `preneseni\s+danove\s+povinnosti`, `dan\s+odvede\s+(?:zakaznik|prijemce)`, `reverse[\s-]charge`, `article\s+196`, `vat\s+reverse\s+charged`, `steuerschuldnerschaft`, `autoliquidation`. `flags.simplified_tax_document_text`: `zjednodusen[yi]\s+danov[yi]\s+doklad`, or `datum\s+vystaveni\s+je\s+datum\s+zdanit` together with a VAT recap header `rekapitulace\s+dph` on the same document. `flags.non_vat_payer_text`: `(?:nejsem|neni)\s+platce(?:m)?\s+dph`, `neplatce\s+dph`. `payment.paid_text_found`: `zaplaceno(?:\s+kartou)?`, `uhrazeno`, `nehradte`, `platba\s+potvrzen`, `\bpaid\b(?!\s+by\s+the)` -> **RE2 has no lookahead**: match `\bpaid\b` and reject in code when the text after it starts with `by the`. Conf 95 for flags.
  - **payment method** (`payment.method`, first match in this order decides; conf 85): `platform_offset`: `bude\s+automaticky\s+odectena`, `deducted\s+from\s+(?:your\s+)?payout`; `card`: `terminalem|platebni\s+kartou|kartou`; `cash`: `hotove|hotovost`; `bank_transfer`: `prevodem|bankovni\s+prevod|prikazem`; `cod`: `dobirk`.
- Golden facts for the integration test (from the committed PDFs; read the text yourself with `pdftotext -layout <pdf> - | head -60` only if a test fails):
  - `4021738955.pdf` (Alza "Faktura" that says it is not a tax document): `dates.issue_date 2026-10-09`, `dates.duzp 2026-10-09`, `dates.due_date 2026-10-09`, `flags.not_tax_document_text`, `payment.paid_text_found`, `payment.method card`, `totals.rounding 0.05`, `totals.printed_total 117.00`, `currency CZK`.
  - `Invoice-4D2A91C7-3518204.pdf` (Anthropic Ireland): `dates.due_date 2026-10-17`, `flags.reverse_charge_text`, `currency EUR`, `totals.amount_due 90.00`.
  - `Faktura_2026091_Havranek M.pdf`: `dates.issue_date 2026-09-07`, `dates.due_date 2026-09-21`, `totals.amount_due 11600.00`, `dates.service_from 2026-08-01`, `dates.service_to 2026-08-31` (phrase `za měsíc srpen 2026`, conf 70), **no** `dates.duzp`, `payment.method bank_transfer`, `currency CZK`.
  Use `numparse.Ref{IssueDate: "", Today: "2026-12-03"}`, `Order DMY`, `Locale` from `numparse.DetectLocale`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/textex/labelled.go | create | extractors |
| backend/internal/extraction/textex/labelled_test.go | create | tests (step 1) |

## 4. Steps

1. `labelled_test.go` first. Unit tables with small texts: each date label with value on the same row, on the next row, two label/value pairs on one row (the account row above), a date label with no date (no candidate), `^datum:` only at row start (`"Splatnost datum: 5.5.2026"` must not set an issue date from the mid-row `datum:`); service period (range after `Fakturační období 1.8.2026 - 31.8.2026`, `za měsíc únor 2028` -> `2028-02-01..2028-02-29`, `za srpen 2026`); totals (`Celkem k úhradě 11 600,00 Kč` -> amount_due `11600.00` (cs); `Celkem: 117,00 Kč` -> printed_total; value on the next row at a nearby column; far column -> no candidate; `Zaokrouhlení: 0,05 Kč`; `Total €90.00` en locale; the longest label wins); currency (`1 234 Kč` x3 and `EUR` x1 -> CZK; tie with `Language cs` -> CZK, `en` -> none; `USD 10.46` with USD in the set; `XYZ` upper-case not in the set -> ignored); flags (each regex at least once, `paid by the book` does not fire but `paid in full` does, quote length <= 120, `rekapitulace dph` needed for the second simplified form); payment method order (`kartou` and `hotove` in one text -> `card`; `dobirka` -> `cod`; `deducted from your payout` -> `platform_offset`). Then `TestGoldenDocuments` for the three PDFs using `pdftools.Poppler{}` and the facts of section 2 (assert only the listed fields; assert absence of `dates.duzp` for Havranek).
   API (exact): `type LabelCtx ...` (above); `func Labelled(d Doc, c LabelCtx) []field.Candidate`.
2. Implement `labelled.go`; do not edit the test.
3. Run §6.

## 5. Do not touch

`ids.go`, `numparse`, `textlayer`, `packages/`. No dependency. Hard rules 1, 4.

## 6. Commands

- `cd backend && go test ./internal/extraction/textex/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] All unit tables and the three golden documents pass, no skips
- [ ] No lookahead or backreference in any regex (`go test` would panic at `regexp.MustCompile`)
- [ ] Absent DUZP stays absent on the non-payer invoice

## 8. Stop and ask

Stop if: a golden fact does not hold (report the field and what the text layer shows around the label, 80 characters max); two rows of section 2 conflict; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0173-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/extraction/textex/labelled.go` (flags such as "not a tax document" and "reverse charge" change the VAT treatment).

## Owner steps

None.
