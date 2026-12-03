# 0135: Go validation package: types, vector harness, IČO and DIČ checks

Status: todo
Ticket: GO-05 | Depends on: 0103, 0131, 0132 | Base commit: 0c9c758 | Branch: task/0135-go-validation-types | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/internal/validation` with the Go types of the check input and result, a test harness that replays `testdata/validation-vectors-v1.json`, and the first check (IČO checksum, DIČ format). Every later validation brief (0136–0143) builds on these exact types.

## 2. Context

- Go module `github.com/jsfpechar-ops/shoebox/backend` (0100). Packages used: `internal/money` (0102 + 0131: `money.Currency` is `type Currency string`, `money.CZK`, `money.IsCurrency`, `money.Parse`) and `internal/rules` (0103: `rules.Load(path) (*rules.Set, error)`). No new dependency; no float (nofloat test). Standard library only otherwise.
- Vector file shape (from 0132): `{ version: 1, ico: [{ico, valid}], dic: [{dic, cz, foreign}], org: [{ico, dic, result}], checks: [{name, family, input, today, org?, results}], fromFields: [...], rows: [...] }`. `org` absent in a check case = no firm. Every case carries the **full** TypeScript result list; each Go check is compared after filtering both sides to its own check IDs, over **all** cases.
- TypeScript being ported (from `packages/validation/src/proto-checks/checks.ts`, pasted, do not open):

```ts
export function icoChecksumValid(ico: string): boolean {
  if (!/^\d{8}$/.test(ico)) return false;
  let sum = 0;
  for (let i = 0; i < 7; i += 1) sum += Number(ico[i]) * (8 - i);
  const remainder = sum % 11;
  let check: number;
  if (remainder === 0) check = 1;
  else if (remainder === 1) check = 0;
  else check = 11 - remainder;
  return Number(ico[7]) === check;
}
export const DIC_CZ_RE = /^CZ\d{8,10}$/;
export const FOREIGN_VAT_ID_RE = /^[A-Z]{2}[A-Z0-9]{2,12}$/;

function checkIdentifiers(input) {
  const results = [];
  const { ico, dic } = input.supplier;
  if (ico !== null) {
    const ok = icoChecksumValid(ico);
    results.push({ id: 'ico_checksum', severity: ok ? 'pass' : 'fail',
      key: ok ? 'proto.check.ico_checksum.pass' : 'proto.check.ico_checksum.fail', params: { ico } });
  }
  if (dic !== null) {
    let severity = 'fail'; let key = 'proto.check.dic_format.fail';
    if (DIC_CZ_RE.test(dic)) { severity = 'pass'; key = 'proto.check.dic_format.pass'; }
    else if (!dic.startsWith('CZ') && FOREIGN_VAT_ID_RE.test(dic)) { severity = 'warn'; key = 'proto.check.dic_format.warn'; }
    results.push({ id: 'dic_format', severity, key, params: { dic } });
  }
  return results;
}
```

- JS `\d` is ASCII 0–9 here (no `u` flag); JS `$` without `m` matches only at the very end. Go RE2 `\d` and `$` behave the same; still write `[0-9]` to be explicit.
- Messages: Go returns `key` + `params` only; the web renders them with `packages/i18n`. `renderProtoChecks` is **not** ported.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/validation/types.go | create | types and shared helpers (full text step 1) |
| backend/internal/validation/identifiers.go | create | `IcoChecksumValid`, `DicCZ`, `ForeignVatID`, `checkIdentifiers` |
| backend/internal/validation/harness_test.go | create | vector loader and comparer (full text step 2) |
| backend/internal/validation/identifiers_test.go | create | full text step 3 |

No other file may change.

## 4. Steps

1. Create `types.go` with exactly:

```go
// Package validation is the Go port of packages/validation (M03 prototype checks): pure functions,
// Money in, pass/warn/fail with an i18n message key out. The web renders the message from key and params.
package validation

import (
	"github.com/jsfpechar-ops/shoebox/backend/internal/money"
	"github.com/jsfpechar-ops/shoebox/backend/internal/rules"
)

type CheckID string

const (
	CheckVatSum         CheckID = "vat_sum"
	CheckVatRateMath    CheckID = "vat_rate_math"
	CheckIcoChecksum    CheckID = "ico_checksum"
	CheckDicFormat      CheckID = "dic_format"
	CheckDateIssue      CheckID = "date_issue"
	CheckDateDuzp       CheckID = "date_duzp"
	CheckDateDue        CheckID = "date_due"
	CheckVatRateMissing CheckID = "vat_rate_missing"
	CheckVatPayer       CheckID = "vat_payer"
	CheckPaid           CheckID = "paid"
	CheckBuyer          CheckID = "buyer"
)

// CheckIDs in the TypeScript PROTO_CHECK_IDS order.
var CheckIDs = []CheckID{
	CheckVatSum, CheckVatRateMath, CheckIcoChecksum, CheckDicFormat, CheckDateIssue, CheckDateDuzp,
	CheckDateDue, CheckVatRateMissing, CheckVatPayer, CheckPaid, CheckBuyer,
}

type Severity string

const (
	SeverityPass Severity = "pass"
	SeverityWarn Severity = "warn"
	SeverityFail Severity = "fail"
)

// Params values are string or int only (never a float).
type Params map[string]any

type Result struct {
	ID       CheckID  `json:"id"`
	Severity Severity `json:"severity"`
	Key      string   `json:"key"`
	Params   Params   `json:"params"`
}

type Supplier struct {
	ICO     *string `json:"ico"`
	DIC     *string `json:"dic"`
	Country *string `json:"country,omitempty"`
}

type Buyer struct {
	ICO *string `json:"ico"`
	DIC *string `json:"dic"`
}

type Dates struct {
	IssueDate *string `json:"issue_date"`
	DUZP      *string `json:"duzp"`
	DueDate   *string `json:"due_date"`
}

type Totals struct {
	Gross *string `json:"gross"`
	VAT   *string `json:"vat,omitempty"`
}

type RecapLine struct {
	RatePct string `json:"rate_pct"`
	Base    string `json:"base"`
	VAT     string `json:"vat"`
}

type Payment struct {
	Method *string `json:"method"`
}

type Flags struct {
	NonVatPayerText   bool `json:"non_vat_payer_text"`
	ReverseChargeText bool `json:"reverse_charge_text"`
	PaidText          bool `json:"paid_text"`
}

// Input mirrors TypeScript ProtoCheckInput. A nil pointer is TypeScript null or undefined.
type Input struct {
	DocumentClass *string     `json:"document_class,omitempty"`
	Supplier      Supplier    `json:"supplier"`
	Buyer         *Buyer      `json:"buyer,omitempty"`
	Dates         Dates       `json:"dates"`
	Currency      *string     `json:"currency"`
	Totals        Totals      `json:"totals"`
	VatRecap      []RecapLine `json:"vat_recap"`
	Payment       *Payment    `json:"payment,omitempty"`
	Flags         *Flags      `json:"flags,omitempty"`
	Issues        []string    `json:"issues,omitempty"`
}

// Org is the user's firm (TypeScript ProtoOrg).
type Org struct {
	ICO *string `json:"ico"`
	DIC *string `json:"dic"`
}

type Options struct {
	Today string     // Prague calendar date of the run, YYYY-MM-DD
	Org   *Org       // nil: the buyer check is skipped
	Rules *rules.Set // rule snapshot (vat.rates)
}

func result(id CheckID, sev Severity, key string, params Params) Result {
	if params == nil {
		params = Params{}
	}
	return Result{ID: id, Severity: sev, Key: key, Params: params}
}

var skippedClasses = map[string]bool{"non_document": true, "unreadable": true}

var buyerRequiredClasses = map[string]bool{
	"received_invoice": true, "received_credit_note": true,
	"received_proforma": true, "received_advance_tax_doc": true,
}

// skipped: non_document and unreadable get no v3 checks.
func skipped(in Input) bool {
	return in.DocumentClass != nil && skippedClasses[*in.DocumentClass]
}

// docCurrency: the document currency if it is an ISO-shaped code, else CZK.
func docCurrency(in Input) money.Currency {
	if in.Currency != nil && money.IsCurrency(*in.Currency) {
		return money.Currency(*in.Currency)
	}
	return money.CZK
}

// parseMoney is TypeScript parseMoney: Money.parse or null.
func parseMoney(text string, c money.Currency) (money.Money, bool) {
	m, err := money.Parse(text, c)
	return m, err == nil
}
```

   Run `cd backend && go vet ./internal/validation/ 2>&1 | tail -30` → may warn that helpers are unused; no compile error.
2. Create `harness_test.go` with exactly:

```go
package validation

import (
	"bytes"
	"encoding/json"
	"os"
	"testing"

	"github.com/jsfpechar-ops/shoebox/backend/internal/rules"
)

const (
	vectorsPath = "../../../testdata/validation-vectors-v1.json"
	rulesPath   = "../../../testdata/rules-snapshot-v1.json"
)

type checkCase struct {
	Name    string          `json:"name"`
	Family  string          `json:"family"`
	Input   json.RawMessage `json:"input"`
	Today   string          `json:"today"`
	Org     *Org            `json:"org"`
	Results json.RawMessage `json:"results"`
}

type icoSample struct {
	ICO   string `json:"ico"`
	Valid bool   `json:"valid"`
}

type dicSample struct {
	DIC     string `json:"dic"`
	CZ      bool   `json:"cz"`
	Foreign bool   `json:"foreign"`
}

type orgSample struct {
	ICO    *string `json:"ico"`
	DIC    *string `json:"dic"`
	Result *Org    `json:"result"`
}

type fromFieldsCase struct {
	Name          string            `json:"name"`
	Fields        map[string]string `json:"fields"`
	DocumentClass *string           `json:"documentClass"`
	Input         json.RawMessage   `json:"input"`
}

type rowsCase struct {
	Name    string          `json:"name"`
	Results json.RawMessage `json:"results"`
	Rows    json.RawMessage `json:"rows"`
}

type vectorFile struct {
	Version    int              `json:"version"`
	ICO        []icoSample      `json:"ico"`
	DIC        []dicSample      `json:"dic"`
	Org        []orgSample      `json:"org"`
	Checks     []checkCase      `json:"checks"`
	FromFields []fromFieldsCase `json:"fromFields"`
	Rows       []rowsCase       `json:"rows"`
}

func loadVectors(t *testing.T) vectorFile {
	t.Helper()
	data, err := os.ReadFile(vectorsPath)
	if err != nil {
		t.Fatalf("read vectors: %v", err)
	}
	var v vectorFile
	if err := json.Unmarshal(data, &v); err != nil {
		t.Fatalf("parse vectors: %v", err)
	}
	if v.Version != 1 {
		t.Fatalf("vectors version %d, want 1", v.Version)
	}
	return v
}

func loadRules(t *testing.T) *rules.Set {
	t.Helper()
	rs, err := rules.Load(rulesPath)
	if err != nil {
		t.Fatalf("load rules: %v", err)
	}
	return rs
}

// decodeInput fails on any field the Go Input type does not know.
func decodeInput(t *testing.T, name string, raw json.RawMessage) Input {
	t.Helper()
	dec := json.NewDecoder(bytes.NewReader(raw))
	dec.DisallowUnknownFields()
	var in Input
	if err := dec.Decode(&in); err != nil {
		t.Fatalf("%s: decode input: %v", name, err)
	}
	return in
}

// canonical gives one byte form for comparison: numbers as written, object keys sorted.
func canonical(t *testing.T, v any) string {
	t.Helper()
	data, err := json.Marshal(v)
	if err != nil {
		t.Fatalf("marshal: %v", err)
	}
	dec := json.NewDecoder(bytes.NewReader(data))
	dec.UseNumber()
	var generic any
	if err := dec.Decode(&generic); err != nil {
		t.Fatalf("re-decode: %v", err)
	}
	out, err := json.Marshal(generic)
	if err != nil {
		t.Fatalf("re-marshal: %v", err)
	}
	return string(out)
}

func wanted(ids []CheckID, id string) bool {
	if len(ids) == 0 {
		return true
	}
	for _, x := range ids {
		if string(x) == id {
			return true
		}
	}
	return false
}

// assertSameResults compares got with the TypeScript results, both filtered to ids (all when none given), order included.
func assertSameResults(t *testing.T, name string, got []Result, expected json.RawMessage, ids ...CheckID) {
	t.Helper()
	dec := json.NewDecoder(bytes.NewReader(expected))
	dec.UseNumber()
	var exp []map[string]any
	if err := dec.Decode(&exp); err != nil {
		t.Fatalf("%s: decode expected: %v", name, err)
	}
	expF := []map[string]any{}
	for _, r := range exp {
		if id, _ := r["id"].(string); wanted(ids, id) {
			expF = append(expF, r)
		}
	}
	gotF := []Result{}
	for _, r := range got {
		if wanted(ids, string(r.ID)) {
			gotF = append(gotF, r)
		}
	}
	if g, e := canonical(t, gotF), canonical(t, expF); g != e {
		t.Errorf("%s:\n go: %s\n ts: %s", name, g, e)
	}
}

func TestVectorFileLoads(t *testing.T) {
	v := loadVectors(t)
	if len(v.Checks) < 50 {
		t.Fatalf("only %d check vectors", len(v.Checks))
	}
	for _, c := range v.Checks {
		_ = decodeInput(t, c.Name, c.Input)
	}
	_ = loadRules(t)
	t.Logf("check vectors: %d", len(v.Checks))
}
```

3. Create `identifiers_test.go` with exactly:

```go
package validation

import "testing"

func TestIcoChecksumVectors(t *testing.T) {
	v := loadVectors(t)
	if len(v.ICO) < 15 {
		t.Fatalf("only %d ico samples", len(v.ICO))
	}
	for _, s := range v.ICO {
		if got := IcoChecksumValid(s.ICO); got != s.Valid {
			t.Errorf("IcoChecksumValid(%q) = %v, ts %v", s.ICO, got, s.Valid)
		}
	}
}

func TestDicPatternVectors(t *testing.T) {
	v := loadVectors(t)
	if len(v.DIC) < 15 {
		t.Fatalf("only %d dic samples", len(v.DIC))
	}
	for _, s := range v.DIC {
		if got := DicCZ.MatchString(s.DIC); got != s.CZ {
			t.Errorf("DicCZ(%q) = %v, ts %v", s.DIC, got, s.CZ)
		}
		if got := ForeignVatID.MatchString(s.DIC); got != s.Foreign {
			t.Errorf("ForeignVatID(%q) = %v, ts %v", s.DIC, got, s.Foreign)
		}
	}
}

func TestIdentifierChecksMatchTypeScript(t *testing.T) {
	v := loadVectors(t)
	for _, c := range v.Checks {
		in := decodeInput(t, c.Name, c.Input)
		assertSameResults(t, c.Name, checkIdentifiers(in), c.Results, CheckIcoChecksum, CheckDicFormat)
	}
}
```

4. Create `identifiers.go`: exported `func IcoChecksumValid(ico string) bool` (length 8, every byte `'0'..'9'`, then the weights 8..2 loop and the remainder rule above, integer arithmetic only), `var DicCZ = regexp.MustCompile(`^CZ[0-9]{8,10}$`)`, `var ForeignVatID = regexp.MustCompile(`^[A-Z]{2}[A-Z0-9]{2,12}$`)`, and `func checkIdentifiers(in Input) []Result` mirroring the TypeScript (params `{"ico": ico}` / `{"dic": dic}` as strings; `strings.HasPrefix(dic, "CZ")`). Return a non-nil empty slice when nothing applies. Implement until the tests pass; do not edit the test files.
5. Run §6.

## 5. Do not touch

`packages/`, `apps/`, `testdata/` (read only), `backend/internal/money`, `backend/internal/rules`, `backend/internal/nofloat`. Hard rules 1 and 7.

## 6. Commands

- `cd backend && go test ./internal/validation/... -v 2>&1 | tail -30` → 4 tests ok, `check vectors: N`
- `cd backend && go vet ./... 2>&1 | tail -30` → clean
- `cd backend && go test ./... 2>&1 | tail -30` → all ok (nofloat included)

## 7. Acceptance

- [ ] All ICO and DIC samples and every case's identifier results match TypeScript
- [ ] `types.go` and both test files are byte-identical to this brief (`git diff` shows only additions)
- [ ] nofloat passes

## 8. Stop and ask

Stop if: `money.Currency` is not a string type or `money.IsCurrency` / `rules.Load` do not exist (0131 / 0103 not merged); a vector input fails `decodeInput` (unknown field: report it, do not loosen the decoder); a mismatch remains after two attempts (report Go vs TS lines); 25 tool calls.

## 9. Report

`docs/tasks/0135-report.md`, 600 tokens max: files changed, command tails, §7 ticked, vector counts.

## Risk list

`backend/internal/validation/types.go` (shared contract), `harness_test.go` (the comparer every later brief trusts).

## Owner steps

None.
