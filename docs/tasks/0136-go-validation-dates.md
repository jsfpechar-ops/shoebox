# 0136: Go date sanity checks (issue, DUZP, due date)

Status: todo
Ticket: GO-05 | Depends on: 0135 | Base commit: 0c9c758 | Branch: task/0136-go-validation-dates | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the three date checks to Go: an issue date or DUZP in the future fails, a due date before the issue date fails, a malformed date fails. DUZP decides the VAT period, so a future or invalid DUZP must never pass.

## 2. Context

- Package `backend/internal/validation` from 0135 (types, `result(...)`, harness `loadVectors`, `decodeInput`, `assertSameResults`). Standard library only, no float.
- A "legal date" is strict `YYYY-MM-DD`, proleptic Gregorian, year ≥ 1. The TypeScript (from `packages/domain/src/dates/index.ts`, pasted):

```ts
const ISO_DATE = /^(\d{4})-(\d{2})-(\d{2})$/;
function isLeapYear(y) { return (y % 4 === 0 && y % 100 !== 0) || y % 400 === 0; }
function daysInMonth(y, m) { if (m === 2) return isLeapYear(y) ? 29 : 28; return [4, 6, 9, 11].includes(m) ? 30 : 31; }
export function isLegalDate(v) { /* regex, then */ return year >= 1 && month >= 1 && month <= 12 && day >= 1 && day <= daysInMonth(year, month); }
export function compareLegalDates(a, b) { if (a === b) return 0; return a < b ? -1 : 1; }   // string order
```

  The domain `dates` package is not ported yet; keep a private copy in this package (`isLegalDate`), replaced when the domain dates port lands. Do **not** use `time.Parse` (it accepts other shapes and year 0 handling differs).
- The check (from `checks.ts`, pasted):

```ts
const DATE_FIELDS = [['date_issue', 'issue_date'], ['date_duzp', 'duzp'], ['date_due', 'due_date']];
function checkDates(input, today) {
  const results = [];
  const issue = input.dates.issue_date;
  for (const [id, field] of DATE_FIELDS) {
    const value = input.dates[field];
    if (value === null) continue;
    if (!isLegalDate(value)) { results.push({ id, severity: 'fail', key: 'proto.check.date.fail_invalid', params: { field: id } }); continue; }
    if (id !== 'date_due' && compareLegalDates(value, today) > 0) {
      results.push({ id, severity: 'fail', key: 'proto.check.date.fail_future', params: { field: id, date: value, today } }); continue; }
    if (id === 'date_due' && issue !== null && isLegalDate(issue) && compareLegalDates(value, issue) < 0) {
      results.push({ id, severity: 'fail', key: 'proto.check.date.fail_due', params: { field: id, due: value, issue } }); continue; }
    results.push({ id, severity: 'pass', key: 'proto.check.date.pass', params: { field: id, date: value } });
  }
  return results;
}
```

  Note: `params.field` is the check ID string (`"date_issue"`), not a label. The document class does not skip date checks.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/dates.go | create | `isLegalDate`, `checkDates` |
| backend/internal/validation/dates_test.go | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `dates_test.go` with exactly:

```go
package validation

import "testing"

func TestIsLegalDate(t *testing.T) {
	cases := map[string]bool{
		"2026-10-19": true, "2000-02-29": true, "2028-02-29": true, "0001-01-01": true,
		"2026-02-29": false, "2100-02-29": false, "2026-04-31": false, "2026-13-01": false,
		"2026-00-10": false, "0000-01-01": false, "2026-1-01": false, "26-10-01": false,
		"2026-10-01T00:00": false, "": false, " 2026-10-01": false, "2026-10-01\n": false,
		"２０２６-10-01": false, "2026/10/01": false, "2026-10-32": false, "9999-12-31": true,
	}
	for in, want := range cases {
		if got := isLegalDate(in); got != want {
			t.Errorf("isLegalDate(%q) = %v, want %v", in, got, want)
		}
	}
}

func TestDateChecksMatchTypeScript(t *testing.T) {
	v := loadVectors(t)
	n := 0
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		assertSameResults(t, c.Name, checkDates(in, c.Today), c.Results, CheckDateIssue, CheckDateDuzp, CheckDateDue)
		if c.Family == "dates" {
			n++
		}
	}
	if n < 30 {
		t.Fatalf("only %d date cases", n)
	}
}
```

   Run `cd backend && go test ./internal/validation/ -run Date 2>&1 | tail -30` → does not compile yet. Expected.
2. Create `dates.go`: `func isLegalDate(v string) bool` (length 10, bytes 4 and 7 are `-`, the other eight are ASCII digits, integer year/month/day via manual digit math or `strconv.Atoi` on the ASCII slices, then the range rules above) and `func checkDates(in Input, today string) []Result` mirroring the TypeScript, comparing dates with Go string comparison. Return a non-nil empty slice when nothing applies. Implement until both tests pass; do not edit the test file.
3. Run §6.

## 5. Do not touch

`types.go`, `harness_test.go`, the 0135 files, `testdata/`, everything outside §3.

## 6. Commands

- `cd backend && go test ./internal/validation/... 2>&1 | tail -30` → ok
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok

## 7. Acceptance

- [ ] Every vector case's date results match TypeScript; ≥ 30 date-family cases
- [ ] No `time` package import in `dates.go`

## 8. Stop and ask

Stop if: a vector mismatch remains after two attempts (report Go vs TS); a 0135 file would need a change; 25 tool calls.

## 9. Report

`docs/tasks/0136-report.md`, 600 tokens max: files changed, command tails, §7 ticked.

## Risk list

`backend/internal/validation/dates.go` (DUZP decides the VAT period).

## Owner steps

None.
