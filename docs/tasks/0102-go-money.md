# 0102: Go Money and rounding (gate G1)

Status: todo
Ticket: GO-03 | Depends on: 0100, 0101 | Base commit: 0374ca9 | Branch: task/0102-go-money | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `Money`, `Currency` and the rounding functions to Go so that every vector in `testdata/money-vectors-v1.json` passes. Passing this brief is gate G1 of the Go migration.

## 2. Context

- Package: `backend/internal/money`. Dependency approved by the owner (decisions 2026-12-03): `github.com/shopspring/decimal`; run `go get github.com/shopspring/decimal@latest`, then pin that exact version in go.mod and write it in your report. [verify] it is the maintained module.
- Behaviour must match `packages/domain/src/money/money.ts` and `rounding.ts` (read them): 28 significant digits, ROUND_HALF_UP (half away from zero) for round2/round0/round100, ROUND_DOWN = toward zero for floor0/floor100, ROUND_UP = away from zero for ceil0. `-0` normalises to `0`. Only CZK and EUR currencies exist (read currency.ts).
- Opaque type: `type Money struct { amount decimal.Decimal; currency Currency }` with **unexported fields**. No `float` anywhere (the test from 0100 enforces it). No exported method returns or accepts a Go `float`, `int` or `int64` amount; construct only from strings.
- API (exact names): `Parse(text string, c Currency) (Money, error)`, `Zero(c)`, `(Money) Add/Sub(o Money) (Money, error)`, `Neg`, `Abs`, `Mul(factor string) (Money, error)`, `Div(divisor string) (Money, error)`, `Cmp(o Money) (int, error)`, `IsZero/IsNeg/IsPos`, `String() string` (same format as TypeScript `toString`), and in rounding.go: `Round2, Round0, Floor0, Ceil0, Round100, Floor100, RoundCash, VatForRate(base Money, ratePct string) (Money, error), RoundingLineAllowed(diff Money) bool`.
- Errors are exported sentinel/typed errors named like the TypeScript classes (`ErrParse`, `ErrCurrencyMismatch`, `ErrInvalidVatRate`, `ErrDivideByZero`); the vector's `error` string must map to them in the test.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/go.mod, go.sum | edit | the one dependency |
| backend/internal/money/money.go | create | type + arithmetic |
| backend/internal/money/rounding.go | create | rounding functions |
| backend/internal/money/vectors_test.go | create | reads ../../../testdata/money-vectors-v1.json and checks every vector |
| backend/internal/money/money_test.go | create | the unit tests in §4 step 3 |

## 4. Steps

1. Write `vectors_test.go` first: load the JSON, dispatch on `op`, compare `String()` with `result`, or compare the error kind with `error`. Fail with the vector index and op on mismatch. Do not edit it afterwards except to add a missing op mapping.
2. Implement money.go and rounding.go until `vectors_test.go` passes.
3. money_test.go: 6 table tests: `Parse` rejects "1e3", "", "abc"; `-0` equals `0`; Add across currencies errors; `Div` by "0" errors; 28-digit precision survives `Mul("1.000000000000000000001")`; `Round2("2.675")` is "2.68".
4. Run §6.

## 5. Do not touch

`packages/`, `apps/`, testdata (read only), the nofloat test. No second dependency. Hard rule 1.

## 6. Commands

- `cd backend && go test ./internal/money/... 2>&1 | tail -30` → ok
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok (nofloat included)

## 7. Acceptance

- [ ] 100 % of vectors pass, count printed in the test log (`vectors: N`)
- [ ] nofloat test still passes; exactly one dependency in go.mod, version pinned and stated in the report
- [ ] no exported function takes or returns a float or an integer amount

## 8. Stop and ask

Stop if: any vector cannot be matched after two attempts (write which vectors and the Go vs TypeScript output in the report); more than one dependency seems needed; TypeScript behaviour in a vector looks like a bug (report it, do not "fix" Go to differ); 25 tool calls.

## 9. Report

`docs/tasks/0102-report.md`, 600 tokens max, as in 0100, plus: vector count, pinned decimal version, list of ops where Go needed special handling.

## Risk list

All of `backend/internal/money/` (money rounding): the reviewer reads every line.

## Owner steps

None.
