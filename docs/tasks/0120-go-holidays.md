# 0120: Go Czech public holidays, working days and date shifting

Status: todo
Ticket: GO-DOM-11 | Depends on: 0111, 0114, 0119 | Base commit: 0c9c758 | Branch: task/0120-go-holidays | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `czHolidays`, `isCzWorkingDay` and `shiftDate` to Go so that the `holidays`, `workingDays` and `shifts` groups of `testdata/overview-deadlines-vectors-v1.json` pass. Every statutory deadline that falls on a weekend or holiday moves with these functions (daňový řád § 33).

## 2. Context

- TypeScript source of truth (read the first 150 lines, do not change it): `packages/domain/src/overview/deadlines.ts`, functions `czHolidays`, `isCzWorkingDay`, `shiftDate`. Behaviour:
  - `czHolidays(year)`: reads `calendar.cz_public_holidays` at `year-01-01`; the set is every `fixed` `MM-DD` plus the `movable[year]` list, each prefixed with the year; `movableMissing` is true when `movable` has no entry for that year. A rule lookup error propagates.
  - `isCzWorkingDay(date)`: Saturday and Sunday are not working days; otherwise it is a working day unless it is in `czHolidays(date.year)`. (TS checks the weekday **before** reading the rules; keep that order, it decides which vectors error.)
  - `shiftDate(date, policy)`: `none` returns the date unchanged without reading rules; `next_working_day` steps +1 day, `previous_working_day` steps -1 day, until a working day.
- In Go, a `MM-DD` that does not make a real date for that year (for example `02-29` in 2026) is skipped silently: in TS it is a string that can never match a real date, so the result is the same.
- Guard: if `ShiftDate` takes more than 31 steps, return an error (`ErrNoWorkingDay`); TS has no guard, but no real calendar reaches it.
- Dates (0111): `dates.New(y, m, d)`, `(LegalDate).Year()`, `Weekday()`, `AddDays(n)`. Rules (0114): `czrules.CzPublicHolidays(src, at) (PublicHolidays, error)` with `Fixed []string`, `Movable map[string][]string`; `czrules.Source`.

### Exact API (`backend/internal/overview/holidays.go`, package `overview`)

```go
type ShiftPolicy string

const (
	ShiftNextWorkingDay     ShiftPolicy = "next_working_day"
	ShiftPreviousWorkingDay ShiftPolicy = "previous_working_day"
	ShiftNone               ShiftPolicy = "none"
)

var ErrNoWorkingDay = errors.New("overview: no working day within 31 days")
var ErrUnknownShiftPolicy = errors.New("overview: unknown shift policy")

// Holidays is the set of Czech public holidays of one year.
type Holidays struct {
	dates          map[dates.LegalDate]bool
	MovableMissing bool // the rules have no Easter dates for this year
}

func (h Holidays) Has(d dates.LegalDate) bool
func (h Holidays) Sorted() []dates.LegalDate // ascending
func CzHolidays(year int, src czrules.Source) (Holidays, error)
func IsCzWorkingDay(d dates.LegalDate, src czrules.Source) (bool, error)
func ShiftDate(d dates.LegalDate, policy ShiftPolicy, src czrules.Source) (dates.LegalDate, error)
```

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/overview/holidays.go` | create | the API above |
| `backend/internal/overview/holidays_vectors_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/overview/holidays_vectors_test.go` exactly as below (do not edit it afterwards):

```go
package overview

import (
	"encoding/json"
	"errors"
	"os"
	"testing"

	"github.com/jsfpechar-ops/shoebox/backend/internal/czrules"
	"github.com/jsfpechar-ops/shoebox/backend/internal/dates"
	"github.com/jsfpechar-ops/shoebox/backend/internal/rules"
)

type holidayVectors struct {
	Version  int `json:"version"`
	Holidays []struct {
		Year           int      `json:"year"`
		Dates          []string `json:"dates"`
		MovableMissing bool     `json:"movableMissing"`
		Error          string   `json:"error"`
	} `json:"holidays"`
	WorkingDays [][2]json.RawMessage `json:"workingDays"`
	Shifts      [][3]string          `json:"shifts"`
}

func loadHolidayVectors(t *testing.T) (holidayVectors, czrules.Source) {
	t.Helper()
	raw, err := os.ReadFile("../../../testdata/overview-deadlines-vectors-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	var v holidayVectors
	if err := json.Unmarshal(raw, &v); err != nil {
		t.Fatal(err)
	}
	if v.Version != 1 || len(v.Holidays) != 8 || len(v.WorkingDays) != 1095 || len(v.Shifts) != 729 {
		t.Fatalf("vector file: version %d, %d holidays, %d working days, %d shifts",
			v.Version, len(v.Holidays), len(v.WorkingDays), len(v.Shifts))
	}
	set, err := rules.Load("../../../testdata/rules-snapshot-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	return v, set
}

func TestHolidayVectors(t *testing.T) {
	v, src := loadHolidayVectors(t)
	for _, c := range v.Holidays {
		h, err := CzHolidays(c.Year, src)
		if c.Error != "" {
			if err == nil {
				t.Errorf("holidays %d: no error, want %s", c.Year, c.Error)
			}
			continue
		}
		if err != nil {
			t.Errorf("holidays %d: %v", c.Year, err)
			continue
		}
		got := h.Sorted()
		if len(got) != len(c.Dates) || h.MovableMissing != c.MovableMissing {
			t.Errorf("holidays %d: %d dates missing=%v, want %d missing=%v", c.Year, len(got), h.MovableMissing, len(c.Dates), c.MovableMissing)
			continue
		}
		for i, d := range got {
			if d.String() != c.Dates[i] || !h.Has(d) {
				t.Errorf("holidays %d[%d] = %s, want %s", c.Year, i, d.String(), c.Dates[i])
			}
		}
	}
	t.Logf("vectors: holidays %d", len(v.Holidays))
}

func TestWorkingDayVectors(t *testing.T) {
	v, src := loadHolidayVectors(t)
	for i, pair := range v.WorkingDays {
		var date string
		var want bool
		if err := json.Unmarshal(pair[0], &date); err != nil {
			t.Fatal(err)
		}
		if err := json.Unmarshal(pair[1], &want); err != nil {
			t.Fatal(err)
		}
		got, err := IsCzWorkingDay(dates.MustParse(date), src)
		if err != nil || got != want {
			t.Errorf("workingDays[%d] %s = %v, %v; want %v", i, date, got, err, want)
		}
	}
	t.Logf("vectors: workingDays %d", len(v.WorkingDays))
}

func TestShiftVectors(t *testing.T) {
	v, src := loadHolidayVectors(t)
	for i, s := range v.Shifts {
		d := dates.MustParse(s[0])
		next, err1 := ShiftDate(d, ShiftNextWorkingDay, src)
		prev, err2 := ShiftDate(d, ShiftPreviousWorkingDay, src)
		same, err3 := ShiftDate(d, ShiftNone, nil)
		if err1 != nil || err2 != nil || err3 != nil || next.String() != s[1] || prev.String() != s[2] || same != d {
			t.Errorf("shifts[%d] %s: next %s prev %s none %s (%v %v %v); want %s %s", i, s[0],
				next.String(), prev.String(), same.String(), err1, err2, err3, s[1], s[2])
		}
	}
	if _, err := ShiftDate(dates.MustParse("2026-10-31"), ShiftPolicy("sideways"), src); !errors.Is(err, ErrUnknownShiftPolicy) {
		t.Errorf("unknown policy err = %v", err)
	}
	t.Logf("vectors: shifts %d", len(v.Shifts))
}
```

   Note: `ShiftDate(d, ShiftNone, nil)` passes a nil source on purpose: `none` must not read rules.

2. Create `backend/internal/overview/holidays.go` until step 1 passes. If neither `totals.go` nor `meters.go` is in the package yet, start the file with the package comment `// Package overview holds the pure Přehled computations (M09): totals, limit meters, holidays and deadlines. No I/O, no wall clock, money as money.Money only (ADR-007).` Command: `cd backend && go test ./internal/overview/... -run 'Holiday|WorkingDay|Shift' -v 2>&1 | tail -30` → 3 PASS, `vectors:` lines.

3. Run §6.

## 5. Do not touch

`packages/`, `testdata/` (read only), every other file under `backend/internal/`. No dependency. Hard rule 1: no holiday date literal in `holidays.go`; every date comes from the rules.

## 6. Commands

- `cd backend && go test ./internal/overview/... -v -run 'Holiday|WorkingDay|Shift' 2>&1 | tail -30` → PASS
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok`

## 7. Acceptance

- [ ] 100 % of the holiday, working-day and shift vectors pass; counts in the report
- [ ] `grep -nE '"(0[1-9]|1[0-2])-[0-3][0-9]"' backend/internal/overview/holidays.go` → no match
- [ ] `git status` shows only the two new files

## 8. Stop and ask

Stop, and write the report, if:

- `testdata/overview-deadlines-vectors-v1.json` (0119) or `czrules.CzPublicHolidays` (0114) is missing;
- a vector cannot be matched after two attempts: write the vector, Go output and expected output;
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0120-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts.

## Risk list (for the reviewer)

`backend/internal/overview/holidays.go` (moves legal deadlines): check the weekday-before-rules order and the year used for the lookup.

## Owner steps

None.
