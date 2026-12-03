# 0139: Go checks: buyer is my firm, paid, firm identity from the environment

Status: todo
Ticket: GO-05 | Depends on: 0133, 0135 | Base commit: 0c9c758 | Branch: task/0139-go-validation-buyer | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax/law) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the buyer check (the invoice is addressed to my firm, not another one, and I am not the supplier), the paid marker, and `parseProtoOrg` (the firm's IČO/DIČ from `SHOEBOX_PROTO_ORG_ICO` / `_DIC`) to Go. A wrong buyer port books another firm's invoice as mine, which is a wrong VAT deduction.

## 2. Context

- Package `backend/internal/validation` (0135): `Input`, `Org`, `result(...)`, `skipped(in)`, `buyerRequiredClasses`, harness (`loadVectors`, `decodeInput`, `assertSameResults`; `checkCase.Org` is nil when the case has no firm).
- TypeScript being ported (`packages/validation/src/proto-checks/checks.ts`, verbatim):

```ts
function checkPaid(input: ProtoCheckInput): ProtoCheckResult[] {
  if (skipped(input)) return [];
  const method = input.payment?.method ?? null;
  let key: MessageKey | null = null;
  if (method === 'card') key = 'proto.check.paid.card';
  else if (method === 'cash') key = 'proto.check.paid.cash';
  else if (input.flags?.paid_text === true) key = 'proto.check.paid.stamp';
  return key === null ? [] : [{ id: 'paid', severity: 'pass', key, params: {} }];
}

function buyerResult(severity, key, id?: string): ProtoCheckResult {
  return { id: 'buyer', severity, key, params: id === undefined ? {} : { id } };
}

function checkBuyer(input: ProtoCheckInput, org: ProtoOrg | undefined): ProtoCheckResult[] {
  if (org === undefined || skipped(input)) return [];
  const { supplier } = input;
  const supplierIsMe =
    (org.ico !== null && supplier.ico === org.ico) ||
    (org.dic !== null && supplier.dic === org.dic);
  if (supplierIsMe) {
    return [buyerResult('fail', 'proto.check.buyer.supplier_is_me', org.ico ?? org.dic ?? '')];
  }
  const buyer = input.buyer ?? { ico: null, dic: null };
  if (buyer.ico !== null && org.ico !== null) {
    return buyer.ico === org.ico
      ? [buyerResult('pass', 'proto.check.buyer.pass', buyer.ico)]
      : [buyerResult('fail', 'proto.check.buyer.other_firm', buyer.ico)];
  }
  if (buyer.dic !== null && org.dic !== null) {
    return buyer.dic === org.dic
      ? [buyerResult('pass', 'proto.check.buyer.pass', buyer.dic)]
      : [buyerResult('fail', 'proto.check.buyer.other_firm', buyer.dic)];
  }
  if (buyer.ico !== null || buyer.dic !== null) return [];
  if (input.document_class !== undefined && BUYER_REQUIRED_CLASSES.has(input.document_class)) {
    return [buyerResult('warn', 'proto.check.buyer.missing')];
  }
  return [];
}

function cleanId(value: string | undefined, upper: boolean): string | null {
  const compact = (value ?? '').replace(/\s/g, '');
  if (compact === '') return null;
  return upper ? compact.toUpperCase() : compact;
}

export function parseProtoOrg(ico: string | undefined, dic: string | undefined): ProtoOrg | undefined {
  const org = { ico: cleanId(ico, false), dic: cleanId(dic, true) };
  return org.ico === null && org.dic === null ? undefined : org;
}
```

- Port notes:
  - Comparisons are exact string equality, no normalisation at check time (`"000 069 47"` is another firm; `""` is a present IČO).
  - `supplier_is_me` param: `org.ico`, else `org.dic`, else `""`.
  - JS `\s` is exactly this rune set; write `isJSSpace(r rune) bool` with exactly it (Go `unicode.IsSpace` differs: it includes U+0085 and excludes U+FEFF): U+0009–U+000D, U+0020, U+00A0, U+1680, U+2000–U+200A, U+2028, U+2029, U+202F, U+205F, U+3000, U+FEFF.
  - Upper-casing: `strings.ToUpper`. Known difference: JS maps `ß` to `SS`, Go keeps `ß`; no vector contains it; write a one-line comment.
  - `ParseOrg` argument `nil` = TypeScript `undefined`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/buyer.go | create | `checkPaid`, `checkBuyer`, `isJSSpace`, `cleanID`, `ParseOrg` |
| backend/internal/validation/buyer_test.go | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `buyer_test.go` with exactly:

```go
package validation

import (
	"reflect"
	"testing"
)

func TestPaidMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		assertSameResults(t, c.Name, checkPaid(in), c.Results, CheckPaid)
	}
}

func TestBuyerMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	n := 0
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		assertSameResults(t, c.Name, checkBuyer(in, c.Org), c.Results, CheckBuyer)
		if c.Family == "buyer" {
			n++
		}
	}
	if n < 28 {
		t.Fatalf("only %d buyer cases", n)
	}
}

func TestParseOrgMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	if len(v.Org) < 14 {
		t.Fatalf("only %d org samples", len(v.Org))
	}
	for _, s := range v.Org {
		got := ParseOrg(s.ICO, s.DIC)
		if !reflect.DeepEqual(got, s.Result) {
			t.Errorf("ParseOrg(%q, %q) = %s, ts %s", deref(s.ICO), deref(s.DIC), canonical(t, got), canonical(t, s.Result))
		}
	}
}

func TestJSSpaceSet(t *testing.T) {
	for _, r := range []rune{'\t', '\n', '\v', '\f', '\r', ' ', 0x00a0, 0x1680, 0x2000, 0x200a, 0x2028, 0x2029, 0x202f, 0x205f, 0x3000, 0xfeff} {
		if !isJSSpace(r) {
			t.Errorf("U+%04X should be space", r)
		}
	}
	for _, r := range []rune{0x0085, 0x180e, 0x200b, 'a', '0', 0x200c} {
		if isJSSpace(r) {
			t.Errorf("U+%04X should not be space", r)
		}
	}
}

func deref(s *string) string {
	if s == nil {
		return "<nil>"
	}
	return *s
}
```

2. Create `buyer.go` with these exact signatures and implement until the tests pass (do not edit the test file):

```go
func checkPaid(in Input) []Result
func checkBuyer(in Input, org *Org) []Result
func isJSSpace(r rune) bool
func cleanID(value *string, upper bool) *string
// ParseOrg is TypeScript parseProtoOrg: nil when both cleaned values are empty.
func ParseOrg(ico, dic *string) *Org
```

   Return non-nil empty slices. Params for `paid` are an empty non-nil `Params{}`; for `buyer.missing` too.
3. Run §6.

## 5. Do not touch

All other files in `backend/internal/validation/`, `testdata/`. Hard rule 4: no real IČO/DIČ in test code (the test file has none).

## 6. Commands

- `cd backend && go test ./internal/validation/... -v -run 'Paid|Buyer|ParseOrg|JSSpace' 2>&1 | tail -30` → 4 ok
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok

## 7. Acceptance

- [ ] Every vector case's `paid` and `buyer` results match TypeScript; all 14 org samples match
- [ ] `isJSSpace` is exactly the JS `\s` set

## 8. Stop and ask

Stop if: a mismatch remains after two attempts (report case, Go and TS); a TypeScript result looks like a bug (report, keep Go identical); 25 tool calls.

## 9. Report

`docs/tasks/0139-report.md`, 600 tokens max: files changed, command tails, §7 ticked.

## Risk list

`backend/internal/validation/buyer.go`.

## Owner steps

None.
