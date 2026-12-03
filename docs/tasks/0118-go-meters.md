# 0118: Go limit meters (VAT registration, paušální daň, paušální výdaje)

Status: todo
Ticket: GO-DOM-09 | Depends on: 0102, 0111, 0113, 0114, 0117 | Base commit: 0c9c758 | Branch: task/0118-go-meters | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `meterLevel` and `computeLimitMeters` to Go so that every vector in `testdata/overview-meters-vectors-v1.json` passes. These meters warn the user before they cross the VAT-registration threshold or lose the flat-tax regime, so a wrong limit or level is a legal risk.

## 2. Context

- TypeScript source of truth (read it fully, do not change it): `packages/domain/src/overview/meters.ts`. Key behaviour:
  - `METER_RATIOS = { warn: '0.80', alert: '0.95' }` and `PAUSAL_BAND_WARN_CZK = '100000'` are product config (M09 §4.4), not law: keep them as Go constants with the same comments.
  - `meterLevel`: `exceeded` if current > limit; else ratio = current / limit; `alert` if ratio ≥ 0.95; `warn` if ratio ≥ 0.80 **or** extraWarn; else `ok`.
  - `percent = floor(current / limit × 100)`, floor toward **minus infinity** (`-0.25` → `-1`). Order of operations as in TS: divide first, then multiply by 100, then floor.
  - VAT meters (`vat_calendar_year`, `vat_immediate`, over turnover) only when `vatStatus != platce`.
  - `pausalni_dan`: band = `pausalDanBand` or 1 when nil; the ceiling is the **largest** `max_income` among the band's ceilings that have no `requires_dominant_rate_in`, or whose list contains the profile's rate (rate nil never qualifies for a list). No qualifying ceiling (or no such band) → error (TS throws). `extraWarn` = ceiling − incomeYtd ≤ 100 000. Hint `set_activity_type` when the rate is nil. Then the `pausalni_dan_eligibility` meter with `max_income`.
  - `pausalni_vydaje` with a rate: cap = `rates_caps[rate]`; if the key is missing, no meter; limit = cap ÷ (rate ÷ 100). In Go compute it as `cap.Mul("100")` then `.Div(strconv.Itoa(rate))` (the same exact quotient; the vectors compare `String()`).
  - Meter order in the result is the TS push order.
- Money (0102): `Parse`, `Sub`, `Mul(string)`, `Div(string)`, `Cmp`, `String`, `Floor0`. `Floor0` rounds toward zero, so for the percent floor: `f := Floor0(x)`; if `f > x` (`Cmp`), subtract 1. Then `strconv.Atoi(f.String())`. Check exact names and signatures with `grep -n '^func' backend/internal/money/*.go` first.
- Ratio: `ratio, err := current.Div(limit.String())`, compared with `money.Parse(MeterAlertRatio, CZK)` and `money.Parse(MeterWarnRatio, CZK)`. Using the same divide-then-compare path as TS keeps the 28-digit rounding identical.
- Rules (0114, `backend/internal/czrules`): `VatRegistrationThresholds`, `PausalniDanBands`, `PausalniDanEligibility`, `PausalniVydajeCaps(src, at)`; ceilings carry `RequiresDominantRateIn []string` (compare with `strconv.Itoa(rate)`).
- A rule lookup happens only on the branch that needs it (a VAT payer on `danova_evidence` reads no rules): keep that, it decides which vectors error.

### Exact API (`backend/internal/overview/meters.go`, package `overview`)

```go
const (
	MeterWarnRatio    = "0.80"   // product config (M09 §4.4), not law
	MeterAlertRatio   = "0.95"
	PausalBandWarnCZK = "100000" // product config (M09 §4.4.2, Competitor C's warning)
)

type MeterLevel string
const (
	MeterOK       MeterLevel = "ok"
	MeterWarn     MeterLevel = "warn"
	MeterAlert    MeterLevel = "alert"
	MeterExceeded MeterLevel = "exceeded"
)

type MeterID string
const (
	MeterVatCalendarYear        MeterID = "vat_calendar_year"
	MeterVatImmediate           MeterID = "vat_immediate"
	MeterPausalniDanBand        MeterID = "pausalni_dan_band"
	MeterPausalniDanEligibility MeterID = "pausalni_dan_eligibility"
	MeterPausalniVydajeCap      MeterID = "pausalni_vydaje_cap"
)

type MeterHint string
const (
	HintNone            MeterHint = ""
	HintSetActivityType MeterHint = "set_activity_type"
)

type MeterProfile struct {
	VatStatus     enums.VatStatus `json:"vatStatus"`
	TaxRegime     enums.TaxRegime `json:"taxRegime"`
	PausalRate    *int            `json:"pausalRate"`    // 80, 60, 40, 30 or nil
	PausalDanBand *int            `json:"pausalDanBand"` // 1, 2, 3 or nil
}

type MeterTotals struct{ IncomeYTD, TurnoverYTD money.Money }

type LimitMeter struct {
	ID      MeterID
	Current money.Money
	Limit   money.Money
	Percent int // display only
	Level   MeterLevel
	Hint    MeterHint
}

func MeterLevelOf(current, limit money.Money, extraWarn bool) (MeterLevel, error)
func ComputeLimitMeters(p MeterProfile, t MeterTotals, src czrules.Source, at dates.LegalDate) ([]LimitMeter, error)
```

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/overview/meters.go` | create | the API above |
| `backend/internal/overview/meters_vectors_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/overview/meters_vectors_test.go` exactly as below (do not edit it afterwards):

```go
package overview

import (
	"encoding/json"
	"os"
	"testing"

	"github.com/jsfpechar-ops/shoebox/backend/internal/dates"
	"github.com/jsfpechar-ops/shoebox/backend/internal/money"
	"github.com/jsfpechar-ops/shoebox/backend/internal/rules"
)

type metersVectors struct {
	Version int `json:"version"`
	Levels  []struct {
		Current   string `json:"current"`
		Limit     string `json:"limit"`
		ExtraWarn bool   `json:"extraWarn"`
		Level     string `json:"level"`
	} `json:"levels"`
	Meters []struct {
		Date        string       `json:"date"`
		Profile     MeterProfile `json:"profile"`
		IncomeYtd   string       `json:"incomeYtd"`
		TurnoverYtd string       `json:"turnoverYtd"`
		Meters      []struct {
			ID      string  `json:"id"`
			Current string  `json:"current"`
			Limit   string  `json:"limit"`
			Percent int     `json:"percent"`
			Level   string  `json:"level"`
			Hint    *string `json:"hint"`
		} `json:"meters"`
		Error string `json:"error"`
	} `json:"meters"`
}

func loadMetersVectors(t *testing.T) metersVectors {
	t.Helper()
	raw, err := os.ReadFile("../../../testdata/overview-meters-vectors-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	var v metersVectors
	if err := json.Unmarshal(raw, &v); err != nil {
		t.Fatal(err)
	}
	if v.Version != 1 || len(v.Levels) != 60 || len(v.Meters) != 870 {
		t.Fatalf("vector file: version %d, %d levels, %d meters", v.Version, len(v.Levels), len(v.Meters))
	}
	return v
}

func czkOf(t *testing.T, s string) money.Money {
	t.Helper()
	m, err := money.Parse(s, money.CZK)
	if err != nil {
		t.Fatal(err)
	}
	return m
}

func TestMeterLevelVectors(t *testing.T) {
	v := loadMetersVectors(t)
	for i, c := range v.Levels {
		got, err := MeterLevelOf(czkOf(t, c.Current), czkOf(t, c.Limit), c.ExtraWarn)
		if err != nil || string(got) != c.Level {
			t.Errorf("levels[%d] %s/%s extra=%v = %s, %v; want %s", i, c.Current, c.Limit, c.ExtraWarn, got, err, c.Level)
		}
	}
	t.Logf("vectors: levels %d", len(v.Levels))
}

func TestLimitMeterVectors(t *testing.T) {
	v := loadMetersVectors(t)
	set, err := rules.Load("../../../testdata/rules-snapshot-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	for i, c := range v.Meters {
		totals := MeterTotals{IncomeYTD: czkOf(t, c.IncomeYtd), TurnoverYTD: czkOf(t, c.TurnoverYtd)}
		got, err := ComputeLimitMeters(c.Profile, totals, set, dates.MustParse(c.Date))
		if c.Error != "" {
			if err == nil {
				t.Errorf("meters[%d]: no error, want %s", i, c.Error)
			}
			continue
		}
		if err != nil || len(got) != len(c.Meters) {
			t.Errorf("meters[%d] %s %+v: %d meters, %v; want %d", i, c.Date, c.Profile, len(got), err, len(c.Meters))
			continue
		}
		for j, w := range c.Meters {
			g := got[j]
			hint := ""
			if w.Hint != nil {
				hint = *w.Hint
			}
			if string(g.ID) != w.ID || g.Current.String() != w.Current || g.Limit.String() != w.Limit ||
				g.Percent != w.Percent || string(g.Level) != w.Level || string(g.Hint) != hint {
				t.Errorf("meters[%d][%d] %s %+v: got %s %s %s %d %s %q, want %s %s %s %d %s %q", i, j, c.Date, c.Profile,
					g.ID, g.Current.String(), g.Limit.String(), g.Percent, g.Level, g.Hint,
					w.ID, w.Current, w.Limit, w.Percent, w.Level, hint)
			}
		}
	}
	t.Logf("vectors: meters %d", len(v.Meters))
}
```

   If the CZK constant from 0102 has another name than `money.CZK`, STOP (the test is fixed).

2. Create `backend/internal/overview/meters.go`, porting `meters.ts` until step 1 passes. If `totals.go` (0116) is not in the package yet, start `meters.go` with the package comment `// Package overview holds the pure Přehled computations (M09): totals, limit meters, holidays and deadlines. No I/O, no wall clock, money as money.Money only (ADR-007).` Command: `cd backend && go test ./internal/overview/... -run 'Meter' -v 2>&1 | tail -30` → 2 PASS, `vectors:` lines.

3. Run §6.

## 5. Do not touch

`packages/`, `testdata/` (read only), every other file under `backend/internal/`. No dependency. Hard rule 1: no threshold, cap, band amount or rate literal in `meters.go`; the only numeric literals allowed are the three product constants above, `"100"` and `1` (default band and the floor step). No float anywhere.

## 6. Commands

- `cd backend && go test ./internal/overview/... -v -run 'Meter' 2>&1 | tail -30` → PASS
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok`

## 7. Acceptance

- [ ] 100 % of the 60 level and 870 meter vectors pass; counts in the report
- [ ] `grep -nE '2000000|2536500|1600000|1200000' backend/internal/overview/meters.go` → no match
- [ ] `git status` shows only the two new files

## 8. Stop and ask

Stop, and write the report, if:

- a 0102 Money function or the 0114 accessors named in §2 are missing or differ;
- a vector cannot be matched after two attempts: write the vector index, Go output and expected output (a `Div` digit difference is a 0102 bug: report it, do not round around it);
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0118-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts.

## Risk list (for the reviewer)

`backend/internal/overview/meters.go` (legal-limit warnings): check the ceiling selection, the floor toward minus infinity and the 100 000 Kč warning against `meters.ts`.

## Owner steps

None.
