# 0113: Go canonical enums, checked against the first migration

Status: todo
Ticket: GO-DOM-04 | Depends on: 0100 | Base commit: 0c9c758 | Branch: task/0113-go-enums | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the 25 canonical enums (document class, document status, VAT treatment, tax effect and the rest) to a Go package, with a test that reads `packages/db/migrations/0001_enums.sql` and fails if a name, value or order differs. Go then reads and writes the same Postgres enum values as TypeScript (hard rule 5: names are canonical).

## 2. Context

- TypeScript source (read only, copy the values from it): `packages/domain/src/enums/index.ts`. It has 25 `*_VALUES` lists and the map `ENUMS` keyed by SQL type name in 05 order; `isEnumValue(name, value)`.
- DDL truth (read only): `packages/db/migrations/0001_enums.sql`, lines `create type <name> as enum ('a','b',...)`, some over several lines, with `--` comments.
- Go package `backend/internal/enums`, one file `enums.go`. Stdlib only.

### Naming rule (mechanical, no exceptions)

- **Type**: the SQL name in PascalCase: `vat_status` → `VatStatus`, `tax_doc_status` → `TaxDocStatus`, `doc_link_kind` → `DocLinkKind`. Underlying type `string`.
- **Constant**: type name + each `_`-separated part of the value with its first letter upper-cased and the rest unchanged: `identifikovana_osoba` → `VatStatusIdentifikovanaOsoba`, `needs_review` → `DocumentStatusNeedsReview`, `rcv_eu_service_reverse_charge` → `VatTreatmentRcvEuServiceReverseCharge`, `llm_escalated` → `FieldSourceLlmEscalated`, `in` → `DirectionIn`, `DPHDP3` → `FilingTypeDPHDP3`, `DPFDP7_PARTIAL` → `FilingTypeDPFDP7PARTIAL`, `PODKLADY_DPFO` → `FilingTypePODKLADYDPFO`, `VAT_WORKBOOK` → `FilingTypeVATWORKBOOK`.
- **Typed list**: type name + `Values`, in the TS order: `var VatStatusValues = []VatStatus{VatStatusNeplatce, VatStatusIdentifikovanaOsoba, VatStatusPlatce}`.
- Keep the two TS doc comments: on `Direction` ("in = expense side (received), out = income side (issued).") and on `FieldSource` ("Typed (manual entry) and spreadsheet-imported values are 'user' (04 §2.2a).").

### Exact API besides the types, constants and lists

```go
// Names returns the 25 SQL enum type names in 05 order (a fresh copy).
func Names() []string
// Values returns the values of the named enum in order (a fresh copy); false for an unknown name.
func Values(name string) ([]string, bool)
// IsValue reports whether value is a member of the named enum (for DB rows and inputs).
func IsValue(name, value string) bool
```

Implement with unexported `var names = []string{...}` and `var all = map[string][]string{...}` built from the typed lists through a generic helper `func toStrings[T ~string](xs []T) []string`.

## 3. Files

| Path | Action | What |
|---|---|---|
| `backend/internal/enums/enums.go` | create | 25 types, constants, typed lists, `Names`, `Values`, `IsValue` |
| `backend/internal/enums/enums_test.go` | create | full text in step 1 |

No other file may change.

## 4. Steps

1. Create `backend/internal/enums/enums_test.go` exactly as below (do not edit it afterwards):

```go
package enums

import (
	"os"
	"reflect"
	"regexp"
	"testing"
)

var (
	createType = regexp.MustCompile(`create type\s+(\w+)\s+as enum\s*\(([^)]*)\)`)
	quoted     = regexp.MustCompile(`'([^']*)'`)
	sqlComment = regexp.MustCompile(`--.*`)
)

// parseMigration reads the enums from the first migration (the DDL of 05 §1).
func parseMigration(t *testing.T) ([]string, map[string][]string) {
	t.Helper()
	raw, err := os.ReadFile("../../../packages/db/migrations/0001_enums.sql")
	if err != nil {
		t.Fatal(err)
	}
	sql := sqlComment.ReplaceAllString(string(raw), "")
	var names []string
	values := map[string][]string{}
	for _, m := range createType.FindAllStringSubmatch(sql, -1) {
		names = append(names, m[1])
		for _, v := range quoted.FindAllStringSubmatch(m[2], -1) {
			values[m[1]] = append(values[m[1]], v[1])
		}
	}
	return names, values
}

func TestEnumsMirrorTheMigration(t *testing.T) {
	names, values := parseMigration(t)
	if len(names) != 25 {
		t.Fatalf("parsed %d enums from 0001_enums.sql, want 25", len(names))
	}
	if !reflect.DeepEqual(Names(), names) {
		t.Fatalf("Names() = %v\nmigration = %v", Names(), names)
	}
	for _, n := range names {
		got, ok := Values(n)
		if !ok || !reflect.DeepEqual(got, values[n]) {
			t.Errorf("%s: Go %v\nmigration %v", n, got, values[n])
		}
	}
}

func TestTypedListsMatchValues(t *testing.T) {
	typed := map[string][]string{
		"vat_status":         toStrings(VatStatusValues),
		"vat_period":         toStrings(VatPeriodValues),
		"tax_regime":         toStrings(TaxRegimeValues),
		"member_role":        toStrings(MemberRoleValues),
		"document_class":     toStrings(DocumentClassValues),
		"document_status":    toStrings(DocumentStatusValues),
		"tax_doc_status":     toStrings(TaxDocStatusValues),
		"direction":          toStrings(DirectionValues),
		"line_type":          toStrings(LineTypeValues),
		"vat_rate_type":      toStrings(VatRateTypeValues),
		"vat_treatment":      toStrings(VatTreatmentValues),
		"tax_effect":         toStrings(TaxEffectValues),
		"field_source":       toStrings(FieldSourceValues),
		"severity":           toStrings(SeverityValues),
		"validation_state":   toStrings(ValidationStateValues),
		"money_account_type": toStrings(MoneyAccountTypeValues),
		"tx_source":          toStrings(TxSourceValues),
		"link_type":          toStrings(LinkTypeValues),
		"match_method":       toStrings(MatchMethodValues),
		"doc_link_kind":      toStrings(DocLinkKindValues),
		"filing_type":        toStrings(FilingTypeValues),
		"filing_kind":        toStrings(FilingKindValues),
		"filing_state":       toStrings(FilingStateValues),
		"filing_origin":      toStrings(FilingOriginValues),
		"package_state":      toStrings(PackageStateValues),
	}
	if len(typed) != 25 {
		t.Fatalf("typed lists: %d, want 25", len(typed))
	}
	for n, got := range typed {
		if want, _ := Values(n); !reflect.DeepEqual(got, want) {
			t.Errorf("%s typed list %v != Values %v", n, got, want)
		}
	}
}

func TestConstantNames(t *testing.T) {
	pairs := [][2]string{
		{string(VatStatusIdentifikovanaOsoba), "identifikovana_osoba"},
		{string(DocumentStatusNeedsReview), "needs_review"},
		{string(DocumentStatusSupporting), "supporting"},
		{string(DirectionOut), "out"},
		{string(VatTreatmentRcvEuServiceReverseCharge), "rcv_eu_service_reverse_charge"},
		{string(VatTreatmentIssNoVat), "iss_no_vat"},
		{string(TaxEffectTaxableIncome), "taxable_income"},
		{string(FieldSourceLlmEscalated), "llm_escalated"},
		{string(FilingTypeDPHDP3), "DPHDP3"},
		{string(FilingTypeDPFDP7PARTIAL), "DPFDP7_PARTIAL"},
		{string(FilingTypeVATWORKBOOK), "VAT_WORKBOOK"},
		{string(PackageStateAcknowledged), "acknowledged"},
	}
	for _, p := range pairs {
		if p[0] != p[1] {
			t.Errorf("constant %q, want %q", p[0], p[1])
		}
	}
}

func TestIsValue(t *testing.T) {
	cases := []struct {
		name, value string
		want        bool
	}{
		{"document_status", "supporting", true},
		{"document_status", "rejected", false},
		{"direction", "in", true},
		{"direction", "IN", false},
		{"filing_type", "DPHKH1", true},
		{"no_such_enum", "in", false},
	}
	for _, c := range cases {
		if got := IsValue(c.name, c.value); got != c.want {
			t.Errorf("IsValue(%q, %q) = %v, want %v", c.name, c.value, got, c.want)
		}
	}
}

func TestAccessorsReturnCopies(t *testing.T) {
	v, _ := Values("direction")
	v[0] = "x"
	if again, _ := Values("direction"); again[0] != "in" {
		t.Fatal("Values must return a copy")
	}
	n := Names()
	n[0] = "x"
	if Names()[0] != "vat_status" {
		t.Fatal("Names must return a copy")
	}
	if _, ok := Values("nope"); ok {
		t.Fatal("unknown enum must return false")
	}
}
```

2. Create `backend/internal/enums/enums.go`: one `type ... string`, one `const (...)` block and one `...Values` list per enum, in 05 order (the order of `ENUMS` in the TS file), then `names`, `all`, `toStrings`, `Names`, `Values`, `IsValue`. Package comment: `// Package enums holds the 25 canonical Postgres enums (05 §1, names canonical in 04). A change is a migration + 05 edit + TS + here.` Command: `cd backend && go test ./internal/enums/... 2>&1 | tail -30` → ok.

3. Run §6.

## 5. Do not touch

`packages/domain/src/enums/index.ts`, `packages/db/migrations/` (read only), everything else under `backend/`. No dependency. Hard rule 5: do not add, rename or reorder a value; if TS and the migration disagree, stop.

## 6. Commands

- `cd backend && go test ./internal/enums/... -v 2>&1 | tail -30` → 5 PASS
- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → all `ok`

## 7. Acceptance

- [ ] all 5 tests pass; editing one value in `enums.go` makes `TestEnumsMirrorTheMigration` fail (try once, revert)
- [ ] 25 types, each with its constants and `...Values` list, following the naming rule
- [ ] `git status` shows only the two new files

## 8. Stop and ask

Stop, and write the report, if:

- the migration parses to a number other than 25, or TS and the migration differ (report both lists; never pick one);
- a later migration in `packages/db/migrations/` contains `alter type` (then this test is incomplete: report the file);
- a test the brief wrote seems wrong, or a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0113-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions.

## Risk list (for the reviewer)

`backend/internal/enums/enums.go` (canonical names written to the database).

## Owner steps

None.
