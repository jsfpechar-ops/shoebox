# 0175: Go merge of candidates: precedence, conflicts, confidence, derived values

Status: todo
Ticket: GO-39 | Depends on: 0166, 0167, 0168, 0172 | Base commit: 0c9c758 | Branch: task/0175-go-merge | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement the merge of M02 4.7 in `backend/internal/extraction/merge`: from all field candidates (ISDOC, QR, template, text layer, LLM, user) choose one winner per field by source precedence, keep the losers as non-current candidates, raise the conflict issues, adjust confidences, and compute the derived values. It is pure and deterministic; the LLM is just another source here (ADR-006: deterministic sources outrank it).

## 2. Context

- Spec M02 4.7, copied. Source ranks are **data** in one table in the code (an ordered `[]field.Source` per group), not scattered conditionals. A `user` candidate always wins and is never replaced.

| Group (key match) | Order, highest first | On disagreement among valid candidates |
|---|---|---|
| amounts: `totals.*`, and recap sets | isdoc > qr > template > llm_escalated > llm > pdf_text | winner kept; `EXT_CONFLICT_AMOUNT` **blocking**, tolerance 0.00, never auto-resolved |
| lines (whole set) | isdoc > template > llm_escalated > llm > vendor_memory > derived | one set wins, no per-line mixing; a loser set that differs in line count or any gross raises `EXT_CONFLICT_AMOUNT` blocking |
| `currency` | isdoc > qr > template > llm_escalated > llm > pdf_text | `EXT_CONFLICT_CURRENCY` blocking |
| `dates.*` | isdoc > qr > template > pdf_text > llm_escalated > llm | `EXT_CONFLICT_DATE` warning; **blocking** for `dates.duzp` and `dates.issue_date` when the year-month differs |
| checksum identifiers: `supplier.ico`, `supplier.dic`, `supplier.vat_id`, `buyer.ico`, `buyer.dic`, `buyer.vat_id`, `payment.iban`, `payment.account_number` | isdoc > qr > pdf_text > template > llm_escalated > llm | a candidate with an invalid checksum never wins (kept as non-current); two valid different values: `EXT_CONFLICT_IDENTIFIER` warning |
| `document.number` and the symbols, `document.order_number`, `document.original_document_number` | isdoc > qr > template > pdf_text > llm_escalated > llm | `EXT_CONFLICT_IDENTIFIER` warning |
| party names and addresses: `supplier.name|street|city|zip|country|email`, `buyer.*` (non-identifier) | isdoc > template > llm_escalated > llm > pdf_text | none (snapshots) |
| flags: `flags.*`, `payment.paid_text_found` | **logical OR**: true if any candidate is `true`; the quote comes from the first source in the order isdoc > qr > template > pdf_text > llm_escalated > llm that has it | none |
| `payment.method` | isdoc > template > pdf_text > llm_escalated > llm | none |
| anything else | isdoc > qr > template > pdf_text > llm_escalated > llm | none |

  Exceptions: (1) `pdf_text` amount candidates (confidence 75) are cross-check only: they may win only when no other source has the key, and **never** raise an amount conflict. (2) `qr` carries `totals.amount_due` and recap rows only; its candidates for other `totals.*` keys do not exist. (3) Candidates in a recap/lines set with `Source` isdoc or qr are compared by decimal value, not by text (`2249.4` equals `2249.40`).
- Amount equality is exact decimal equality (`shopspring/decimal`); all other values compare as strings. Never a float.
- Checksum validators: use `textex` (0172). Add `backend/internal/extraction/textex/validate.go` exporting `ValidIco`, `ValidDic`, `ValidCzAccount(prefix, number string)`, `ValidIban`, each a thin wrapper of the existing unexported function (0172: `icoValid`, `dicValid`, `czAccountValid`, `ibanValid`); for `payment.account_number` parse `prefix-number` or `number`; foreign `supplier.vat_id` cannot be checked here (needs the injected patterns): treated as valid.
- Confidence (integers 0 to 99, 4.7.3): the producing stage already set the base (isdoc 99; qr 99 or 96; template 95; pdf_text 97/85/75 per extractor; llm 85/78; llm_escalated 88/82; derived 70; registry 98; user 100 -> clamp 99 in output but a user winner keeps a flag `User: true`). Merge adds: **+5** when at least one candidate of a different source has the same value as the winner (agreement; applied once); amounts in the reconciled set are raised to at least 95 when `Input.GatePassed` is true. Clamp to 99.
- Derived values (only after the merge, only when the key has no winner; `Source = derived`, `Conf = 70`; amounts formatted with two decimals): `totals.amount_due = 0.00` when the flag `payment.paid_text_found` is true and no amount due exists, else `printed_total - (paid_deposits or 0)` when `printed_total` exists; `totals.printed_total = gross + rounding` when both exist; `totals.gross = printed_total - rounding` when both exist and gross is missing; `totals.rounding = printed_total - gross` when both exist and rounding is missing. Evaluate in this order: printed_total, gross, rounding, amount_due. Recap rows, line net/VAT and VAT totals are **not** derived here (M03's job).
- Types (exact):

```go
package merge

import "github.com/jsfpechar-ops/shoebox/backend/internal/extraction/field"

type LineSet struct {
	Source field.Source
	Lines  []field.Line
}
type RecapSet struct {
	Source field.Source
	Rows   []field.RecapRow
}
type Input struct {
	Candidates []field.Candidate
	LineSets   []LineSet
	RecapSets  []RecapSet
	GatePassed bool
}
type Winner struct {
	field.Candidate
	User bool
}
type Merged struct {
	Winners    map[string]Winner
	NonCurrent map[string][]field.Candidate
	Lines      *LineSet
	Recap      *RecapSet
	Issues     []field.Issue
}

func Merge(in Input) Merged
```
  Issue params: `{"fieldKey": key, "values": "<source>=<value>;<source>=<value>"}` (strings only, sorted by source order). Issue order: by field key ascending, then id.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/textex/validate.go | create | exported validators |
| backend/internal/extraction/merge/merge.go | create | `Merge` |
| backend/internal/extraction/merge/order.go | create | the order table as data |
| backend/internal/extraction/merge/merge_test.go | create | tests (step 1) |

## 4. Steps

1. `merge_test.go` first (package `merge`). Helper `c(key, value string, src field.Source, conf int) field.Candidate`. Tests (each a small table or a scenario):
   - Precedence per group: amounts (isdoc 100.00 vs llm 100.00 -> isdoc wins, llm in `NonCurrent`, no issue, winner `Conf` raised by 5); identifiers (pdf_text valid IČO beats llm); dates (pdf_text beats llm; qr beats pdf_text); names (llm beats pdf_text); payment method (pdf_text beats llm); other keys.
   - Conflicts: amount differs (isdoc 100.00 vs llm 99.00) -> one `EXT_CONFLICT_AMOUNT` blocking with params naming both sources; `2249.4` vs `2249.40` -> no issue; currency differs -> `EXT_CONFLICT_CURRENCY` blocking; `dates.duzp` 2026-08-31 vs 2026-09-01 -> blocking; `dates.due_date` 2026-09-20 vs 2026-09-21 -> warning; `document.number` differs -> `EXT_CONFLICT_IDENTIFIER` warning; two valid IČO differ -> warning; **pdf_text amount 117.00 vs llm 118.00 -> no issue** (cross-check only) and llm wins.
   - Checksum: llm `supplier.ico` `12345678` (invalid) alone -> no winner, candidate in `NonCurrent`; with a valid pdf_text `27082440` -> pdf_text wins; llm `payment.iban` invalid -> never wins.
   - User: a `user` candidate beats isdoc with a different value and `Winner.User` is true; conflict issues are not raised against a user value.
   - Flags: OR across sources; quote/source from the first in order; all false -> winner false only if some candidate exists.
   - Sets: lines from isdoc and llm: isdoc wins, `Lines` is the isdoc set; llm set with a different gross -> `EXT_CONFLICT_AMOUNT`; equal counts and grosses -> no issue; only llm set -> llm wins. Recap analogous (isdoc > qr > llm).
   - Confidence: agreement +5 applied once even with three agreeing sources; clamp 99; `GatePassed` lifts a `llm` `totals.gross` at 85 to 95 (and an isdoc 99 stays 99); not lifted without the flag.
   - Derived: printed_total from gross + rounding; gross from printed_total - rounding; rounding from printed_total - gross; amount_due = printed_total - paid_deposits; amount_due 0.00 when paid flag and no amount due and no printed_total... (spec: "= 0 if is_paid_per_document and no amount due is printed": test it with paid flag true and printed_total present: result `0.00`); nothing derived when the key already has a winner; derived candidates have `Source derived`, `Conf 70`.
   - Determinism: shuffling the input candidates (a fixed second order) gives identical `Winners` and `Issues`.
   - Golden path check (no files): the four golden ISDOC fixtures through `isdoc.Parse` -> `Merge` with only ISDOC candidates: no issues, `totals.gross` winner present, `dates.duzp` absent for the two non-payer invoices (reads `testdata/isdoc/*.isdoc`, path `../../../../testdata/isdoc/`).
   Do not edit the test after it is written.
2. Create `validate.go` (wrappers) and `order.go` (groups and orders as Go data: `var orders = map[group][]field.Source{...}`; a function `groupOf(key string) group`), then `merge.go`. Keep functions small; no function longer than about 60 lines.
3. Run §6.

## 5. Do not touch

`isdoc`, `qr`, `textlayer`, existing `textex` files (only add `validate.go`), `packages/`. No dependency beyond `shopspring/decimal`. Hard rule 1 (no float; no rate or limit in code).

## 6. Commands

- `cd backend && go test ./internal/extraction/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] All scenarios pass, including determinism and the pdf_text cross-check-only rule
- [ ] No float; the order tables are data (`grep -n "isdoc" merge.go | head` shows no hard-coded source ordering outside `order.go`)

## 8. Stop and ask

Stop if: two rows of the table contradict on a test case (report the case); an existing validator has a different signature from what section 2 assumes (report, do not change `ids.go`); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0175-report.md`, 600 tokens at most, as in 0100. List the places where the spec was silent and what you chose (for the reviewer).

## Risk list

All of `backend/internal/extraction/merge/` (decides which amount, date and identifier is booked, and which conflict blocks a document).

## Owner steps

None.
