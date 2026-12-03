# 0137: Go VAT math gate (VAT per rate, VAT sum against the total)

Status: todo
Ticket: GO-05 | Depends on: 0131, 0133, 0135 | Base commit: 0c9c758 | Branch: task/0137-go-validation-vat | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the math gate to Go: each VAT recap line is checked against `round2(base × rate / 100)` with the rate allowed on the issue date, and bases plus VAT are checked against the printed total. A wrong port lets a wrong VAT amount reach `ready` and then a VAT return (hard rules 1 and 2), so the Go output must equal TypeScript on every vector.

## 2. Context

- Package `backend/internal/validation` (0135): `Input`, `Result`, `result(...)`, `docCurrency`, `parseMoney`, harness (`loadVectors`, `loadRules`, `decodeInput`, `assertSameResults`).
- Money API (0102 + 0131): `money.Parse(text, cur)`, `money.Zero(cur)`, `(Money) Add/Sub(o) (Money, error)`, `IsZero`, `Fixed2() string`, `money.VatForRate(base Money, ratePct string) (Money, error)`, `money.RoundingLineAllowedWithin(diff, tol Money) (bool, error)`, `money.CZK`.
- Rules (0103): `(*rules.Set).At(key, date string) (json.RawMessage, error)`. Key `vat.rates`, value `{ "standard": 21, "reduced": 12 }`; the numbers may be JSON numbers or decimal strings depending on 0103's snapshot, so accept both (see `rateLiteral` below). Rates are never typed into Go code (hard rule 1): `"0"` is the only literal, as in TypeScript.
- TypeScript being ported (from `packages/validation/src/proto-checks/checks.ts`, verbatim):

```ts
function allowedRates(input: ProtoCheckInput, today: LegalDate): { rates: string[]; date: string } {
  const issue = input.dates.issue_date;
  const date = issue !== null && isLegalDate(issue) ? issue : today;
  try {
    const rates = createCzRules().at(date).get('vat.rates');
    return { rates: ['0', String(rates.reduced), String(rates.standard)], date };
  } catch {
    const rates = createCzRules().at(today).get('vat.rates');
    return { rates: ['0', String(rates.reduced), String(rates.standard)], date: today };
  }
}

function rateKey(rate: string): string {
  return Money.parse(rate, CZK).toFixed2();
}

function checkVat(input: ProtoCheckInput, currency: string, today: LegalDate): ProtoCheckResult[] {
  const results: ProtoCheckResult[] = [];
  if (input.vat_recap.length === 0) return results;
  const allowed = allowedRates(input, today);
  const allowedKeys = allowed.rates.map(rateKey);
  const tolerance = Money.parse('0.01', currency);
  let sum: Money | null = Money.zero(currency);
  for (const line of input.vat_recap) {
    const base = parseMoney(line.base, currency);
    const vat = parseMoney(line.vat, currency);
    const rateValid = /^\d+(\.\d+)?$/.test(line.rate_pct);
    if (base === null || vat === null || !rateValid) {
      results.push({ id: 'vat_rate_math', severity: 'fail', key: 'proto.check.vat_rate_math.invalid', params: { rate: line.rate_pct } });
      sum = null;
      continue;
    }
    if (sum !== null) sum = sum.add(base).add(vat);
    if (!allowedKeys.includes(rateKey(line.rate_pct))) {
      results.push({ id: 'vat_rate_math', severity: 'warn', key: 'proto.check.vat_rate_math.unknown_rate', params: { rate: line.rate_pct, date: allowed.date } });
      continue;
    }
    const expected = vatForRate(base, line.rate_pct);
    const diff = vat.subtract(expected);
    const params: Params = { rate: line.rate_pct, base: base.toFixed2(), vat: vat.toFixed2(), expected: expected.toFixed2() };
    if (diff.isZero()) {
      results.push({ id: 'vat_rate_math', severity: 'pass', key: 'proto.check.vat_rate_math.pass', params });
    } else if (roundingLineAllowed(diff, tolerance)) {
      results.push({ id: 'vat_rate_math', severity: 'warn', key: 'proto.check.vat_rate_math.warn', params });
    } else {
      results.push({ id: 'vat_rate_math', severity: 'fail', key: 'proto.check.vat_rate_math.fail', params });
    }
  }
  const gross = input.totals.gross === null ? null : parseMoney(input.totals.gross, currency);
  if (sum !== null && gross !== null) {
    const diff = gross.subtract(sum);
    const params: Params = { total: gross.toFixed2(), sum: sum.toFixed2(), diff: diff.toFixed2() };
    if (diff.isZero()) results.push({ id: 'vat_sum', severity: 'pass', key: 'proto.check.vat_sum.pass', params });
    else if (roundingLineAllowed(diff, Money.parse('1.00', currency))) results.push({ id: 'vat_sum', severity: 'warn', key: 'proto.check.vat_sum.warn', params });
    else results.push({ id: 'vat_sum', severity: 'fail', key: 'proto.check.vat_sum.fail', params });
  }
  return results;
}
```

- Faithful-port notes (keep them, even where they look odd; report them, do not "fix"):
  - Order: all `vat_rate_math` results line by line, then at most one `vat_sum`.
  - An invalid line makes `sum` null for good (no `vat_sum`), but later lines are still checked.
  - An unknown-rate line still counts in the sum.
  - A rate is "known" by its two-decimal key: `"21.004"` keys to `"21.00"` and is known, while the math uses `21.004` exactly.
  - Both tolerances (0.01 and 1.00) are in the document currency (1.00 EUR for an EUR invoice).
  - `rules.At` failing for the issue date (for example a year with no rule segment) falls back to `today`, and `date` in the `unknown_rate` params is then `today`. If `today` also fails, TypeScript throws: return an error.
  - `"0"` stays first in the rates list; `String(n)` of a JSON number is its literal text.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/vat.go | create | `allowedRates`, `rateKey`, `rateLiteral`, `checkVat` |
| backend/internal/validation/vat_test.go | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `vat_test.go` with exactly:

```go
package validation

import "testing"

func TestVatChecksMatchTypeScript(t *testing.T) {
	v := loadVectors(t)
	rs := loadRules(t)
	n := 0
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		got, err := checkVat(in, docCurrency(in), c.Today, rs)
		if err != nil {
			t.Errorf("%s: %v", c.Name, err)
			continue
		}
		assertSameResults(t, c.Name, got, c.Results, CheckVatRateMath, CheckVatSum)
		if c.Family == "vat" {
			n++
		}
	}
	if n < 60 {
		t.Fatalf("only %d vat cases", n)
	}
	t.Logf("vat cases: %d", n)
}

func TestVatNoRecapNoResults(t *testing.T) {
	rs := loadRules(t)
	got, err := checkVat(Input{VatRecap: []RecapLine{}}, "CZK", "2026-10-19", rs)
	if err != nil || len(got) != 0 {
		t.Fatalf("got %v, %v; want no results", got, err)
	}
}

func TestVatErrorWhenRulesMissingForToday(t *testing.T) {
	rs := loadRules(t)
	in := Input{VatRecap: []RecapLine{{RatePct: "21", Base: "1000.00", VAT: "210.00"}}}
	if _, err := checkVat(in, "CZK", "1900-01-01", rs); err == nil {
		t.Fatal("want an error when no vat.rates segment exists for the issue date or today")
	}
}
```

   (If the third test fails because the snapshot has a segment for 1900-01-01, STOP and report: the fallback semantics differ from §2.)
2. Create `vat.go` with these exact signatures and implement until the tests pass (do not edit the test file):

```go
// rateLiteral returns the decimal text of a JSON rate value: a JSON number as written, or a JSON string's content.
func rateLiteral(raw json.RawMessage) (string, error)
// vatRatesAt returns "0", reduced, standard for date, as decimal literals.
func vatRatesAt(rs *rules.Set, date string) ([]string, error)
// allowedRates is TypeScript allowedRates: issue date if legal, else today; on a rules error, today.
func allowedRates(in Input, today string, rs *rules.Set) (rates []string, date string, err error)
// rateKey is TypeScript rateKey: Money.parse(rate, CZK).toFixed2().
func rateKey(rate string) (string, error)
func checkVat(in Input, cur money.Currency, today string, rs *rules.Set) ([]Result, error)
```

   - Decode `vat.rates` into `struct{ Standard json.RawMessage `json:"standard"`; Reduced json.RawMessage `json:"reduced"` }`; never into a float. An empty or missing field is an error.
   - Rate regex: `regexp.MustCompile(`^[0-9]+(\.[0-9]+)?$`)`.
   - Any error from `Add`, `Sub`, `VatForRate` or `RoundingLineAllowedWithin` is returned (TypeScript would throw); none occurs on the vectors.
   - Params: `"rate"` is `line.RatePct` unchanged; money params are `Fixed2()` strings.
   - Return a non-nil empty slice when the recap is empty.
3. Run §6.

## 5. Do not touch

The 0135/0136 files, `backend/internal/money`, `backend/internal/rules`, `testdata/`. Hard rule 1: no rate, limit or tolerance from law in Go code (the 0.01 and 1.00 tolerances are product values copied from TypeScript; keep them as string literals `"0.01"`, `"1.00"` with a comment naming `checks.ts`).

## 6. Commands

- `cd backend && go test ./internal/validation/... -v -run Vat 2>&1 | tail -30` → 3 ok, `vat cases: N`
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok (nofloat included)
- `grep -nE '"(21|12|15|10)"' backend/internal/validation/vat.go 2>&1 | tail -30` → no output

## 7. Acceptance

- [ ] Every vector case's `vat_rate_math` and `vat_sum` results match TypeScript (order, keys, params)
- [ ] No VAT rate literal in `vat.go`; no float; no new dependency

## 8. Stop and ask

Stop if: `rules.At` has another signature; `vat.rates` in the snapshot is not `{standard, reduced}`; a mismatch remains after two attempts (report case name, Go and TS lines); a TypeScript result looks like a bug (report it, keep Go identical); 25 tool calls.

## 9. Report

`docs/tasks/0137-report.md`, 600 tokens max: files changed, command tails, §7 ticked, case count, and the shape `rateLiteral` met in the snapshot (number or string).

## Risk list

`backend/internal/validation/vat.go`: the reviewer reads every line against the TypeScript in §2.

## Owner steps

None.
