# 0140: Go `validation.Run`: all checks in TypeScript order

Status: todo
Ticket: GO-05 | Depends on: 0136, 0137, 0138, 0139 | Base commit: 0c9c758 | Branch: task/0140-go-validation-run | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add the one public entry point `validation.Run(input, options)` that runs every check in the TypeScript order, and prove on every vector that its full result list equals `runProtoChecks`. This is what the Go worker will call to decide whether a document may become `ready`.

## 2. Context

- All checks exist in `backend/internal/validation` (0135–0139): `checkVat(in, cur, today, rs) ([]Result, error)`, `checkIdentifiers(in)`, `checkDates(in, today)`, `checkVatRateMissing(in, cur)`, `checkVatPayer(in, cur)`, `checkPaid(in)`, `checkBuyer(in, org)`, `docCurrency(in)`, `isLegalDate(s)`.
- TypeScript being ported (`checks.ts`, verbatim):

```ts
export function runProtoChecks(input: ProtoCheckInput, options: ProtoCheckOptions): ProtoCheckResult[] {
  const currency = input.currency !== null && isCurrency(input.currency) ? input.currency : CZK;
  return [
    ...checkVat(input, currency, options.today),
    ...checkIdentifiers(input),
    ...checkDates(input, options.today),
    ...checkVatRateMissing(input, currency),
    ...checkVatPayer(input, currency),
    ...checkPaid(input),
    ...checkBuyer(input, options.org),
  ];
}
```

- Go adds two guards TypeScript gets from its types: `opts.Today` must be a legal date and `opts.Rules` must be non-nil; otherwise return `ErrBadOptions` and no results. These never change a result on valid input.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/run.go | create | `ErrBadOptions`, `Run` (full text step 2) |
| backend/internal/validation/run_test.go | create | full text step 1 |

No other file may change.

## 4. Steps

1. Create `run_test.go` with exactly:

```go
package validation

import (
	"errors"
	"testing"
)

func TestRunMatchesTypeScriptOnEveryVector(t *testing.T) {
	v := loadVectors(t)
	rs := loadRules(t)
	results := 0
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		got, err := Run(in, Options{Today: c.Today, Org: c.Org, Rules: rs})
		if err != nil {
			t.Errorf("%s: %v", c.Name, err)
			continue
		}
		assertSameResults(t, c.Name, got, c.Results)
		results += len(got)
	}
	t.Logf("run vectors: %d cases, %d results", len(v.Checks), results)
}

func TestRunEveryCheckIDAppears(t *testing.T) {
	v := loadVectors(t)
	rs := loadRules(t)
	seen := map[CheckID]bool{}
	for _, c := range v.Checks {
		got, _ := Run(decodeInput(t, c.Name, c.Input), Options{Today: c.Today, Org: c.Org, Rules: rs})
		for _, r := range got {
			seen[r.ID] = true
		}
	}
	for _, id := range CheckIDs {
		if !seen[id] {
			t.Errorf("no vector produces %s", id)
		}
	}
}

func TestRunRejectsBadOptions(t *testing.T) {
	rs := loadRules(t)
	in := Input{VatRecap: []RecapLine{}}
	if _, err := Run(in, Options{Today: "2026-13-01", Rules: rs}); !errors.Is(err, ErrBadOptions) {
		t.Errorf("bad today: got %v", err)
	}
	if _, err := Run(in, Options{Today: "2026-10-19"}); !errors.Is(err, ErrBadOptions) {
		t.Errorf("nil rules: got %v", err)
	}
	got, err := Run(in, Options{Today: "2026-10-19", Rules: rs})
	if err != nil || got == nil {
		t.Errorf("empty input: got %v, %v; want empty non-nil", got, err)
	}
}
```

2. Create `run.go` with exactly:

```go
package validation

import (
	"errors"
	"fmt"
)

// ErrBadOptions: Today is not a YYYY-MM-DD legal date, or Rules is nil.
var ErrBadOptions = errors.New("validation: bad options")

// Run is TypeScript runProtoChecks: every applicable check, in the same order. An absent field gives no result for its check.
func Run(in Input, opts Options) ([]Result, error) {
	if !isLegalDate(opts.Today) || opts.Rules == nil {
		return nil, ErrBadOptions
	}
	cur := docCurrency(in)
	vat, err := checkVat(in, cur, opts.Today, opts.Rules)
	if err != nil {
		return nil, fmt.Errorf("validation: vat: %w", err)
	}
	out := make([]Result, 0, 16)
	out = append(out, vat...)
	out = append(out, checkIdentifiers(in)...)
	out = append(out, checkDates(in, opts.Today)...)
	out = append(out, checkVatRateMissing(in, cur)...)
	out = append(out, checkVatPayer(in, cur)...)
	out = append(out, checkPaid(in)...)
	out = append(out, checkBuyer(in, opts.Org)...)
	return out, nil
}
```

   Run `cd backend && go test ./internal/validation/... -run Run -v 2>&1 | tail -30` → 3 ok.
3. Run §6.

## 5. Do not touch

Every other file in `backend/internal/validation/`, `testdata/`. If a full-list mismatch appears that the per-check tests did not catch, it is an ordering bug: STOP and report, do not change a check file.

## 6. Commands

- `cd backend && go test ./internal/validation/... -v -run Run 2>&1 | tail -30` → 3 ok, `run vectors: N cases, M results`
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok

## 7. Acceptance

- [ ] `Run` equals `runProtoChecks` on every vector case (full list, order included)
- [ ] All 11 check IDs appear in some vector result

## 8. Stop and ask

Stop if: a check function has another signature than §2; any mismatch; 25 tool calls.

## 9. Report

`docs/tasks/0140-report.md`, 600 tokens max: files changed, command tails, §7 ticked, case and result counts.

## Risk list

`backend/internal/validation/run.go` (the gate entry point).

## Owner steps

None.
