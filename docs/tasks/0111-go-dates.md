# 0111: Go legal dates and the Europe/Prague clock

Status: todo
Ticket: GO-DOM-02 | Depends on: 0100, 0110 | Base commit: 0c9c758 | Branch: task/0111-go-dates | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `Clock`, `LegalDate` and "today in Prague" to Go so that every vector in `testdata/dates-vectors-v1.json` passes. Every Go deadline, VAT period and year-to-date total builds on these two packages.

## 2. Context

- TypeScript source (read only): `packages/domain/src/clock/index.ts`, `packages/domain/src/dates/index.ts`. Rules that carry over:
  - A legal date is a calendar date with no time zone, strict `YYYY-MM-DD`, years 0001-9999, proleptic Gregorian (ADR-007).
  - "Today" is always the calendar date in **Europe/Prague** at the clock's instant.
  - Domain code never reads the wall clock; callers pass a `Clock` (0112 adds the ban test).
  - The TS error message is `Not a legal date (YYYY-MM-DD): <value>`; keep it word for word.
- Stdlib only. Embed the zone database with `import _ "time/tzdata"` in `prague.go` so the result does not depend on the server's `/usr/share/zoneinfo`. Load the zone once in a package-level var (`time.LoadLocation(LegalTimeZone)`; panic in `init` if it fails, it cannot with tzdata embedded).
- Algorithm for `AddDays` and `Weekday`: the TS `toEpochDay` / `fromEpochDay` (H. Hinnant). Check the range on the **epoch day** before converting back: valid epoch days are `-719162` (0001-01-01) to `2932896` (9999-12-31); outside that return `ErrOutOfRange`. Inside that range all divisions are on non-negative numbers, so Go's `/` is safe. `Weekday`: 1970-01-01 is a Thursday, so `time.Weekday(((epochDay%7)+7+4)%7)`.
- Go regexp `$` matches only at the end of the text (no newline allowance), the same as the JS regex, so `"2026-10-19\n"` is invalid in both.

### Exact API

```go
// package clock (backend/internal/clock/clock.go)
type Clock interface{ Now() time.Time }
var ErrInvalidInstant = errors.New("clock: not a valid instant")
func Fixed(t time.Time) Clock
func FixedISO(s string) (Clock, error) // time.RFC3339Nano; on failure return an error wrapping ErrInvalidInstant
func System() Clock                    // the only time.Now() reader for domain code; used by cmd/ packages only

// package dates (backend/internal/dates)
const LegalTimeZone = "Europe/Prague"
var ErrInvalidLegalDate = errors.New("invalid legal date")
var ErrOutOfRange = errors.New("legal date outside years 0001-9999")
type LegalDate struct{ v string } // unexported field; the zero value means "no date"
func Parse(s string) (LegalDate, error) // the error type is described below the block
func MustParse(s string) LegalDate      // panics; tests and fixed constants only
func IsLegalDate(s string) bool
func New(year, month, day int) (LegalDate, error) // ErrInvalidLegalDate if not a real date in 0001-9999
func DaysInMonth(year, month int) int
func (d LegalDate) String() string // "YYYY-MM-DD"; "" for the zero value
func (d LegalDate) IsZero() bool
func (d LegalDate) Year() int
func (d LegalDate) Month() int // 1-12
func (d LegalDate) Day() int
func (d LegalDate) Compare(o LegalDate) int // -1, 0, 1
func (d LegalDate) AddDays(n int) (LegalDate, error)
func (d LegalDate) Weekday() time.Weekday
func (d LegalDate) MarshalJSON() ([]byte, error)  // a JSON string; the zero value marshals as null
func (d *LegalDate) UnmarshalJSON(b []byte) error // null -> zero value; a string -> Parse; anything else -> error
func PragueDateOf(t time.Time) LegalDate
func PragueToday(c clock.Clock) LegalDate
```

`Parse` error: the message must be exactly `Not a legal date (YYYY-MM-DD): <value>` and `errors.Is(err, ErrInvalidLegalDate)` must hold. Use a small unexported type: `type invalidDateError struct{ value string }` with `Error()` returning that message and `Is(target error) bool { return target == ErrInvalidLegalDate }`.

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/clock/clock.go` | create | `Clock`, `Fixed`, `FixedISO`, `System` |
| `backend/internal/clock/clock_test.go` | create | full text in step 1 |
| `backend/internal/dates/dates.go` | create | `LegalDate`, parse, arithmetic, JSON |
| `backend/internal/dates/prague.go` | create | zone load, `PragueDateOf`, `PragueToday` |
| `backend/internal/dates/dates_test.go` | create | full text in step 2 |
| `backend/internal/dates/vectors_test.go` | create | full text in step 3 |

No other file may change.

## 4. Steps

1. Create `backend/internal/clock/clock_test.go` exactly as below, then write `clock.go` until it passes. Command: `cd backend && go test ./internal/clock/... 2>&1 | tail -30` → ok.

```go
package clock

import (
	"errors"
	"testing"
	"time"
)

func TestFixedReturnsItsInstant(t *testing.T) {
	at := time.UnixMilli(1792362600000).UTC()
	if !Fixed(at).Now().Equal(at) {
		t.Fatal("Fixed did not return its instant")
	}
	c, err := FixedISO("2026-10-18T22:30:00Z")
	if err != nil || c.Now().UnixMilli() != 1792362600000 {
		t.Fatalf("FixedISO = %v, %v", c, err)
	}
	c, err = FixedISO("2026-10-19T00:30:00+02:00")
	if err != nil || c.Now().UnixMilli() != 1792362600000 {
		t.Fatalf("FixedISO with offset = %v, %v", c, err)
	}
}

func TestFixedISORejectsBadInstants(t *testing.T) {
	// "2026-10-18" has no time and no offset: Go is stricter than JS Date.parse here, on purpose.
	for _, s := range []string{"not a date", "", "2026-10-18", "2026-10-18T22:30:00"} {
		if _, err := FixedISO(s); !errors.Is(err, ErrInvalidInstant) {
			t.Errorf("FixedISO(%q) err = %v", s, err)
		}
	}
}

func TestSystemClockMoves(t *testing.T) {
	if System().Now().IsZero() {
		t.Fatal("System clock returned the zero time")
	}
}
```

2. Create `backend/internal/dates/dates_test.go` exactly as below. Write `dates.go` and `prague.go` until it passes. Command: `cd backend && go test ./internal/dates/... 2>&1 | tail -30` → ok.

```go
package dates

import (
	"encoding/json"
	"errors"
	"testing"
	"time"

	"github.com/jsfpechar-ops/shoebox/backend/internal/clock"
)

func TestParseAcceptsRealDates(t *testing.T) {
	for _, s := range []string{"2026-10-19", "2024-02-29", "2000-02-29", "0001-01-01", "9999-12-31"} {
		d, err := Parse(s)
		if err != nil || d.String() != s || !IsLegalDate(s) {
			t.Errorf("Parse(%q) = %q, %v", s, d.String(), err)
		}
	}
}

func TestParseRejects(t *testing.T) {
	bad := []string{"2026-02-29", "1900-02-29", "2026-04-31", "2026-13-01", "2026-00-10", "2026-10-00",
		"0000-01-01", "2026-1-01", "2026-10-19T00:00", " 2026-10-19", "19.10.2026", "", "2026-10-19\n"}
	for _, s := range bad {
		if IsLegalDate(s) {
			t.Errorf("IsLegalDate(%q) = true", s)
		}
		if _, err := Parse(s); !errors.Is(err, ErrInvalidLegalDate) {
			t.Errorf("Parse(%q) err = %v", s, err)
		}
	}
}

func TestParseErrorNamesTheValue(t *testing.T) {
	_, err := Parse("2026-02-30")
	if err == nil || err.Error() != "Not a legal date (YYYY-MM-DD): 2026-02-30" {
		t.Fatalf("err = %v", err)
	}
}

func TestNewPartsAndDaysInMonth(t *testing.T) {
	d, err := New(2026, 2, 28)
	if err != nil || d.String() != "2026-02-28" || d.Year() != 2026 || d.Month() != 2 || d.Day() != 28 {
		t.Fatalf("New(2026,2,28) = %q, %v", d.String(), err)
	}
	if one, _ := New(1, 1, 1); one.String() != "0001-01-01" {
		t.Fatalf("New(1,1,1) = %q", one.String())
	}
	for _, c := range [][3]int{{2026, 2, 29}, {10000, 1, 1}, {0, 1, 1}, {2026, 13, 1}, {2026, 4, 31}} {
		if _, err := New(c[0], c[1], c[2]); !errors.Is(err, ErrInvalidLegalDate) {
			t.Errorf("New(%v) err = %v", c, err)
		}
	}
	cases := [][3]int{{2024, 2, 29}, {2026, 2, 28}, {2100, 2, 28}, {2000, 2, 29}, {2026, 4, 30}, {2026, 12, 31}}
	for _, c := range cases {
		if got := DaysInMonth(c[0], c[1]); got != c[2] {
			t.Errorf("DaysInMonth(%d,%d) = %d, want %d", c[0], c[1], got, c[2])
		}
	}
}

func TestZeroValue(t *testing.T) {
	var d LegalDate
	if !d.IsZero() || d.String() != "" {
		t.Fatal("zero LegalDate must be IsZero with an empty String")
	}
	if MustParse("2026-10-19").IsZero() {
		t.Fatal("a parsed date is not zero")
	}
}

func TestCompare(t *testing.T) {
	a, b := MustParse("2026-10-18"), MustParse("2026-10-19")
	if a.Compare(b) != -1 || b.Compare(a) != 1 || a.Compare(MustParse("2026-10-18")) != 0 {
		t.Fatal("Compare order wrong")
	}
	if MustParse("2027-01-01").Compare(MustParse("2026-12-31")) != 1 {
		t.Fatal("year boundary order wrong")
	}
}

func TestAddDaysOutOfRange(t *testing.T) {
	if _, err := MustParse("9999-12-31").AddDays(1); !errors.Is(err, ErrOutOfRange) {
		t.Errorf("9999-12-31 +1 err = %v", err)
	}
	if _, err := MustParse("0001-01-01").AddDays(-1); !errors.Is(err, ErrOutOfRange) {
		t.Errorf("0001-01-01 -1 err = %v", err)
	}
	if got, err := MustParse("1970-01-01").AddDays(20744); err != nil || got.String() != "2026-10-18" {
		t.Errorf("1970-01-01 +20744 = %q, %v", got.String(), err)
	}
}

func TestAddDaysAgreesWithTimeForEveryDay(t *testing.T) {
	d := MustParse("2023-01-01")
	start := time.Date(2023, 1, 1, 0, 0, 0, 0, time.UTC)
	for i := 1; i <= 6*366; i++ {
		var err error
		if d, err = d.AddDays(1); err != nil {
			t.Fatal(err)
		}
		if want := start.AddDate(0, 0, i).Format("2006-01-02"); d.String() != want {
			t.Fatalf("day %d: %s, want %s", i, d.String(), want)
		}
	}
}

func TestWeekdayAgreesWithTime(t *testing.T) {
	d := MustParse("1999-12-25")
	for i := 0; i < 3000; i++ {
		want := time.Date(d.Year(), time.Month(d.Month()), d.Day(), 0, 0, 0, 0, time.UTC).Weekday()
		if d.Weekday() != want {
			t.Fatalf("%s: weekday %v, want %v", d.String(), d.Weekday(), want)
		}
		d, _ = d.AddDays(1)
	}
	if MustParse("0001-01-01").Weekday() != time.Monday || MustParse("2026-10-31").Weekday() != time.Saturday {
		t.Fatal("weekday of a fixed date wrong")
	}
}

func TestJSON(t *testing.T) {
	type row struct {
		A LegalDate  `json:"a"`
		B *LegalDate `json:"b"`
	}
	var r row
	if err := json.Unmarshal([]byte(`{"a":"2026-10-19","b":null}`), &r); err != nil || r.A.String() != "2026-10-19" || r.B != nil {
		t.Fatalf("unmarshal = %+v, %v", r, err)
	}
	if err := json.Unmarshal([]byte(`{"a":"2026-02-30"}`), &r); !errors.Is(err, ErrInvalidLegalDate) {
		t.Fatalf("invalid date err = %v", err)
	}
	if err := json.Unmarshal([]byte(`{"a":20261019}`), &r); err == nil {
		t.Fatal("a JSON number must not unmarshal into a LegalDate")
	}
	out, err := json.Marshal(row{A: MustParse("2026-10-19")})
	if err != nil || string(out) != `{"a":"2026-10-19","b":null}` {
		t.Fatalf("marshal = %s, %v", out, err)
	}
	out, err = json.Marshal(row{})
	if err != nil || string(out) != `{"a":null,"b":null}` {
		t.Fatalf("marshal zero = %s, %v", out, err)
	}
}

func TestPragueDate(t *testing.T) {
	if LegalTimeZone != "Europe/Prague" {
		t.Fatal("legal time zone must be Europe/Prague")
	}
	cases := []struct{ at, want string }{
		{"2026-10-18T22:30:00Z", "2026-10-19"}, {"2026-10-18T21:59:59Z", "2026-10-18"},
		{"2026-01-15T22:59:59Z", "2026-01-15"}, {"2026-01-15T23:00:00Z", "2026-01-16"},
		{"2026-03-28T22:59:59Z", "2026-03-28"}, {"2026-03-28T23:00:00Z", "2026-03-29"},
		{"2026-03-29T21:59:59Z", "2026-03-29"}, {"2026-03-29T22:00:00Z", "2026-03-30"},
		{"2026-10-24T21:59:59Z", "2026-10-24"}, {"2026-10-24T22:00:00Z", "2026-10-25"},
		{"2026-10-25T22:59:59Z", "2026-10-25"}, {"2026-10-25T23:00:00Z", "2026-10-26"},
		{"2026-12-31T22:59:59Z", "2026-12-31"}, {"2026-12-31T23:00:00Z", "2027-01-01"},
	}
	elsewhere := time.FixedZone("UTC-5", -5*3600)
	for _, c := range cases {
		at, err := time.Parse(time.RFC3339, c.at)
		if err != nil {
			t.Fatal(err)
		}
		if got := PragueDateOf(at).String(); got != c.want {
			t.Errorf("PragueDateOf(%s) = %s, want %s", c.at, got, c.want)
		}
		if got := PragueDateOf(at.In(elsewhere)).String(); got != c.want {
			t.Errorf("PragueDateOf(%s in UTC-5) = %s, want %s", c.at, got, c.want)
		}
		ck, err := clock.FixedISO(c.at)
		if err != nil {
			t.Fatal(err)
		}
		if got := PragueToday(ck).String(); got != c.want {
			t.Errorf("PragueToday(%s) = %s, want %s", c.at, got, c.want)
		}
	}
}
```

3. Create `backend/internal/dates/vectors_test.go` exactly as below. Command: `cd backend && go test ./internal/dates/... -v -run Vectors 2>&1 | tail -30` → 4 PASS lines and the `vectors:` log lines.

```go
package dates

import (
	"encoding/json"
	"errors"
	"os"
	"testing"
	"time"
)

type datesVectors struct {
	Version int `json:"version"`
	Parse   []struct {
		Input string `json:"input"`
		Valid bool   `json:"valid"`
	} `json:"parse"`
	AddDays []struct {
		Date   string `json:"date"`
		Days   int    `json:"days"`
		Result string `json:"result"`
		Error  string `json:"error"`
	} `json:"addDays"`
	Compare []struct {
		A      string `json:"a"`
		B      string `json:"b"`
		Result int    `json:"result"`
	} `json:"compare"`
	Prague [][2]json.RawMessage `json:"prague"`
}

func loadDatesVectors(t *testing.T) datesVectors {
	t.Helper()
	raw, err := os.ReadFile("../../../testdata/dates-vectors-v1.json")
	if err != nil {
		t.Fatal(err)
	}
	var v datesVectors
	if err := json.Unmarshal(raw, &v); err != nil {
		t.Fatal(err)
	}
	if v.Version != 1 {
		t.Fatalf("version %d, want 1", v.Version)
	}
	return v
}

func TestParseVectors(t *testing.T) {
	v := loadDatesVectors(t)
	for i, c := range v.Parse {
		d, err := Parse(c.Input)
		if IsLegalDate(c.Input) != c.Valid || (err == nil) != c.Valid {
			t.Errorf("parse[%d] %q: valid=%v err=%v, want valid=%v", i, c.Input, IsLegalDate(c.Input), err, c.Valid)
			continue
		}
		if c.Valid && d.String() != c.Input {
			t.Errorf("parse[%d] %q: String()=%q", i, c.Input, d.String())
		}
		if !c.Valid && !errors.Is(err, ErrInvalidLegalDate) {
			t.Errorf("parse[%d] %q: err %v is not ErrInvalidLegalDate", i, c.Input, err)
		}
	}
	t.Logf("vectors: parse %d", len(v.Parse))
}

func TestAddDaysVectors(t *testing.T) {
	v := loadDatesVectors(t)
	for i, c := range v.AddDays {
		got, err := MustParse(c.Date).AddDays(c.Days)
		if c.Error != "" {
			if !errors.Is(err, ErrOutOfRange) {
				t.Errorf("addDays[%d] %s %+d: err %v, want ErrOutOfRange", i, c.Date, c.Days, err)
			}
			continue
		}
		if err != nil || got.String() != c.Result {
			t.Errorf("addDays[%d] %s %+d = %q, %v; want %s", i, c.Date, c.Days, got.String(), err, c.Result)
		}
	}
	t.Logf("vectors: addDays %d", len(v.AddDays))
}

func TestCompareVectors(t *testing.T) {
	v := loadDatesVectors(t)
	for i, c := range v.Compare {
		if got := MustParse(c.A).Compare(MustParse(c.B)); got != c.Result {
			t.Errorf("compare[%d] %s %s = %d, want %d", i, c.A, c.B, got, c.Result)
		}
	}
	t.Logf("vectors: compare %d", len(v.Compare))
}

func TestPragueVectors(t *testing.T) {
	v := loadDatesVectors(t)
	for i, pair := range v.Prague {
		var ms int64
		var want string
		if err := json.Unmarshal(pair[0], &ms); err != nil {
			t.Fatal(err)
		}
		if err := json.Unmarshal(pair[1], &want); err != nil {
			t.Fatal(err)
		}
		if got := PragueDateOf(time.UnixMilli(ms)).String(); got != want {
			t.Errorf("prague[%d] %d = %s, want %s", i, ms, got, want)
		}
	}
	t.Logf("vectors: prague %d", len(v.Prague))
}
```

4. Run §6.

## 5. Do not touch

`packages/`, `apps/`, `testdata/` (read only), `backend/internal/nofloat/`, `backend/go.mod` (no dependency: stdlib only, rule 7). Hard rule 1: no `float32`/`float64` (the nofloat test checks it).

## 6. Commands

- `cd backend && go test ./internal/clock/... ./internal/dates/... 2>&1 | tail -30` → two `ok` lines
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok` (nofloat included)

## 7. Acceptance

- [ ] 100 % of the four vector groups pass; the `vectors:` counts are in the report
- [ ] `dates_test.go` and `clock_test.go` pass unchanged
- [ ] `grep -rn 'time.Now' backend/internal/dates` → no match; `time.Now` appears only in `backend/internal/clock/clock.go`
- [ ] go vet clean, nofloat passes, go.mod unchanged

## 8. Stop and ask

Stop, and write the report, if:

- `testdata/dates-vectors-v1.json` does not exist (0110 not merged);
- a vector fails after two attempts: write the vector index, input, Go output and TS output in the report; do not change the vector file;
- a Prague vector disagrees for a year before 1997 or after 2037 only (a zone-database difference): report the years, do not work around it;
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a dependency seems needed; you need push to `main`, merge, secrets or deploy.

## 9. Report

Write `docs/tasks/0111-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, the `vectors:` counts, and the Go version used.

## Risk list (for the reviewer)

`backend/internal/dates/dates.go` and `prague.go` (every deadline and tax period depends on them): read every line of the epoch-day math and the zone load.

## Owner steps

None.
