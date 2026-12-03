# 0138: Go checks for a missing VAT rate and the VAT payer

Status: todo
Ticket: GO-05 | Depends on: 0133, 0135 | Base commit: 0c9c758 | Branch: task/0138-go-validation-payer | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `vat_rate_missing` (VAT charged but no readable rate row: never guess a rate) and `vat_payer` (a supplier that says it is not a VAT payer but charges VAT, or charges VAT without a DIČ) to Go. Either check passing wrongly lets unclaimable or wrongly split input VAT reach `ready`.

## 2. Context

- Package `backend/internal/validation` (0135): `Input`, `result(...)`, `skipped(in)`, `docCurrency`, `parseMoney`, harness. Money (0102/0131): `money.Zero`, `Add`, `IsPos`, `Fixed2`.
- TypeScript being ported (`packages/validation/src/proto-checks/checks.ts`, verbatim):

```ts
const RECAP_ROW_RE = /^vat_recap\[(\d+)\]$/;

/** VAT the document charges: the recap sum, else the printed VAT total; null if unreadable. */
function chargedVat(input: ProtoCheckInput, currency: string): Money | null {
  if (input.vat_recap.length > 0) {
    let sum = Money.zero(currency);
    for (const line of input.vat_recap) {
      const vat = parseMoney(line.vat, currency);
      if (vat === null) return null;
      sum = sum.add(vat);
    }
    return sum;
  }
  const total = input.totals.vat ?? null;
  return total === null ? null : parseMoney(total, currency);
}

function checkVatRateMissing(input: ProtoCheckInput, currency: string): ProtoCheckResult[] {
  if (skipped(input)) return [];
  const rows = new Set<number>();
  for (const issue of input.issues ?? []) {
    const match = RECAP_ROW_RE.exec(issue);
    if (match?.[1] !== undefined) rows.add(Number(match[1]) + 1);
  }
  if (rows.size > 0) {
    return [...rows].sort((a, b) => a - b).map((row) => ({
      id: 'vat_rate_missing', severity: 'fail', key: 'proto.check.vat_rate_missing.unreadable_row', params: { row } }));
  }
  if (input.vat_recap.length > 0) return [];
  const total = input.totals.vat ?? null;
  const vat = total === null ? null : parseMoney(total, currency);
  if (vat === null || !vat.isPositive()) return [];
  return [{ id: 'vat_rate_missing', severity: 'warn', key: 'proto.check.vat_rate_missing.no_recap', params: { vat: vat.toFixed2() } }];
}

function checkVatPayer(input: ProtoCheckInput, currency: string): ProtoCheckResult[] {
  const flags = input.flags;
  if (flags === undefined || skipped(input) || flags.reverse_charge_text) return [];
  const country = input.supplier.country ?? null;
  if (country !== null && country !== 'CZ') return [];
  const vat = chargedVat(input, currency);
  if (vat === null || !vat.isPositive()) return [];
  const amount = vat.toFixed2();
  if (flags.non_vat_payer_text) {
    return [{ id: 'vat_payer', severity: 'fail', key: 'proto.check.vat_payer.non_payer', params: { vat: amount } }];
  }
  const dic = input.supplier.dic;
  if (dic === null) {
    return [{ id: 'vat_payer', severity: 'warn', key: 'proto.check.vat_payer.no_dic', params: { vat: amount } }];
  }
  return [{ id: 'vat_payer', severity: 'pass', key: 'proto.check.vat_payer.pass', params: { vat: amount, dic } }];
}
```

- Port notes:
  - `params.row` is an **int** (1-based), not a string; Go `Params{"row": n}` with `n` of type `int`.
  - Row numbers: deduplicate, sort ascending numerically. `"vat_recap[01]"` is row 2. Index text that does not fit an `int` (`strconv.Atoi` error) is skipped; TypeScript would produce a huge float, which never occurs in practice: write that in a code comment.
  - `Flags == nil` means TypeScript `undefined` → no `vat_payer` result. `Supplier.Country == nil` means null/absent → the check runs; `""` or `"cz"` → skipped (not `"CZ"`).
  - `chargedVat` reads only the `vat` of each recap line (the rate may be unreadable); one unreadable VAT makes it null.
  - A tiny positive amount like `0.001` is positive and renders as `"0.00"`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/payer.go | create | `chargedVat`, `checkVatRateMissing`, `checkVatPayer` |
| backend/internal/validation/payer_test.go | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `payer_test.go` with exactly:

```go
package validation

import "testing"

func TestVatRateMissingMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		assertSameResults(t, c.Name, checkVatRateMissing(in, docCurrency(in)), c.Results, CheckVatRateMissing)
	}
}

func TestVatPayerMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	n := 0
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		assertSameResults(t, c.Name, checkVatPayer(in, docCurrency(in)), c.Results, CheckVatPayer)
		if c.Family == "payer" {
			n++
		}
	}
	if n < 35 {
		t.Fatalf("only %d payer cases", n)
	}
}

func TestRowParamIsAnInt(t *testing.T) {
	in := Input{VatRecap: []RecapLine{}, Issues: []string{"vat_recap[2]"}}
	got := checkVatRateMissing(in, "CZK")
	if len(got) != 1 {
		t.Fatalf("got %v", got)
	}
	if _, ok := got[0].Params["row"].(int); !ok {
		t.Fatalf("row param is %T, want int", got[0].Params["row"])
	}
}
```

2. Create `payer.go` with these exact signatures and implement until the tests pass (do not edit the test file):

```go
func chargedVat(in Input, cur money.Currency) (money.Money, bool)
func checkVatRateMissing(in Input, cur money.Currency) []Result
func checkVatPayer(in Input, cur money.Currency) []Result
```

   Row regex: `regexp.MustCompile(`^vat_recap\[([0-9]+)\]$`)`. An `Add` error (cannot happen: same currency) makes `chargedVat` return false. Return non-nil empty slices.
3. Run §6.

## 5. Do not touch

All other files in `backend/internal/validation/`, `backend/internal/money`, `testdata/`.

## 6. Commands

- `cd backend && go test ./internal/validation/... -v -run 'VatRateMissing|VatPayer|RowParam' 2>&1 | tail -30` → 3 ok
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok

## 7. Acceptance

- [ ] Every vector case's `vat_rate_missing` and `vat_payer` results match TypeScript
- [ ] `row` is an `int` in Go and a JSON number in the output

## 8. Stop and ask

Stop if: a mismatch remains after two attempts (report case, Go and TS lines); a TypeScript result looks like a bug (report, keep Go identical); a file outside §3 would change; 25 tool calls.

## 9. Report

`docs/tasks/0138-report.md`, 600 tokens max: files changed, command tails, §7 ticked.

## Risk list

`backend/internal/validation/payer.go`.

## Owner steps

None.
