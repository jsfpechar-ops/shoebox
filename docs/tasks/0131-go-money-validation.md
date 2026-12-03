# 0131: Go Money helpers the validation checks need

Status: todo
Ticket: GO-05 | Depends on: 0102, 0130 | Base commit: 0c9c758 | Branch: task/0131-go-money-validation | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add `Fixed2`, `RoundingLineAllowedWithin` and `IsCurrency` to the Go `money` package, and make `Parse` accept every ISO-shaped currency code with the exact TypeScript literal rule, so that every vector in `testdata/money-vectors-validation-v1.json` passes. The VAT gate (0137) depends on these four behaviours being identical to TypeScript.

## 2. Context

- Package `backend/internal/money` exists from 0102 (`Money` with unexported fields, `Parse`, `Zero`, `Add/Sub/Neg/Abs/Mul/Div/Cmp`, `IsZero/IsNeg/IsPos`, `String`, rounding.go with `Round2 … VatForRate`, `RoundingLineAllowed(diff Money) bool`, sentinel errors `ErrParse`, `ErrCurrencyMismatch`, `ErrInvalidVatRate`, `ErrDivideByZero`). Read `money.go` and `rounding.go` first (only those two).
- TypeScript truth (pasted; do not open TS files):
  - `toFixed2()`: `const rounded = amount.toDecimalPlaces(2, ROUND_HALF_UP); return (rounded.isZero() ? 0 : rounded).toFixed(2);` → always two decimals, half away from zero, never `-0.00`.
  - `roundingLineAllowed(diff, tolerance)`: `if (tolerance.isNegative()) throw new MoneyParseError(...)`; `return diff.abs().compare(tolerance) <= 0;` and `compare` throws `CurrencyMismatchError` if currencies differ. Order: negative check first, then currency.
  - `isCurrency(v)`: `/^[A-Z]{3}$/` (ASCII A–Z only). Currency is **any** such code; 0102 §2 said "only CZK and EUR", which is wrong against `currency.ts`: fix it here.
  - `Money.parse(text, c)`: literal `/^-?\d+(\.\d+)?$/` (ASCII digits) checked first → `MoneyParseError`; then currency → `InvalidCurrencyError`. `shopspring/decimal` accepts more (`1e3`, `.5`, `+1`); the regex must run before `decimal.NewFromString`.
- Required shape (exact): `type Currency string` with `const CZK Currency = "CZK"` and `EUR Currency = "EUR"`. If 0102 used another shape, change it to this one (this is the one allowed change to 0102 code) and keep every 0102 test green.
- New API (exact):

```go
// IsCurrency reports whether code is three ASCII upper-case letters (TS isCurrency).
func IsCurrency(code string) bool
// ErrInvalidCurrency is returned by Parse for a code that fails IsCurrency (TS InvalidCurrencyError).
var ErrInvalidCurrency = errors.New("money: invalid currency")
// Fixed2 is the amount rounded half away from zero to two decimals, "0.00" for any rounded zero (TS toFixed2).
func (m Money) Fixed2() string
// RoundingLineAllowedWithin reports |diff| <= tolerance. ErrParse if tolerance is negative (checked first),
// ErrCurrencyMismatch if the currencies differ (TS roundingLineAllowed with a tolerance).
func RoundingLineAllowedWithin(diff, tolerance Money) (bool, error)
```

- `RoundingLineAllowed(diff)` from 0102 stays; it may call `RoundingLineAllowedWithin` with the 1.00 CZK tolerance.
- No float anywhere (the 0100 nofloat test runs in `go test ./...`). No new dependency.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/money/vectors_validation_test.go | create | full text in step 1 |
| backend/internal/money/money.go | edit | `IsCurrency`, `ErrInvalidCurrency`, `Fixed2`, strict `Parse`, `Currency` shape |
| backend/internal/money/rounding.go | edit | `RoundingLineAllowedWithin` |

No other file may change.

## 4. Steps

1. Create `backend/internal/money/vectors_validation_test.go` with exactly:

```go
package money

import (
	"encoding/json"
	"errors"
	"fmt"
	"os"
	"strconv"
	"testing"
)

type validationVector struct {
	Op       string   `json:"op"`
	Args     []string `json:"args"`
	Currency string   `json:"currency"`
	Result   *string  `json:"result"`
	Error    *string  `json:"error"`
}

func validationErr(name string) error {
	switch name {
	case "MoneyParseError":
		return ErrParse
	case "CurrencyMismatchError":
		return ErrCurrencyMismatch
	case "InvalidCurrencyError":
		return ErrInvalidCurrency
	case "InvalidVatRateError":
		return ErrInvalidVatRate
	}
	return nil
}

func runValidationVector(v validationVector) (string, error) {
	switch v.Op {
	case "toFixed2":
		m, err := Parse(v.Args[0], Currency(v.Currency))
		if err != nil {
			return "", err
		}
		return m.Fixed2(), nil
	case "parse", "parseCurrency":
		m, err := Parse(v.Args[0], Currency(v.Currency))
		if err != nil {
			return "", err
		}
		return m.String(), nil
	case "isCurrency":
		return strconv.FormatBool(IsCurrency(v.Args[0])), nil
	case "roundingLineAllowedWithin", "roundingLineAllowedMixed":
		tolCur := Currency(v.Currency)
		if v.Op == "roundingLineAllowedMixed" {
			tolCur = EUR
		}
		d, err := Parse(v.Args[0], Currency(v.Currency))
		if err != nil {
			return "", err
		}
		tol, err := Parse(v.Args[1], tolCur)
		if err != nil {
			return "", err
		}
		ok, err := RoundingLineAllowedWithin(d, tol)
		if err != nil {
			return "", err
		}
		return strconv.FormatBool(ok), nil
	}
	return "", fmt.Errorf("unknown op %q", v.Op)
}

func TestValidationMoneyVectors(t *testing.T) {
	data, err := os.ReadFile("../../../testdata/money-vectors-validation-v1.json")
	if err != nil {
		t.Fatalf("read: %v", err)
	}
	var vs []validationVector
	if err := json.Unmarshal(data, &vs); err != nil {
		t.Fatalf("parse: %v", err)
	}
	if len(vs) < 200 {
		t.Fatalf("only %d vectors", len(vs))
	}
	for i, v := range vs {
		got, err := runValidationVector(v)
		switch {
		case v.Error != nil:
			want := validationErr(*v.Error)
			if want == nil {
				t.Fatalf("vector %d: unknown error class %q", i, *v.Error)
			}
			if !errors.Is(err, want) {
				t.Errorf("vector %d %s %q %s: got (%q, %v), want %s", i, v.Op, v.Args, v.Currency, got, err, *v.Error)
			}
		case v.Result != nil:
			if err != nil || got != *v.Result {
				t.Errorf("vector %d %s %q %s: got (%q, %v), want %q", i, v.Op, v.Args, v.Currency, got, err, *v.Result)
			}
		default:
			t.Fatalf("vector %d has neither result nor error", i)
		}
	}
	t.Logf("validation money vectors: %d", len(vs))
}
```

   Run `cd backend && go test ./internal/money/ -run TestValidationMoneyVectors 2>&1 | tail -30` → FAIL (does not compile yet). Expected.
2. Edit `money.go`: add `IsCurrency` (byte loop, `len == 3`, each byte `'A'..'Z'`), `ErrInvalidCurrency`, a package regexp `^-?[0-9]+(\.[0-9]+)?$` checked in `Parse` before decimal parsing (literal first, then currency), the `Currency` shape from §2, and `Fixed2` (use `decimal.Decimal.Round(2)`, which is half away from zero, then `StringFixed(2)`; map a zero result to `"0.00"`). Run `cd backend && go vet ./internal/money/ 2>&1 | tail -30` → clean.
3. Edit `rounding.go`: add `RoundingLineAllowedWithin` (negative tolerance → `ErrParse`; then currency mismatch → `ErrCurrencyMismatch`; then `|diff| <= tolerance`). Run `cd backend && go test ./internal/money/... 2>&1 | tail -30` → ok, including every 0102 test.
4. Run §6.

## 5. Do not touch

`packages/`, `apps/`, `testdata/` (read only), `backend/internal/nofloat/`, the 0102 test files (`vectors_test.go`, `money_test.go`). Hard rule 1. No second dependency.

## 6. Commands

- `cd backend && go test ./internal/money/... -v -run Validation 2>&1 | tail -30` → `validation money vectors: N`, ok
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok (nofloat and 0102 vectors included)

## 7. Acceptance

- [ ] 100 % of `money-vectors-validation-v1.json` passes; count in the log
- [ ] All 0102 tests still pass unchanged; nofloat passes
- [ ] `Parse("1.00", "USD")` succeeds, `Parse(".5", CZK)` fails with `ErrParse` (both are vectors)

## 8. Stop and ask

Stop if: a vector cannot be matched after two attempts (report Go vs TypeScript output); a 0102 test would have to change; `Money` would need an exported field; 25 tool calls.

## 9. Report

`docs/tasks/0131-report.md`, 600 tokens max: files changed, command tails, §7 ticked, vector count, and whether the `Currency` shape had to change (with the diff summary).

## Risk list

`backend/internal/money/money.go`, `rounding.go`: the reviewer reads every changed line.

## Owner steps

None.
