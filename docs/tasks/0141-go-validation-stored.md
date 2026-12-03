# 0141: Go stored helpers: result rows and the re-check input

Status: todo
Ticket: GO-05 | Depends on: 0134, 0135 | Base commit: 0c9c758 | Branch: task/0141-go-validation-stored | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `validationRowsOf` (check results → `validation_results` rows) and `checkInputFromFields` (stored `document_fields` → check input, used after a user fixes a value) to Go. If the re-check input drops a VAT line, the VAT checks silently skip it and the document can reach `ready`.

## 2. Context

- Package `backend/internal/validation` (0135): `Input`, `Supplier`, `Buyer`, `Dates`, `Totals`, `RecapLine`, `Payment`, `Flags`, `Result`, harness (`loadVectors` with `FromFields []fromFieldsCase{Name, Fields, DocumentClass *string, Input json.RawMessage}` and `Rows []rowsCase{Name, Results, Rows json.RawMessage}`, `decodeInput`, `canonical`).
- TypeScript being ported (`packages/validation/src/proto-checks/stored.ts`, verbatim):

```ts
export interface ValidationRow {
  readonly ruleId: string;
  readonly ruleVersion: number;
  readonly severity: 'blocking' | 'warning';
  readonly params: Record<string, unknown>;
}

export function validationRowsOf(results: readonly ProtoCheckResult[]): ValidationRow[] {
  const rows: ValidationRow[] = [];
  for (const r of results) {
    if (r.severity === 'pass') continue;
    rows.push({
      ruleId: `PROTO_${String(r.id).toUpperCase()}`,
      ruleVersion: 1,
      severity: r.severity === 'fail' ? 'blocking' : 'warning',
      params: { ...(r.params as Record<string, unknown>), messageKey: r.key },
    });
  }
  return rows;
}

export function checkInputFromFields(fields: Readonly<Record<string, string>>, documentClass?: string): ProtoCheckInput {
  const v = (k: string): string | null => fields[k] ?? null;
  const recapIndexes = new Set<number>();
  for (const k of Object.keys(fields)) {
    const m = /^vat_recap\[(\d+)\]\./.exec(k);
    if (m) recapIndexes.add(Number(m[1]));
  }
  const vat_recap = [...recapIndexes].sort((a, b) => a - b)
    .filter((n) => fields[`vat_recap[${n}].rate_pct`] !== undefined && fields[`vat_recap[${n}].base`] !== undefined && fields[`vat_recap[${n}].vat`] !== undefined)
    .map((n) => ({ rate_pct: v(`vat_recap[${n}].rate_pct`), base: v(`vat_recap[${n}].base`), vat: v(`vat_recap[${n}].vat`) }));
  const hasFlags = fields['flags.non_vat_payer_text'] !== undefined || fields['flags.reverse_charge_text'] !== undefined || fields['flags.paid_text'] !== undefined;
  const input = {
    supplier: { ico: v('supplier.ico'), dic: v('supplier.dic'), country: v('supplier.country') },
    buyer: { ico: v('buyer.ico'), dic: v('buyer.dic') },
    dates: { issue_date: v('dates.issue_date'), duzp: v('dates.duzp'), due_date: v('dates.due_date') },
    currency: v('currency'),
    totals: { gross: v('totals.gross'), vat: v('totals.vat') },
    vat_recap,
    payment: { method: v('payment.method') },
    issues: [],
  };
  if (documentClass !== undefined) input.document_class = documentClass;
  if (hasFlags) input.flags = {
    non_vat_payer_text: fields['flags.non_vat_payer_text'] === 'true',
    reverse_charge_text: fields['flags.reverse_charge_text'] === 'true',
    paid_text: fields['flags.paid_text'] === 'true',
  };
  return input;
}
```

- Port notes:
  - Index `n` is parsed with `strconv.Atoi` and the lookup key is rebuilt as `fmt.Sprintf("vat_recap[%d].rate_pct", n)`, so `vat_recap[02].*` is dropped exactly as in TypeScript. An index that overflows `int` is skipped (TypeScript then rebuilds a different key, so the line is dropped there too).
  - Always non-nil: `Buyer`, `Payment` (pointers to structs whose fields may be nil), `VatRecap` (`[]RecapLine{}` when empty), `Issues` (`[]string{}`). `Flags` is nil unless a flag key exists. `DocumentClass` is nil unless given.
  - `ValidationRowsOf` returns a non-nil slice; `Params` is a fresh map (never the result's own map) with `messageKey` added. Anything not `pass`/`fail` maps to `warning`. Upper-case with `strings.ToUpper` (IDs are ASCII).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/stored.go | create | `ValidationRow`, `ValidationRowsOf`, `CheckInputFromFields` |
| backend/internal/validation/stored_test.go | create | full text step 1 |

No other file may change.

## 4. Steps

1. Create `stored_test.go` with exactly:

```go
package validation

import (
	"bytes"
	"encoding/json"
	"reflect"
	"testing"
)

func TestCheckInputFromFieldsMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	if len(v.FromFields) < 16 {
		t.Fatalf("only %d fromFields cases", len(v.FromFields))
	}
	for _, c := range v.FromFields {
		want := decodeInput(t, c.Name, c.Input)
		got := CheckInputFromFields(c.Fields, c.DocumentClass)
		if !reflect.DeepEqual(got, want) {
			t.Errorf("%s:\n go: %s\n ts: %s", c.Name, canonical(t, got), canonical(t, want))
		}
	}
}

func TestValidationRowsOfMatchesTypeScript(t *testing.T) {
	v := loadVectors(t)
	if len(v.Rows) < 5 {
		t.Fatalf("only %d rows cases", len(v.Rows))
	}
	for _, c := range v.Rows {
		dec := json.NewDecoder(bytes.NewReader(c.Results))
		dec.UseNumber()
		var results []Result
		if err := dec.Decode(&results); err != nil {
			t.Fatalf("%s: %v", c.Name, err)
		}
		var want any
		dec = json.NewDecoder(bytes.NewReader(c.Rows))
		dec.UseNumber()
		if err := dec.Decode(&want); err != nil {
			t.Fatalf("%s: %v", c.Name, err)
		}
		if g, w := canonical(t, ValidationRowsOf(results)), canonical(t, want); g != w {
			t.Errorf("%s:\n go: %s\n ts: %s", c.Name, g, w)
		}
	}
}

func TestValidationRowsOfDoesNotMutateParams(t *testing.T) {
	in := []Result{{ID: CheckVatSum, Severity: SeverityWarn, Key: "k", Params: Params{"diff": "0.16"}}}
	_ = ValidationRowsOf(in)
	if _, ok := in[0].Params["messageKey"]; ok {
		t.Fatal("ValidationRowsOf changed the result's params")
	}
}
```

2. Create `stored.go` with these exact declarations and implement until the tests pass (do not edit the test file):

```go
type ValidationRow struct {
	RuleID      string         `json:"ruleId"`
	RuleVersion int            `json:"ruleVersion"`
	Severity    string         `json:"severity"` // "blocking" | "warning"
	Params      map[string]any `json:"params"`
}

func ValidationRowsOf(results []Result) []ValidationRow
func CheckInputFromFields(fields map[string]string, documentClass *string) Input
```

   Recap key regex: `regexp.MustCompile(`^vat_recap\[([0-9]+)\]\.`)`. Sort indexes with `sort.Ints`.
3. Run §6.

## 5. Do not touch

Every other file in `backend/internal/validation/`, `testdata/`. Database code is out of scope (the worker port owns it).

## 6. Commands

- `cd backend && go test ./internal/validation/... -v -run 'FromFields|RowsOf' 2>&1 | tail -30` → 3 ok
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok

## 7. Acceptance

- [ ] All 16 `fromFields` and 5 `rows` vectors match TypeScript
- [ ] Params of the input results are not mutated

## 8. Stop and ask

Stop if: a mismatch remains after two attempts (report case, Go and TS); `decodeInput` rejects a `fromFields` input; 25 tool calls.

## 9. Report

`docs/tasks/0141-report.md`, 600 tokens max: files changed, command tails, §7 ticked.

## Risk list

`backend/internal/validation/stored.go` (re-check input decides which VAT lines are checked).

## Owner steps

None.
