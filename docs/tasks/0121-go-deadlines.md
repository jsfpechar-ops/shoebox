# 0121: Go upcoming deadlines (VAT, control statement, advances, income tax return)

Status: todo
Ticket: GO-DOM-12 | Depends on: 0113, 0114, 0119, 0120 | Base commit: 0c9c758 | Branch: task/0121-go-deadlines | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `upcomingDeadlines` to Go so that the `deadlines` group of `testdata/overview-deadlines-vectors-v1.json` passes: every due date, legal due date, period and amount equal to TypeScript, and an error in exactly the same cases. The Přehled screen shows these dates to the user as "pay or file by".

## 2. Context

- TypeScript source of truth (read lines 1-265, do not change it): `packages/domain/src/overview/deadlines.ts`: `Generator` zod schema, `applies`, `periodsFor`, `legalDueOf`, `amountFor`, `parseGenerators`, `upcomingDeadlines`. Port it in the same evaluation order:
  1. generators = `deadlines.generators` at `asOf`; items that fail the schema are **dropped silently** (TS `safeParse`), valid ones keep their list order;
  2. `windowEnd = asOf + windowDays`;
  3. per generator that applies, per period: `legalDue`, then `due = ShiftDate(legalDue, shift)` (this reads holidays even for periods outside the window), then skip if `due < asOf` or `due > windowEnd`, then the amount (rules read at `periodStart`), then `holidaysMissing = CzHolidays(due.Year()).MovableMissing`;
  4. sort by due, then kind priority (`vat_return, kh, pausalni_dan_advance, social_advance, health_advance, dap`), then periodStart; use `sort.SliceStable`.
- `periodsFor`: `year` → the previous and the current calendar year; `vat_period` with `vatPeriod == quarterly` → the previous, current and next quarter; otherwise (month, or vat_period monthly / nil) → months −3 … +3 around asOf. Month index = `year*12 + (month-1)`; quarter = month index / 3 (all non-negative, so Go `/` is fine).
- `legalDueOf`: `day_of_month_after_period` → that day in the month after the period end; `day_of_month_in_period` → that day (or the last day when `"last"`) in the period's start month; `fixed_date` → `(periodEnd.year + year_offset, month, day)`. Build each with `dates.New`; an impossible date is an error (TS `parseLegalDate` throws).
- `amountFor`: `none` → nil, not minimum; `pausalni_dan_band_monthly` → the band whose number equals `pausalDanBand` (nil band never matches → nil amount), not minimum; `insurance_min_social` / `insurance_min_health` → `insurance.min_advances` social / health, minimum = true.
- Generator schema to mirror (unknown extra keys are allowed at every level, as `z.object` strips them):
  - `kind`: one of the six kinds; `period`: `month | vat_period | year`; `shift`: `next_working_day | previous_working_day | none`; `amount`: `none | pausalni_dan_band_monthly | insurance_min_social | insurance_min_health`; `source`: a string (required).
  - `applies_if` (optional): `vat_status` (optional array of valid `vat_status` values, check with `enums.IsValue`), `tax_regime` (optional array of valid `tax_regime` values), `requires` (optional array whose only allowed item is `"insurance_self_paid"`).
  - `due` by `type`: `day_of_month_after_period {day: int}`, `day_of_month_in_period {day: int | "last"}`, `fixed_date {month: int, day: int, year_offset: int}`. Any other type, a missing field or a non-integer → invalid.
  - Decode each item from `json.RawMessage` into a private struct; for `day` use `json.RawMessage` and accept an integer or the string `"last"`.
- `applies`: a present `vat_status` list must contain the profile's status; a present `tax_regime` list must contain the regime; `requires` containing `insurance_self_paid` needs `InsuranceSelfPaid`.
- Helpers already in the package (0120): `ShiftDate`, `CzHolidays`, `ShiftPolicy` constants. Rules (0114): `czrules.DeadlineGenerators`, `PausalniDanBands`, `InsuranceMinAdvances`. Dates (0111): `New`, `DaysInMonth`, `AddDays`, `Compare`, `Year`, `Month`.

### Exact API (`backend/internal/overview/deadlines.go`, package `overview`)

```go
type DeadlineKind string

const (
	DeadlineVatReturn          DeadlineKind = "vat_return"
	DeadlineKH                 DeadlineKind = "kh"
	DeadlinePausalniDanAdvance DeadlineKind = "pausalni_dan_advance"
	DeadlineSocialAdvance      DeadlineKind = "social_advance"
	DeadlineHealthAdvance      DeadlineKind = "health_advance"
	DeadlineDAP                DeadlineKind = "dap"
)

const DefaultDeadlineWindowDays = 60

type DeadlineProfile struct {
	VatStatus         enums.VatStatus  `json:"vatStatus"`
	VatPeriod         *enums.VatPeriod `json:"vatPeriod"` // nil = monthly
	TaxRegime         enums.TaxRegime  `json:"taxRegime"`
	PausalDanBand     *int             `json:"pausalDanBand"`
	InsuranceSelfPaid bool             `json:"insuranceSelfPaid"`
}

type Deadline struct {
	Kind            DeadlineKind
	PeriodStart     dates.LegalDate
	PeriodEnd       dates.LegalDate
	LegalDue        dates.LegalDate
	Due             dates.LegalDate
	Amount          *money.Money // nil = no amount
	AmountIsMinimum bool         // insurance: the legal minimum, the user may pay more
	HolidaysMissing bool
}

func UpcomingDeadlines(p DeadlineProfile, asOf dates.LegalDate, src czrules.Source, windowDays int) ([]Deadline, error)
```

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/overview/deadlines.go` | create | the API above |
| `backend/internal/overview/deadlines_vectors_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/overview/deadlines_vectors_test.go` exactly as below (do not edit it afterwards):

```go
package overview

import (
	"encoding/json"
	"os"
	"reflect"
	"strconv"
	"strings"
	"testing"

	"github.com/jsfpechar-ops/shoebox/backend/internal/czrules"
	"github.com/jsfpechar-ops/shoebox/backend/internal/dates"
	"github.com/jsfpechar-ops/shoebox/backend/internal/rules"
)

type deadlineVectors struct {
	Version   int `json:"version"`
	Deadlines []struct {
		Profile    DeadlineProfile `json:"profile"`
		AsOf       string          `json:"asOf"`
		WindowDays int             `json:"windowDays"`
		Deadlines  []string        `json:"deadlines"`
		Error      string          `json:"error"`
	} `json:"deadlines"`
}

func encodeDeadline(d Deadline) string {
	amount := "null"
	if d.Amount != nil {
		amount = d.Amount.String()
	}
	return strings.Join([]string{string(d.Kind), d.PeriodStart.String(), d.PeriodEnd.String(), d.LegalDue.String(),
		d.Due.String(), amount, strconv.FormatBool(d.AmountIsMinimum), strconv.FormatBool(d.HolidaysMissing)}, "|")
}

func deadlineSnapshot(t *testing.T) czrules.Source {
	t.Helper()
	set, err := rules.Load("../../../testdata/rules-snapshot-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	return set
}

func TestDeadlineVectors(t *testing.T) {
	raw, err := os.ReadFile("../../../testdata/overview-deadlines-vectors-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	var v deadlineVectors
	if err := json.Unmarshal(raw, &v); err != nil {
		t.Fatal(err)
	}
	if v.Version != 1 || len(v.Deadlines) < 1200 {
		t.Fatalf("vector file: version %d, %d deadline vectors", v.Version, len(v.Deadlines))
	}
	src := deadlineSnapshot(t)
	errorsSeen := 0
	for i, c := range v.Deadlines {
		got, err := UpcomingDeadlines(c.Profile, dates.MustParse(c.AsOf), src, c.WindowDays)
		if c.Error != "" {
			errorsSeen++
			if err == nil {
				t.Errorf("deadlines[%d] %s %+v: no error, want %s", i, c.AsOf, c.Profile, c.Error)
			}
			continue
		}
		if err != nil {
			t.Errorf("deadlines[%d] %s %+v: %v", i, c.AsOf, c.Profile, err)
			continue
		}
		enc := make([]string, len(got))
		for j, d := range got {
			enc[j] = encodeDeadline(d)
		}
		if !reflect.DeepEqual(enc, append([]string{}, c.Deadlines...)) {
			t.Errorf("deadlines[%d] %s w=%d %+v:\n got %v\nwant %v", i, c.AsOf, c.WindowDays, c.Profile, enc, c.Deadlines)
		}
	}
	if errorsSeen == 0 {
		t.Fatal("no error vectors replayed")
	}
	t.Logf("vectors: deadlines %d (errors %d)", len(v.Deadlines), errorsSeen)
}

// deadlineOverride replaces one rule key and passes every other key to the snapshot.
type deadlineOverride struct {
	base  czrules.Source
	key   string
	value string
}

func (o deadlineOverride) At(key, date string) (json.RawMessage, error) {
	if key == o.key {
		return json.RawMessage(o.value), nil
	}
	return o.base.At(key, date)
}

func TestInvalidGeneratorsAreDropped(t *testing.T) {
	kh := `"period":"month","due":{"type":"day_of_month_after_period","day":25},"shift":"none","amount":"none"`
	gens := `[
		{"kind":"dap","period":"year","due":{"type":"fixed_date","month":5,"day":1,"year_offset":1},"shift":"next_working_day","amount":"none","source":"a","note":"extra keys are fine"},
		{"kind":"social_advance","period":"month","due":{"type":"day_of_month_in_period","day":"last"},"shift":"none","amount":"none","source":"b"},
		{"kind":"tax_party",` + kh + `,"source":"c"},
		{"kind":"kh",` + kh + `},
		{"kind":"kh","period":"month","due":{"type":"weekly","day":1},"shift":"none","amount":"none","source":"d"},
		{"kind":"kh","period":"month","due":{"type":"day_of_month_after_period","day":25.5},"shift":"none","amount":"none","source":"e"},
		{"kind":"kh",` + kh + `,"source":"f","applies_if":{"vat_status":["bogus"]}},
		{"kind":"kh",` + kh + `,"source":"g","applies_if":{"requires":["something_else"]}},
		{"kind":"kh","period":"week","due":{"type":"day_of_month_after_period","day":25},"shift":"none","amount":"none","source":"h"},
		{"kind":"kh","period":"month","due":{"type":"day_of_month_in_period","day":"first"},"shift":"none","amount":"none","source":"i"},
		{"kind":"kh","period":"month","due":{"type":"day_of_month_after_period","day":25},"shift":"sideways","amount":"none","source":"j"},
		{"kind":"kh","period":"month","due":{"type":"day_of_month_after_period","day":25},"shift":"none","amount":"lots","source":"k"},
		{"kind":"kh","period":"month","due":{"type":"fixed_date","month":5,"day":1},"shift":"none","amount":"none","source":"l"},
		42
	]`
	src := deadlineOverride{base: deadlineSnapshot(t), key: "deadlines.generators", value: gens}
	profile := DeadlineProfile{VatStatus: "neplatce", TaxRegime: "danova_evidence"}
	got, err := UpcomingDeadlines(profile, dates.MustParse("2026-03-15"), src, DefaultDeadlineWindowDays)
	if err != nil {
		t.Fatal(err)
	}
	enc := make([]string, len(got))
	for i, d := range got {
		enc[i] = encodeDeadline(d)
	}
	want := []string{
		"social_advance|2026-03-01|2026-03-31|2026-03-31|2026-03-31|null|false|false",
		"social_advance|2026-04-01|2026-04-30|2026-04-30|2026-04-30|null|false|false",
		"dap|2025-01-01|2025-12-31|2026-05-01|2026-05-04|null|false|false",
	}
	if !reflect.DeepEqual(enc, want) {
		t.Fatalf("got %v\nwant %v", enc, want)
	}
}
```

2. Create `backend/internal/overview/deadlines.go`, porting `deadlines.ts` (everything after `shiftDate`) until step 1 passes. Command: `cd backend && go test ./internal/overview/... -run 'Deadline|Generators' -v 2>&1 | tail -30` → 2 PASS, `vectors:` line.

3. Run §6.

## 5. Do not touch

`packages/` (including `rules/cz/deadlines.ts`), `testdata/` (read only), `backend/internal/overview/holidays.go` and every other existing file under `backend/internal/`. No dependency. Hard rule 1: no day-of-month, month or amount from the law in `deadlines.go`; every one comes from the generators and rule keys. No float.

## 6. Commands

- `cd backend && go test ./internal/overview/... -v -run 'Deadline|Generators' 2>&1 | tail -30` → PASS
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok` (totals, meters and holiday vectors still pass)

## 7. Acceptance

- [ ] 100 % of the deadline vectors pass, error vectors included; counts in the report
- [ ] `TestInvalidGeneratorsAreDropped` passes unchanged
- [ ] `grep -nE '\b(25|20|8)\b' backend/internal/overview/deadlines.go` → no due-day literal (report any match and why it is not law)
- [ ] `git status` shows only the two new files

## 8. Stop and ask

Stop, and write the report, if:

- `ShiftDate`/`CzHolidays` (0120) or the 0114 accessors are missing or differ;
- a vector cannot be matched after two attempts: write the vector index, Go output and expected output;
- a vector looks like a TypeScript bug (report it; Go must match TypeScript);
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0121-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts.

## Risk list (for the reviewer)

`backend/internal/overview/deadlines.go` (statutory due dates and insurance minimums): read the generator validation, the period windows and the evaluation order against `deadlines.ts`.

## Owner steps

None.
