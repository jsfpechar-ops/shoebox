# 0176: Go decideLlm, escalation decision and result choice (pure functions)

Status: todo
Ticket: GO-40 | Depends on: 0175 | Base commit: 0c9c758 | Branch: task/0176-go-llm-decision | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the three decisions of M02 around the LLM as pure, table-tested Go functions in `backend/internal/extraction/decide`: (a) `DecideLlm` (4.5.1: may the LLM be skipped), (b) `Escalate` (4.6: E1 to E5 and the never-escalate list), (c) `ChooseResult` (4.6 "Choosing the result"). The math gate (M03) is not ported yet: it is an injected `Gate` result, never computed here.

## 2. Context

- Spec copied from M02 4.5.1: skip the LLM iff **all** hold: profile is not `none`; the merged deterministic result has every required field with confidence >= `field_ok`; the gate passes; and the source is (a) ISDOC, or (b) SID with a full VAT breakdown plus a text layer that grounds number and dates, or (c) a template, or (d) vendor memory with `skip_llm_eligible`. Profile `none` never calls the LLM. Otherwise call it.
- Spec copied from M02 4.6. Required fields (profile `full`): `supplier.name`; one of `supplier.ico|supplier.dic|supplier.vat_id` unless `supplier.country` not in {CZ, ""} or class is `received_receipt`; `dates.issue_date`; `currency`; `totals.printed_total` or `totals.amount_due`; for invoices `document.number`; `dates.duzp` when the VAT recap has VAT > 0 and supplier country is CZ and class is not `received_receipt`.
  Escalate iff a Haiku result exists and any of: E1 `math_gate_failed` (blocking gate failure); E2 `required_missing` (a required field null or in `unreadable`); E3 `low_confidence` (mean confidence of the critical set < `min_critical_conf`, or an ungrounded amount on a `textGood` document); E4 `complex_document` (`legibility = poor`, or `language = other`, or Haiku output failed schema validation twice, or pages > 4 in `images` mode); E5 `source_conflict` (a blocking `EXT_CONFLICT_*` between Haiku and a deterministic source).
  Never escalate when: profile is `filing`, `lite` or `none`; `EXT_LLM_REFUSED`; `multiple_documents_suspected`; monthly LLM budget exhausted; kill-switch `escalate_enabled = false`. Caps: at most 1 Haiku + 1 Sonnet result, at most 6 HTTP calls, cost cap `max_cost_per_doc_usd` (0.08): after the cap, no escalation.
  Choosing: Sonnet passes the gate -> Sonnet wins for all LLM fields. Both fail -> the one with fewer blocking failures; tie -> Sonnet. Haiku values stay as non-current candidates.
- Rule 1: thresholds are **inputs** (`Params{FieldOk, MinCriticalConf int; ...}` in integer 0..99 confidence; the caller reads them from `packages/domain/rules`). No threshold literal in the package; the tests use `FieldOk 90`, `MinCriticalConf 80`.
- Critical set for E3 (key prefixes): `supplier.ico`, `supplier.vat_id`, `document.number`, `dates.issue_date`, `dates.duzp`, `totals.*`, and every recap row key. Mean over the winners present, integer division rounding down; an empty set -> not low.
- Types (exact):

```go
package decide

import (
	"github.com/jsfpechar-ops/shoebox/backend/internal/extraction/merge"
)

type Params struct{ FieldOk, MinCriticalConf int }
type Profile string // "full","filing","lite","none"
type Gate struct{ Passed bool; Blocking int }
type Facts struct {
	Profile            Profile
	Class              string // document class, e.g. "invoice","received_receipt"
	SourceIsdoc        bool
	SourceSidFullVat   bool
	TextGoodGrounds    bool // text layer grounds number and dates
	SourceTemplate     bool
	VendorSkipEligible bool
}
func RequiredMissing(m merge.Merged, class string, recapVatPositive bool) []string
func DecideLlm(m merge.Merged, g Gate, f Facts, p Params, recapVatPositive bool) (callLlm bool, reason string)

type LlmOutcome struct {
	Exists, Refused, MultipleDocs, SchemaFailedTwice bool
	Legibility, Language string
	Unreadable []string
	Ungrounded bool // an ungrounded amount on a textGood document
}
type Budget struct {
	EscalateEnabled, Exhausted bool
	HttpCalls, SonnetDone      int
	CostUSDCents, CapUSDCents  int
}
func Escalate(m merge.Merged, g Gate, o LlmOutcome, f Facts, images bool, pages int, b Budget, p Params, recapVatPositive, blockingConflictVsDeterministic bool) (esc bool, reasons []string)
type Pick string // "haiku","sonnet"
func ChooseResult(haikuBlocking, sonnetBlocking int, sonnetPassed bool) Pick
```
  `reason` / `reasons` use exactly: `skip_ok`, `profile_none`, `required_missing`, `low_field_conf`, `gate_failed`, `source_not_eligible`; and `math_gate_failed`, `required_missing`, `low_confidence`, `complex_document`, `source_conflict`. Reasons in a fixed order (E1..E5). The cost cap uses integer US cents (never a float): 0.08 USD = 8 cents, passed in `CapUSDCents`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/decide/decide.go | create | the functions |
| backend/internal/extraction/decide/decide_test.go | create | tests (step 1) |

## 4. Steps

1. `decide_test.go` first. Tables: DecideLlm: ISDOC with all required and gate pass -> skip `skip_ok`; same but one required field at confidence below `FieldOk` -> call `low_field_conf`; gate failed -> `gate_failed`; profile none -> call `profile_none` even when everything is perfect (and `RequiredMissing` unused); all fields present but source only `pdf_text`/`llm` (no flag set) -> `source_not_eligible`; SID with VAT breakdown but text does not ground -> call; template -> skip; vendor skip-eligible -> skip. RequiredMissing: foreign supplier (`supplier.country` winner `DE`) with no IČO is fine; CZ supplier without any of ico/dic/vat_id missing; receipt class does not require identifiers, number or DUZP; invoice requires `document.number`; DUZP required only when `recapVatPositive` and country CZ or empty... (spec: "supplier country = CZ": an empty country does **not** require DUZP; test both). Escalate: one test per E1..E5 alone; combination gives the reasons in order; no `Exists` -> false; each never-escalate condition (profile filing, lite, none; refused; multiple docs; exhausted; kill-switch) -> false even with E1; caps: `SonnetDone 1` -> false, `HttpCalls 6` -> false, `CostUSDCents 8` with cap 8 -> false, 7 -> allowed; E3 mean: three winners 95, 70, 70 -> mean 78 < 80 -> E3; exactly 80 -> not; ungrounded -> E3; E4 `pages 5` only when `images`. ChooseResult: sonnet passed -> sonnet; both fail, haiku 1 vs sonnet 2 -> haiku; tie -> sonnet; haiku 0 and sonnet 0 not passed -> sonnet.
2. Implement; do not edit the test. No dependency beyond what `merge` already uses.
3. Run section 6.

## 5. Do not touch

`merge`, `packages/`. Hard rule 1 (no float, no threshold literal).

## 6. Commands

- `cd backend && go test ./internal/extraction/decide/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] Every table row passes
- [ ] `grep -rn "float\|0\.[0-9]" backend/internal/extraction/decide/decide.go | head` prints nothing

## 8. Stop and ask

Stop if: the spec rows contradict on a test case (report it); `merge.Merged` lacks a field the function needs (report, do not edit `merge`); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0176-report.md`, 600 tokens at most, as in 0100.

## Risk list

`decide.go` (a wrong skip sends an unchecked document down the no-LLM path; a wrong escalate costs money).

## Owner steps

None.
