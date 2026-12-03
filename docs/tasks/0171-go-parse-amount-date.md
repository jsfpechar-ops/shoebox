# 0171: Go amount and date parsing for printed document text

Status: todo
Ticket: GO-35 | Depends on: 0170 | Base commit: 0c9c758 | Branch: task/0171-go-parse-amount-date | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `ParseAmount`, `DetectLocale`, `ParseDate` and `ParseDateRange` (M02 4.4.2 and 4.4.3) in `backend/internal/extraction/numparse`. They turn text printed on a document (`12 371,98 Kč`, `04. 10. 2026`, `13 Sep 2026`) into exact decimal strings and ISO dates. A wrong separator guess is a wrong amount (Competitor A's observed error class: `69,002`), so every rule below has a test and ambiguity yields "no value", never a guess.

## 2. Context

- No TypeScript implementation exists; the spec is the source of truth. Rules: hard rule 1 (money is never a float: results are decimal **strings**; no `ParseFloat`; `shopspring/decimal` is allowed only for scale checks), stdlib only otherwise.
- Input is normally text already normalised and (for month names) possibly folded by `textlayer` (0170): accept month names **with and without** diacritics, case-insensitively, by folding the input with `textfold.Base` (0170) before matching.
- `ParseAmount(raw, locale, maxScale)` (M02 4.4.2):
  1. Strip currency tokens `Kč`, `Kc`, `CZK`, `EUR`, `€`, `USD`, `$`, `GBP`, `£` (ASCII case-insensitive; `Kč` also folded), a `,-` or `.-` suffix (`117,-` -> `117`), and surrounding spaces.
  2. Negative if there is a leading `-` or U+2212, a trailing `-` (`16,53-`), or the whole value is in parentheses.
  3. Both `,` and `.` present: the **last** one is the decimal separator, the other is a thousands separator (removed).
  4. Only `,`: decimal in `cs`. In `en`, a thousands separator iff the text matches `^\d{1,3}(,\d{3})+$`, else decimal. **Ambiguity rule:** in `cs`, a single comma followed by exactly 3 digits (`69,002`) with `maxScale == 2` returns `{OK:false, Ambiguous:true}`. In `cs`, several commas are valid only as thousands (`1,234,567` -> `1234567`), else reject.
  5. Only `.`: in `cs` a thousands separator iff `^\d{1,3}(\.\d{3})+$` (`1.234` -> `1234`), else decimal. In `en` it is a decimal point (several dots -> reject unless the thousands pattern with `.`... in `en` reject).
  6. Spaces (incl. U+00A0, U+202F, U+2009) between groups of exactly three digits are thousands (`12 371,98` -> `12371.98`; the first group has 1 to 3 digits). Any other internal space -> reject (`12 3 4`, `1 2345`).
  7. Reject when the scale (digits after the decimal point) exceeds `maxScale` (2 for money, 4 for quantity and unit price). Reject empty text, text with letters left after stripping, a lone sign.
  Result `Value`: sign `-` only when non-zero, integer part without leading zeros (one `0` if empty), then `.` and the fraction **exactly as printed** (trailing zeros kept; `-0.00` becomes `0.00`).
- `DetectLocale(tokens, vendorHint, language)`: the vendor hint if non-empty; else a majority vote over the tokens that have an unambiguous separator, where unambiguous means: both separators present (last one decides: `1.234,56` -> cs, `1,234.56` -> en) or exactly one separator followed by 1 or 2 digits (`12,50` -> cs, `12.50` -> en); a tie or no votes -> `cs` when `language` is `cs` or `sk`, else `en`.
- `ParseDate(raw, order, ref)` (M02 4.4.3), accepted forms: ISO `2026-10-09`; `D.M.YYYY` with optional spaces (`04. 10. 2026`); `D.M.YY` -> `20YY` (`09.10.26`); `D/M/YYYY` (day first unless `order == MDY`); Czech month names, nominative and genitive (`leden/ledna, unor/unora, brezen/brezna, duben/dubna, kveten/kvetna, cerven/cervna, cervenec/cervence, srpen/srpna, zari, rijen/rijna, listopad/listopadu, prosinec/prosince`; match `cervenec` before `cerven`), with the day as `9.` or `9`, e.g. `9. října 2026`; English full and abbreviated months (`September 13, 2026`, `13 Sep 2026`, `Sept`). `order` is `DMY` or `MDY`; any component greater than 12 forces the other reading. The result must be a real calendar date (use `time.Date` round-trip) in `[2000-01-01, Today + 400 days]`, else `OK:false`. A date printed **without a year** takes the year of `ref.IssueDate` and `Derived:true` (no issue date -> `OK:false`).
- `ParseDateRange(raw, order, ref)`: `Oct 17–Nov 17, 2026` (hyphen, en dash or em dash between the parts) and `01/07/2026 - 31/07/2026`; a trailing year applies to both ends; each side must parse; returns `(from, to)`.
- `Ref` = `{IssueDate string; Today string}` (both `YYYY-MM-DD`; `Today` is required: the function never reads the clock; a missing `Today` -> `OK:false` for every date).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/numparse/amount.go | create | `Locale`, `Amount`, `ParseAmount`, `DetectLocale` |
| backend/internal/extraction/numparse/date.go | create | `Order`, `Ref`, `Date`, `ParseDate`, `ParseDateRange` |
| backend/internal/extraction/numparse/amount_test.go | create | tests (step 1) |
| backend/internal/extraction/numparse/date_test.go | create | tests (step 2) |

## 4. Steps

1. `amount_test.go` first. One table-driven test `TestParseAmount` (`raw, locale, maxScale, wantValue, wantOK, wantAmbiguous`), at least these rows:
   `"117,-" cs 2 -> "117"`; `"12 371,98 Kč" cs 2 -> "12371.98"`; `"1.234,56" cs 2 -> "1234.56"`; `"1,234.56" en 2 -> "1234.56"`; `"1 234" cs 2 -> "1234"`; `"69,002" cs 2 -> ambiguous, not OK`; `"69,002" cs 4 -> "69.002"`; `"1,234" en 2 -> "1234"`; `"12,5" en 2 -> "12.5"`; `"1.234" cs 2 -> "1234"`; `"1.234" en 2 -> not OK (scale 3)`; `"1.234" en 4 -> "1.234"`; `"12.5" cs 2 -> "12.5"`; `"16,53-" cs 2 -> "-16.53"`; `"(12,00)" cs 2 -> "-12.00"`; `"-12,50 EUR" cs 2 -> "-12.50"`; `"−12,50" cs 2 -> "-12.50"`; `"€ 10.46" en 2 -> "10.46"`; `"$10.46" en 2 -> "10.46"`; `"10,46 USD" cs 2 -> "10.46"`; `"0,00" cs 2 -> "0.00"`; `"-0,00" cs 2 -> "0.00"`; `"007,5" cs 2 -> "7.5"`; `"12 3 4" cs 2 -> not OK`; `"1 2345" cs 2 -> not OK`; `"1,234,567" cs 2 -> "1234567"`; `"1,23,4" cs 2 -> not OK`; `"" -> not OK`; `"abc" -> not OK`; `"-" -> not OK`; `"12,345" cs 4 -> "12.345"`; `"1 234,50" cs 2 -> "1234.50"`; `"1 234,50" cs 2 -> "1234.50"`; `"12,50 Kc" cs 2 -> "12.50"`; `"KC 12,50" cs 2 -> "12.50"`; `"1.234.567" cs 2 -> "1234567"`; `"1.234.567,89" cs 2 -> "1234567.89"`; `"1,234,567.89" en 2 -> "1234567.89"`.
   `TestDetectLocale`: `["12,50","3,00"]` -> cs; `["12.50","3.00"]` -> en; `["1.234,56","12.50"]` tie -> language rule (`cs` language -> cs, `en` -> en); vendor hint `en` wins over cs tokens; no unambiguous tokens (`["1234","69,002"]`) with language `sk` -> cs, `de` -> en.
2. `date_test.go`. `Ref{IssueDate: "2026-10-09", Today: "2026-12-03"}`. Table rows (raw, order, wantISO, wantOK, wantDerived): `2026-10-09`; `04. 10. 2026 -> 2026-10-04`; `4.10.2026`; `09.10.26 -> 2026-10-09`; `9/10/2026` DMY -> `2026-10-09`; `9/10/2026` MDY -> `2026-09-10`; `13/10/2026` MDY -> `2026-10-13` (component > 12 overrides); `9. října 2026`; `9. rijna 2026`; `15. ledna 2026`; `1. července 2026`; `1. cervence 2026`; `1. června 2026`; `1 cerven 2026` (nominative); `September 13, 2026`; `13 Sep 2026`; `13 Sept 2026`; `Dec 3, 2026`; `2026-02-30 -> not OK`; `31.4.2026 -> not OK`; `01.01.1999 -> not OK` (before 2000); `2028-01-10 -> not OK` (after Today + 400 days = 2028-01-07); `2028-01-07 -> OK`; `15. ledna -> 2026-01-15, derived`; `15. ledna` with an empty `IssueDate` -> not OK; any input with an empty `Today` -> not OK; `""`, `"abc"`, `"32.1.2026"` -> not OK.
   `TestParseDateRange`: `Oct 17–Nov 17, 2026` -> `2026-10-17` .. `2026-11-17` (en dash) and with a hyphen and an em dash; `01/07/2026 - 31/07/2026` -> `2026-07-01` .. `2026-07-31`; `1. 7. 2026 - 31. 7. 2026`; `Oct 17-Nov 17` (no year anywhere) -> both derived from the issue year; a range whose second part is invalid -> not OK.
3. Implement `amount.go` and `date.go` until the tests pass. Do not edit the test files. Signatures (exact): `type Locale string` (`CS`, `EN` constants); `type Amount struct{ Value string; OK, Ambiguous bool }`; `func ParseAmount(raw string, loc Locale, maxScale int) Amount`; `func DetectLocale(tokens []string, vendorHint Locale, language string) Locale`; `type Order string` (`DMY`, `MDY`); `type Ref struct{ IssueDate, Today string }`; `type Date struct{ ISO string; OK, Derived bool }`; `func ParseDate(raw string, order Order, ref Ref) Date`; `func ParseDateRange(raw string, order Order, ref Ref) (from, to Date)`.
4. Run §6.

## 5. Do not touch

`textlayer`, `textfold`, `packages/`. No dependency beyond what is already in `go.mod`. Hard rules 1, 4.

## 6. Commands

- `cd backend && go test ./internal/extraction/numparse/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] Every table row passes; `69,002` is ambiguous in `cs` at scale 2 and a plain amount at scale 4
- [ ] `grep -rn "float\|ParseFloat\|Atof" backend/internal/extraction/numparse | head` prints nothing
- [ ] No call to `time.Now` (`grep -rn "time.Now" backend/internal/extraction/numparse | head` prints nothing)

## 8. Stop and ask

Stop if: two rules of section 2 contradict each other on a test row (report the row and both rules, do not choose silently); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0171-report.md`, 600 tokens at most, as in 0100, plus the rows you found ambiguous in the spec.

## Risk list

`backend/internal/extraction/numparse/amount.go` (every amount read from text; a separator error multiplies an amount by 1000).

## Owner steps

None.
