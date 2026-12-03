# 0114: Go typed views of the rule keys the overview reads

Status: todo
Ticket: GO-DOM-05 | Depends on: 0102, 0103, 0111 | Base commit: 0c9c758 | Branch: task/0114-go-czrules | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a Go package that turns the raw JSON rule values from the 0103 loader into typed Go values (whole CZK amounts as `money.Money`, never floats) for the seven keys the overview uses: VAT registration thresholds, paušální daň bands and eligibility, paušální výdaje caps, minimum insurance advances, public holidays and deadline generators. Limits and deadlines in Go then come only from the rule tables (hard rule 1), with one strict decoder per key.

## 2. Context

- 0103 created `backend/internal/rules` with `Load(path string) (*Set, error)` and `(*Set) At(key string, date string) (json.RawMessage, error)` (date `YYYY-MM-DD`). Check with `grep -n 'func Load\|func (s \*Set) At' backend/internal/rules/*.go`; if the signatures differ, STOP.
- 0102 created `backend/internal/money`: `money.Parse(text string, c Currency) (Money, error)`, `(Money) String()`. Use its CZK constant (`grep -n 'CZK' backend/internal/money/*.go`).
- 0111 created `backend/internal/dates` (`dates.LegalDate`, `MustParse`, `String()`).
- The TS zod shapes (from `packages/domain/src/rules/law.ts` and `atoms.ts`; pasted, do not open):
  - `CzkWhole` = integer ≥ 0 (JSON number). `Pct` = number 0-100 with at most two decimals. `MonthDay` = `MM-DD` matching `^(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$`. `YearKey` = `^\d{4}$`.
  - `vat.registration_thresholds`: strict `{ calendar_year: CzkWhole, immediate: CzkWhole }`
  - `pausalni_dan.bands`: array (≥ 1) of strict `{ band: int 1-3, monthly: CzkWhole, ceilings: array (≥ 1) of strict { max_income: CzkWhole, requires_dominant_rate_in?: array (≥ 1) of Pct } }`
  - `pausalni_dan.eligibility`: strict `{ max_income: CzkWhole, max_other_income: CzkWhole }`
  - `pausalni_vydaje.rates_caps`: object whose keys are only `"80" | "60" | "40" | "30"` (any subset), values CzkWhole
  - `insurance.min_advances`: strict `{ social: CzkWhole, health: CzkWhole }`
  - `calendar.cz_public_holidays`: strict `{ fixed: array (≥ 1) of MonthDay, movable: object YearKey → array of MonthDay }`
  - `deadlines.generators`: array of loose objects with a `kind`; returned raw, the overview (0121) validates each item.
- Values at 2026-10-25 in today's rule data (`packages/domain/src/rules/cz/2026.ts`, valid from 2026-01-01, open end; the 2025 file ends 2025-12-31; no data before 2025): thresholds 2 000 000 / 2 536 500; bands 1: monthly 9 162, ceilings 1 000 000, 1 500 000 (rates 80, 60), 2 000 000 (rate 80); band 2: 16 745, ceilings 1 500 000, 2 000 000 (80, 60); band 3: 27 139, ceiling 2 000 000; eligibility 2 000 000 / 50 000; caps 80: 1 600 000, 60: 1 200 000, 40: 800 000, 30: 600 000; min advances social 5 005, health 3 306; 11 fixed holidays, movable years 2025-2030 (2026: `04-03`, `04-06`); 6 deadline generators.
- Decoding rules: `json.NewDecoder` with, for strict objects, `DisallowUnknownFields()`. Decode every number field as `json.RawMessage` (not `json.Number`: encoding/json also accepts a JSON *string* into a `json.Number`, which the test forbids). A whole CZK amount's raw token must match `^\d+$` (no quotes, `.`, exponent or sign) and becomes `money.Parse(string(raw), CZK)`; a band must match `^[123]$`; anything else, a missing field (empty raw), an empty required array or a bad key returns an error wrapping `ErrBadValue`. A percentage stays text (`"80"`, `"29.5"`): its raw token must match `^\d{1,3}(\.\d{1,2})?$`. A source error is wrapped as `fmt.Errorf("czrules: %s at %s: %w", key, at, err)`.

### Exact API (`backend/internal/czrules/czrules.go`)

```go
// Source is what the rules loader provides; *rules.Set satisfies it.
type Source interface {
	At(key string, date string) (json.RawMessage, error)
}

var ErrBadValue = errors.New("czrules: rule value has an unexpected shape")

type RegistrationThresholds struct{ CalendarYear, Immediate money.Money }
type PausalDanCeiling struct {
	MaxIncome              money.Money
	RequiresDominantRateIn []string // nil = no requirement; percentages as decimal text, e.g. "80"
}
type PausalDanBand struct {
	Band     int // 1-3
	Monthly  money.Money
	Ceilings []PausalDanCeiling
}
type PausalDanEligibility struct{ MaxIncome, MaxOtherIncome money.Money }
type MinAdvances struct{ Social, Health money.Money }
type PublicHolidays struct {
	Fixed   []string            // MM-DD
	Movable map[string][]string // "2026" -> MM-DD list
}

func VatRegistrationThresholds(src Source, at dates.LegalDate) (RegistrationThresholds, error) // vat.registration_thresholds
func PausalniDanBands(src Source, at dates.LegalDate) ([]PausalDanBand, error)                 // pausalni_dan.bands
func PausalniDanEligibility(src Source, at dates.LegalDate) (PausalDanEligibility, error)      // pausalni_dan.eligibility
func PausalniVydajeCaps(src Source, at dates.LegalDate) (map[string]money.Money, error)        // pausalni_vydaje.rates_caps
func InsuranceMinAdvances(src Source, at dates.LegalDate) (MinAdvances, error)                 // insurance.min_advances
func CzPublicHolidays(src Source, at dates.LegalDate) (PublicHolidays, error)                  // calendar.cz_public_holidays
func DeadlineGenerators(src Source, at dates.LegalDate) ([]json.RawMessage, error)             // deadlines.generators
```

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/czrules/czrules.go` | create | the API above |
| `backend/internal/czrules/czrules_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/czrules/czrules_test.go` exactly as below (do not edit it afterwards):

```go
package czrules

import (
	"encoding/json"
	"errors"
	"reflect"
	"testing"

	"github.com/jsfpechar-ops/shoebox/backend/internal/dates"
	"github.com/jsfpechar-ops/shoebox/backend/internal/money"
	"github.com/jsfpechar-ops/shoebox/backend/internal/rules"
)

func snapshot(t *testing.T) Source {
	t.Helper()
	set, err := rules.Load("../../../testdata/rules-snapshot-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	return set
}

var oct2026 = dates.MustParse("2026-10-25")

func strs(ms ...money.Money) []string {
	out := make([]string, len(ms))
	for i, m := range ms {
		out[i] = m.String()
	}
	return out
}

func TestSnapshotValues2026(t *testing.T) {
	src := snapshot(t)

	th, err := VatRegistrationThresholds(src, oct2026)
	if err != nil || !reflect.DeepEqual(strs(th.CalendarYear, th.Immediate), []string{"2000000", "2536500"}) {
		t.Fatalf("thresholds = %v, %v", strs(th.CalendarYear, th.Immediate), err)
	}

	bands, err := PausalniDanBands(src, oct2026)
	if err != nil || len(bands) != 3 {
		t.Fatalf("bands = %d, %v", len(bands), err)
	}
	b1 := bands[0]
	if b1.Band != 1 || b1.Monthly.String() != "9162" || len(b1.Ceilings) != 3 {
		t.Fatalf("band 1 = %d %s %d", b1.Band, b1.Monthly.String(), len(b1.Ceilings))
	}
	if b1.Ceilings[0].RequiresDominantRateIn != nil || b1.Ceilings[0].MaxIncome.String() != "1000000" {
		t.Fatal("band 1 ceiling 1 wrong")
	}
	if !reflect.DeepEqual(b1.Ceilings[1].RequiresDominantRateIn, []string{"80", "60"}) || b1.Ceilings[1].MaxIncome.String() != "1500000" {
		t.Fatal("band 1 ceiling 2 wrong")
	}
	if !reflect.DeepEqual(b1.Ceilings[2].RequiresDominantRateIn, []string{"80"}) || b1.Ceilings[2].MaxIncome.String() != "2000000" {
		t.Fatal("band 1 ceiling 3 wrong")
	}
	if bands[1].Band != 2 || bands[1].Monthly.String() != "16745" || bands[2].Band != 3 || bands[2].Monthly.String() != "27139" {
		t.Fatal("bands 2 and 3 wrong")
	}

	el, err := PausalniDanEligibility(src, oct2026)
	if err != nil || !reflect.DeepEqual(strs(el.MaxIncome, el.MaxOtherIncome), []string{"2000000", "50000"}) {
		t.Fatalf("eligibility = %v, %v", strs(el.MaxIncome, el.MaxOtherIncome), err)
	}

	caps, err := PausalniVydajeCaps(src, oct2026)
	if err != nil || len(caps) != 4 {
		t.Fatalf("caps = %v, %v", caps, err)
	}
	for k, want := range map[string]string{"80": "1600000", "60": "1200000", "40": "800000", "30": "600000"} {
		if caps[k].String() != want {
			t.Errorf("cap %s = %s, want %s", k, caps[k].String(), want)
		}
	}

	adv, err := InsuranceMinAdvances(src, oct2026)
	if err != nil || !reflect.DeepEqual(strs(adv.Social, adv.Health), []string{"5005", "3306"}) {
		t.Fatalf("min advances = %v, %v", strs(adv.Social, adv.Health), err)
	}

	hol, err := CzPublicHolidays(src, oct2026)
	if err != nil || len(hol.Fixed) != 11 || hol.Fixed[0] != "01-01" || hol.Fixed[10] != "12-26" {
		t.Fatalf("fixed holidays = %v, %v", hol.Fixed, err)
	}
	if !reflect.DeepEqual(hol.Movable["2026"], []string{"04-03", "04-06"}) || len(hol.Movable) != 6 {
		t.Fatalf("movable holidays = %v", hol.Movable)
	}
	if _, ok := hol.Movable["2031"]; ok {
		t.Fatal("2031 must be missing")
	}

	gens, err := DeadlineGenerators(src, oct2026)
	if err != nil || len(gens) != 6 {
		t.Fatalf("generators = %d, %v", len(gens), err)
	}
}

func TestSnapshotHasNoRulesBefore2025(t *testing.T) {
	src := snapshot(t)
	at := dates.MustParse("2024-06-01")
	errs := []error{}
	_, err := VatRegistrationThresholds(src, at)
	errs = append(errs, err)
	_, err = PausalniDanBands(src, at)
	errs = append(errs, err)
	_, err = PausalniDanEligibility(src, at)
	errs = append(errs, err)
	_, err = PausalniVydajeCaps(src, at)
	errs = append(errs, err)
	_, err = InsuranceMinAdvances(src, at)
	errs = append(errs, err)
	_, err = CzPublicHolidays(src, at)
	errs = append(errs, err)
	_, err = DeadlineGenerators(src, at)
	errs = append(errs, err)
	for i, e := range errs {
		if e == nil {
			t.Errorf("accessor %d returned no error for 2024", i)
		}
	}
}

type fakeSource map[string]string

func (f fakeSource) At(key, date string) (json.RawMessage, error) {
	v, ok := f[key]
	if !ok {
		return nil, errors.New("no rule " + key)
	}
	return json.RawMessage(v), nil
}

func TestBadShapesAreRejected(t *testing.T) {
	bad := []fakeSource{
		{"vat.registration_thresholds": `{"calendar_year":2000000}`},
		{"vat.registration_thresholds": `{"calendar_year":2000000,"immediate":2536500,"extra":1}`},
		{"vat.registration_thresholds": `{"calendar_year":2000000.5,"immediate":2536500}`},
		{"vat.registration_thresholds": `{"calendar_year":-1,"immediate":2536500}`},
		{"vat.registration_thresholds": `{"calendar_year":2e6,"immediate":2536500}`},
		{"vat.registration_thresholds": `{"calendar_year":"2000000","immediate":2536500}`},
	}
	for i, src := range bad {
		if _, err := VatRegistrationThresholds(src, oct2026); err == nil {
			t.Errorf("case %d: no error", i)
		}
	}
	if _, err := VatRegistrationThresholds(bad[2], oct2026); !errors.Is(err, ErrBadValue) {
		t.Errorf("fraction: err %v is not ErrBadValue", err)
	}
	if _, err := PausalniVydajeCaps(fakeSource{"pausalni_vydaje.rates_caps": `{"50":100}`}, oct2026); !errors.Is(err, ErrBadValue) {
		t.Errorf("cap key 50: err %v", err)
	}
	if _, err := PausalniDanBands(fakeSource{"pausalni_dan.bands": `[]`}, oct2026); !errors.Is(err, ErrBadValue) {
		t.Errorf("empty bands: err %v", err)
	}
	if _, err := PausalniDanBands(fakeSource{"pausalni_dan.bands": `[{"band":4,"monthly":1,"ceilings":[{"max_income":1}]}]`}, oct2026); !errors.Is(err, ErrBadValue) {
		t.Errorf("band 4: err %v", err)
	}
	if _, err := CzPublicHolidays(fakeSource{"calendar.cz_public_holidays": `{"fixed":["13-01"],"movable":{}}`}, oct2026); !errors.Is(err, ErrBadValue) {
		t.Errorf("month 13: err %v", err)
	}
	if _, err := InsuranceMinAdvances(fakeSource{}, oct2026); err == nil {
		t.Error("missing rule: no error")
	}
}

func TestPercentagesStayText(t *testing.T) {
	src := fakeSource{"pausalni_dan.bands": `[{"band":1,"monthly":1,"ceilings":[{"max_income":5,"requires_dominant_rate_in":[80,29.5]}]}]`}
	bands, err := PausalniDanBands(src, oct2026)
	if err != nil || !reflect.DeepEqual(bands[0].Ceilings[0].RequiresDominantRateIn, []string{"80", "29.5"}) {
		t.Fatalf("bands = %+v, %v", bands, err)
	}
}
```

2. Create `backend/internal/czrules/czrules.go` until the test passes. Package comment: `// Package czrules decodes the rule values domain code reads into typed Go values. Amounts are money.Money, never floats (ADR-007); the values themselves live only in the rule tables (hard rule 1).` Command: `cd backend && go test ./internal/czrules/... 2>&1 | tail -30` → ok.

3. Run §6.

## 5. Do not touch

`backend/internal/rules/`, `backend/internal/money/`, `backend/internal/dates/`, `testdata/` (read only), `packages/`. No dependency. Hard rule 1: no number from the law in `czrules.go` (the only literals allowed there are the four cap keys `"80" "60" "40" "30"`, band bounds 1 and 3, and the regexps).

## 6. Commands

- `cd backend && go test ./internal/czrules/... -v 2>&1 | tail -30` → 4 PASS
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok` (nofloat included)

## 7. Acceptance

- [ ] all 4 tests pass unchanged
- [ ] `grep -nE '2000000|2536500|9162|5005|3306' backend/internal/czrules/czrules.go` → no match
- [ ] no `float` in the package; go.mod unchanged

## 8. Stop and ask

Stop, and write the report, if:

- the `rules.Load` / `At` signatures differ from §2, or `testdata/rules-snapshot-v1.json` is missing (0103 not merged);
- a snapshot value differs from §2 (the rule data changed: report it, do not change the test);
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a dependency seems needed.

## 9. Report

Write `docs/tasks/0114-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations (for example the real name of the CZK constant), questions.

## Risk list (for the reviewer)

`backend/internal/czrules/czrules.go` (tax limits and insurance amounts enter Go here): check every decoder is strict and no amount passes through a float.

## Owner steps

None.
