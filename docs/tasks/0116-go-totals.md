# 0116: Go overview totals (income, expenses, turnover, pending)

Status: todo
Ticket: GO-DOM-07 | Depends on: 0102, 0111, 0113, 0115 | Base commit: 0c9c758 | Branch: task/0116-go-totals | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the Přehled totals (`computeOverviewTotals`, `overviewDocDate`) to Go so that every vector in `testdata/overview-totals-vectors-v1.json` passes, exact to the last digit and erroring in exactly the same cases. These numbers are what the user sees as income, expenses and VAT-registration turnover.

## 2. Context

- TypeScript source of truth (read it fully, do not change it): `packages/domain/src/overview/totals.ts`. Port it **statement by statement in the same order**: the vectors' `error` cases depend on which values TypeScript parses (it computes a line's base *before* checking its tax effect, returns at the first uncategorized line, skips text lines, parses `totalGross` only for pending documents, and checks `counted` only when status, business flag and date allow it).
- Money (0102, `backend/internal/money`): `Parse(text, CZK)`, `Zero(CZK)`, `Add(o) (Money, error)`, `Neg()`, `Abs()`, `Mul(factor string) (Money, error)`, `Div(divisor string) (Money, error)`, `String()`, sentinel `ErrParse`. TS `amount.abs().negate()` is Go `amount.Abs().Neg()`. TS `base.multiply(pct).divide('100')` is `Mul(pct)` then `Div("100")`. TS `Money.parse(amount, CZK).multiply(fxRate)` is `Parse(amount, CZK)` then `Mul(fxRate)`. Check the exact names with `grep -n '^func' backend/internal/money/*.go` before you start; if one is missing, STOP.
- Dates (0111): `dates.LegalDate` with `Compare`, `Year()`, `Month()`, `String()`; `dates.New`. TS compares ISO strings (`date >= monthStart && date <= asOf`); in Go use `Compare` on `LegalDate` values built with `dates.New(asOf.Year(), asOf.Month(), 1)` and `dates.New(asOf.Year(), 1, 1)`.
- Enums (0113): `enums.DocumentStatus`, `DocumentClass`, `Direction`, `LineType`, `VatTreatment`, `TaxEffect`, `VatStatus` and their constants (`enums.DocumentStatusReady`, `enums.LineTypeText`, `enums.VatStatusPlatce`, `enums.DirectionOut`, ...).
- Keep the TS sets as unexported Go `map[...]bool` vars with the same members and the same comments, including `// TODO(verify): move to rule key vat.registration_turnover_policy (M09 §4.4.1)` above the turnover exclusions (this list is existing TS behaviour; moving it to the rules is a separate ticket).
- `businessFlag` is plain text (`business`, `personal`, `mixed`, `unknown`), not a DB enum: keep it `string`.
- Errors: return the first error, wrapped with `fmt.Errorf("overview totals: %w", err)` so `errors.Is(err, money.ErrParse)` still holds.

### Exact API (`backend/internal/overview/totals.go`, package `overview`)

```go
type Line struct {
	LineType         enums.LineType      `json:"lineType"`
	Net              *string             `json:"net"`   // decimal literal as stored, numeric(15,2)
	Gross            *string             `json:"gross"`
	VatTreatment     *enums.VatTreatment `json:"vatTreatment"`
	TaxEffect        *enums.TaxEffect    `json:"taxEffect"` // nil = not categorized
	BusinessSharePct string              `json:"businessSharePct"`
}

type Document struct {
	Status          enums.DocumentStatus `json:"status"`
	Class           enums.DocumentClass  `json:"class"`
	Direction       *enums.Direction     `json:"direction"`
	BusinessFlag    string               `json:"businessFlag"`
	Deleted         bool                 `json:"deleted"`
	Duzp            *dates.LegalDate     `json:"duzp"`
	IssueDate       *dates.LegalDate     `json:"issueDate"`
	ReceivedDate    *dates.LegalDate     `json:"receivedDate"`
	ServicePeriodTo *dates.LegalDate     `json:"servicePeriodTo"`
	Currency        string               `json:"currency"`
	FxRate          *string              `json:"fxRate"`
	TotalGross      *string              `json:"totalGross"`
	PartnerCountry  *string              `json:"partnerCountry"`
	PartnerVatID    *string              `json:"partnerVatId"`
	Lines           []Line               `json:"lines"`
}

type PeriodTotals struct{ Income, Expenses money.Money }
type Pending struct {
	Count    int
	GrossCZK money.Money
}
type Totals struct {
	Month        PeriodTotals
	YTD          PeriodTotals
	TurnoverYTD  money.Money
	CountedCount int // counted documents dated in the ytd period
	Pending      Pending
}

// DocDate: platform statements use the service period end, others DUZP, issue date, received date.
func DocDate(doc Document) (dates.LegalDate, bool)
func ComputeTotals(docs []Document, vatStatus enums.VatStatus, asOf dates.LegalDate) (Totals, error)
```

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/overview/totals.go` | create | the API above |
| `backend/internal/overview/totals_vectors_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/overview/totals_vectors_test.go` exactly as below (do not edit it afterwards):

```go
package overview

import (
	"encoding/json"
	"errors"
	"os"
	"strings"
	"testing"

	"github.com/jsfpechar-ops/shoebox/backend/internal/dates"
	"github.com/jsfpechar-ops/shoebox/backend/internal/enums"
	"github.com/jsfpechar-ops/shoebox/backend/internal/money"
)

type totalsOut struct {
	Month struct {
		Income   string `json:"income"`
		Expenses string `json:"expenses"`
	} `json:"month"`
	Ytd struct {
		Income   string `json:"income"`
		Expenses string `json:"expenses"`
	} `json:"ytd"`
	TurnoverYtd  string `json:"turnoverYtd"`
	CountedCount int    `json:"countedCount"`
	Pending      struct {
		Count    int    `json:"count"`
		GrossCzk string `json:"grossCzk"`
	} `json:"pending"`
}

type totalsVectors struct {
	Version int `json:"version"`
	DocDate []struct {
		Name string   `json:"name"`
		Doc  Document `json:"doc"`
		Date *string  `json:"date"`
	} `json:"docDate"`
	Totals []struct {
		Name      string     `json:"name"`
		VatStatus string     `json:"vatStatus"`
		AsOf      string     `json:"asOf"`
		Docs      []Document `json:"docs"`
		Result    *totalsOut `json:"result"`
		Error     string     `json:"error"`
	} `json:"totals"`
}

func loadTotalsVectors(t *testing.T) totalsVectors {
	t.Helper()
	raw, err := os.ReadFile("../../../testdata/overview-totals-vectors-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	var v totalsVectors
	if err := json.Unmarshal(raw, &v); err != nil {
		t.Fatal(err)
	}
	if v.Version != 1 || len(v.Totals) < 800 || len(v.DocDate) != 32 {
		t.Fatalf("vector file: version %d, %d totals, %d docDate", v.Version, len(v.Totals), len(v.DocDate))
	}
	return v
}

func TestDocDateVectors(t *testing.T) {
	v := loadTotalsVectors(t)
	for i, c := range v.DocDate {
		got, ok := DocDate(c.Doc)
		switch {
		case c.Date == nil && ok:
			t.Errorf("docDate[%d] %s: got %s, want none", i, c.Name, got.String())
		case c.Date != nil && (!ok || got.String() != *c.Date):
			t.Errorf("docDate[%d] %s: got %q (%v), want %s", i, c.Name, got.String(), ok, *c.Date)
		}
	}
	t.Logf("vectors: docDate %d", len(v.DocDate))
}

func TestTotalsVectors(t *testing.T) {
	v := loadTotalsVectors(t)
	errorsSeen := 0
	for i, c := range v.Totals {
		got, err := ComputeTotals(c.Docs, enums.VatStatus(c.VatStatus), dates.MustParse(c.AsOf))
		if c.Error != "" {
			errorsSeen++
			if err == nil {
				t.Errorf("totals[%d] %s: no error, want %s", i, c.Name, c.Error)
			} else if c.Error == "MoneyParseError" && !errors.Is(err, money.ErrParse) {
				t.Errorf("totals[%d] %s: err %v is not money.ErrParse", i, c.Name, err)
			}
			continue
		}
		if err != nil {
			t.Errorf("totals[%d] %s: unexpected error %v", i, c.Name, err)
			continue
		}
		w := c.Result
		pairs := [][3]string{
			{"month.income", got.Month.Income.String(), w.Month.Income},
			{"month.expenses", got.Month.Expenses.String(), w.Month.Expenses},
			{"ytd.income", got.YTD.Income.String(), w.Ytd.Income},
			{"ytd.expenses", got.YTD.Expenses.String(), w.Ytd.Expenses},
			{"turnoverYtd", got.TurnoverYTD.String(), w.TurnoverYtd},
			{"pending.grossCzk", got.Pending.GrossCZK.String(), w.Pending.GrossCzk},
		}
		for _, p := range pairs {
			if p[1] != p[2] {
				t.Errorf("totals[%d] %s: %s = %s, want %s", i, c.Name, p[0], p[1], p[2])
			}
		}
		if got.CountedCount != w.CountedCount || got.Pending.Count != w.Pending.Count {
			t.Errorf("totals[%d] %s: counted %d pending %d, want %d %d", i, c.Name,
				got.CountedCount, got.Pending.Count, w.CountedCount, w.Pending.Count)
		}
	}
	if errorsSeen < 5 {
		t.Fatalf("only %d error vectors", errorsSeen)
	}
	t.Logf("vectors: totals %d (errors %d)", len(v.Totals), errorsSeen)
}

func TestTotalsGroupsPresent(t *testing.T) {
	v := loadTotalsVectors(t)
	for _, g := range []string{"A ", "B ", "C ", "D ", "E ", "F ", "G ", "H "} {
		found := false
		for _, c := range v.Totals {
			if strings.HasPrefix(c.Name, g) {
				found = true
				break
			}
		}
		if !found {
			t.Errorf("group %q missing", g)
		}
	}
}
```

2. Create `backend/internal/overview/totals.go` (package comment: `// Package overview holds the pure Přehled computations (M09): totals, limit meters, holidays and deadlines. No I/O, no wall clock, money as money.Money only (ADR-007).`). Port `totals.ts` until step 1 passes. Command: `cd backend && go test ./internal/overview/... -run 'Totals|DocDate' -v 2>&1 | tail -30` → 3 PASS, `vectors:` lines.

3. Run §6.

## 5. Do not touch

`packages/`, `testdata/` (read only), `backend/internal/money/`, `backend/internal/dates/`, `backend/internal/enums/`, `backend/internal/nofloat/`. No dependency. Hard rules 1 (no float, no rate literal; the only numeric literal allowed is `"100"` for the business-share divisor) and 3 (this is pure code; org scoping is the caller's job, add no DB access).

## 6. Commands

- `cd backend && go test ./internal/overview/... -v -run 'Totals|DocDate' 2>&1 | tail -30` → PASS
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok`

## 7. Acceptance

- [ ] 100 % of docDate and totals vectors pass, error cases included; counts in the report
- [ ] the turnover exclusion list keeps its `TODO(verify)` comment; no float; go.mod unchanged
- [ ] `git status` shows only the two new files

## 8. Stop and ask

Stop, and write the report, if:

- a 0102 Money method named in §2 is missing or has another signature;
- a vector cannot be matched after two attempts: write the vector name, Go output and expected output; if Go's `Mul`/`Div` output format differs from TypeScript (for example trailing zeros), that is a 0102 bug: report it, do not format around it here;
- a vector looks like a TypeScript bug (report it; Go must match TypeScript, not "fix" it);
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0116-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts, and any place where Go needed care to keep the TypeScript evaluation order.

## Risk list (for the reviewer)

`backend/internal/overview/totals.go` (money shown to the user and the VAT-registration turnover): read every line against `totals.ts`.

## Owner steps

None.
