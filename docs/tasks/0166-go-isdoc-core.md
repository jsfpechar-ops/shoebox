# 0166: Go ISDOC parser, part 1: candidate model, header, parties, dates, payment, totals

Status: todo
Ticket: GO-30 | Depends on: 0152, 0165 | Base commit: 0c9c758 | Branch: task/0166-go-isdoc-core | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create the shared extraction candidate types (`backend/internal/extraction/field`) and an ISDOC 6.0.2 parser (`backend/internal/extraction/isdoc`) that turns the XML bytes of an electronic invoice into field candidates for the header, both parties, dates, currency, payment and totals. Lines, VAT recap, document-type hints, ISDOCX, XSD and PDF discovery follow in 0167. There is no TypeScript ISDOC code: this is written from M02 4.2 (pasted below) and checked against the four ISDOC invoices embedded in the golden set. ISDOC is the most trusted source (ADR-006: deterministic first), so the LLM never has to read these documents.

## 2. Context

- Rules: money is never a float (hard rule 1): amounts stay decimal **strings**, validated by `^-?\d+(\.\d+)?$` and kept as printed (trimmed). Test data is synthetic or anonymised (rule 4); never log document content. Empty elements (`<IBAN/>`, `<CompanyID/>`, `<Note></Note>`) mean "absent": no candidate. Stdlib + `backend/internal/xmlnode` (0152) only.
- Confidence is an integer 0 to 99 (hundredths), never a float: `ConfISDOC = 99`.
- Namespace-agnostic: match local names (xmlnode does). The root must be `Invoice` in namespace `http://isdoc.cz/namespace/2013`, else `ErrNotIsdoc`.
- Fixtures: the four embedded ISDOC files of the golden set. Extract them once with this exact command (pypdf is installed; the PDFs are anonymised test documents), writing `testdata/isdoc/<name from labels>`:

```
python3 -c '
import json, pypdf, os
root = "testdata/golden-v1"
labels = json.load(open(root + "/labels.json"))
os.makedirs("testdata/isdoc", exist_ok=True)
for d in labels["documents"]:
    name = d.get("embedded_isdoc")
    if not name:
        continue
    r = pypdf.PdfReader(root + "/docs/" + d["file"])
    blobs = [v[0] for v in r.attachments.values()]
    assert len(blobs) == 1, d["file"]
    open("testdata/isdoc/" + name, "wb").write(blobs[0])
    print(name, len(blobs[0]))
'
```
  Expected output: four lines `faktura_2026091.isdoc` ... `faktura_260907.isdoc`.
- Candidate model (exact; `field` package):

```go
package field

import "regexp"

type Source string

const (
	SrcISDOC        Source = "isdoc"
	SrcQR           Source = "qr"
	SrcTemplate     Source = "template"
	SrcPDFText      Source = "pdf_text"
	SrcLLM          Source = "llm"
	SrcLLMEscalated Source = "llm_escalated"
	SrcVendorMemory Source = "vendor_memory"
	SrcDerived      Source = "derived"
	SrcRegistry     Source = "registry"
	SrcUser         Source = "user"
)

const ConfISDOC = 99

// Candidate is one value for one field from one source. Value is a string in wire form:
// decimal amounts "1234.56", dates "YYYY-MM-DD", booleans "true"/"false".
type Candidate struct {
	FieldKey string `json:"fieldKey"`
	Value    string `json:"value"`
	Source   Source `json:"source"`
	Conf     int    `json:"conf"`
	Page     int    `json:"page,omitempty"`
	Raw      string `json:"raw,omitempty"`
}

// Issue is a finding for the M03 catalog (ids like EXT_ISDOC_SCHEMA_INVALID).
type Issue struct {
	ID       string            `json:"id"`
	Severity string            `json:"severity"` // info | warning | blocking
	Params   map[string]string `json:"params,omitempty"`
}

var decRe = regexp.MustCompile(`^-?\d+(\.\d+)?$`)

// Dec trims s and reports whether it is a plain decimal literal (no sign +, exponent or separators).
func Dec(s string) (string, bool) {
	t := trimSpace(s)
	return t, decRe.MatchString(t)
}
```
  (`trimSpace` = `strings.TrimSpace`; add the import.)
- Field mapping handled in THIS brief (ISDOC path -> `field_key`; from M02 4.2; `Curr` variants are used when `ForeignCurrencyCode` is present, and then the non-`Curr` values are CZK):

| ISDOC path (local names) | field_key |
|---|---|
| `ID` | `document.number` |
| `UUID` | `isdoc.uuid` |
| `IssuingSystem` | `isdoc.issuing_system` |
| `IssueDate` | `dates.issue_date` |
| `TaxPointDate` | `dates.duzp` (absent -> **no candidate**, never copied from the issue date) |
| `VATApplicable` | `isdoc.vat_applicable` (`true`/`false`) |
| `Note` | `document.note` |
| `LocalCurrencyCode` / `ForeignCurrencyCode` | `currency` = foreign if present else local |
| `CurrRate` / `RefCurrRate` | `fx.rate_printed` = CurrRate / RefCurrRate, only when `ForeignCurrencyCode` present: emit the two printed values as `CurrRate` and `RefCurrRate` in `Raw` as `"<CurrRate>/<RefCurrRate>"` and `Value` = `CurrRate` (the division is M05's job, no division here) |
| `AccountingSupplierParty/Party/PartyIdentification/ID` | `supplier.ico` when it is 8 digits and the party country is `CZ`, else `supplier.other_tax_id` |
| `.../PartyName/Name` | `supplier.name` |
| `.../PostalAddress/{StreetName,BuildingNumber,CityName,PostalZone,Country/IdentificationCode}` | `supplier.street` (= StreetName + " " + BuildingNumber, non-empty parts joined by one space), `supplier.city`, `supplier.zip`, `supplier.country` |
| `.../PartyTaxScheme/CompanyID` | `supplier.dic` if it starts with `CZ`, else `supplier.vat_id` |
| `.../Contact/ElectronicMail` | `supplier.email` |
| `SellerSupplierParty` | ignored unless `AccountingSupplierParty` is missing |
| `AccountingCustomerParty/Party/...` (same sub-paths) | `buyer.*` |
| `AnonymousCustomerParty` | no `buyer.*` candidates |
| `OrderReferences/OrderReference/SalesOrderID` | `document.order_number` |
| `OriginalDocumentReferences/OriginalDocumentReference/ID` | `document.original_document_number` |
| `TaxTotal/TaxAmount` | `totals.vat` |
| `LegalMonetaryTotal/TaxExclusiveAmount(Curr)` | `totals.net` |
| `.../TaxInclusiveAmount(Curr)` | `totals.gross` |
| `.../PayableRoundingAmount` | `totals.rounding` |
| `.../PaidDepositsAmount(Curr)` | `totals.paid_deposits` |
| `.../PayableAmount(Curr)` | `totals.amount_due` |
| derived: `TaxInclusiveAmount + PayableRoundingAmount` | `totals.printed_total` (source `isdoc`, conf 99): exact decimal addition with `shopspring/decimal` (already approved), printed with `StringFixed(2)` |
| `PaymentMeans/Payment/PaymentMeansCode` (first `Payment` that has `Details`; else first) | `payment.method`: 10 `cash`; 31, 42, 49 `bank_transfer`; 48 `card`; 50 `cod`; 20, 97, any other `other` |
| `.../Details/{PaymentDueDate,ID,BankCode,IBAN,BIC,VariableSymbol,ConstantSymbol,SpecificSymbol}` | `dates.due_date`, `payment.account_number`, `payment.bank_code`, `payment.iban` (no spaces, upper case), `payment.bic`, `document.variable_symbol`, `document.constant_symbol`, `document.specific_symbol` |
| `.../Payment/PaidAmount` | `isdoc.paid_amount` (fields only; it must **never** set a "paid" flag: real files carry `PaidAmount = PayableAmount` on unpaid bank-transfer invoices) |

- A date must match `^\d{4}-\d{2}-\d{2}$` (ISDOC dates are ISO); a malformed date or amount is skipped and recorded as an `Issue{ID:"EXT_ISDOC_FIELD_INVALID", Severity:"info", Params:{"path":<element name>}}` (new id; list it in the report).

## 3. Files

| Path | Action | What |
|---|---|---|
| testdata/isdoc/faktura_2026091.isdoc, faktura_2026098.isdoc, faktura_260807.isdoc, faktura_260907.isdoc | create | extracted (command above) |
| backend/internal/extraction/field/field.go | create | the text above |
| backend/internal/extraction/isdoc/parse.go | create | `Parse`, `Result` |
| backend/internal/extraction/isdoc/parse_test.go | create | tests (step 3) |

## 4. Steps

1. Run the extraction command; `ls -l testdata/isdoc | tail -6`.
2. Create `field.go` (exact text above, with imports `regexp` and `strings`). Run `cd backend && go build ./internal/extraction/field/ 2>&1 | tail -30`.
3. Write `parse_test.go` (package `isdoc`), then `parse.go`. API (exact): `var ErrNotIsdoc = errors.New("isdoc: not an ISDOC 6 invoice")`; `type Result struct{ Fields []field.Candidate; Issues []field.Issue }` (0167 adds more fields: leave room, do not embed); `func Parse(data []byte) (*Result, error)`; helper `func (r *Result) Get(key string) (string, bool)` returning the first candidate value. Tests:
   - `TestGoldenInvoices`: for each of the 4 fixtures, find the label by `EmbeddedIsdoc` (via `golden.Load("../../../../testdata/golden-v1/labels.json")`), parse, and compare: `document.number` == label `DocumentNumber.Value`; `document.variable_symbol` == label `VariableSymbol`; `dates.issue_date`, `dates.duzp` (when the label value is empty: `Get` must report **absent**), `dates.due_date`; `currency`; `supplier.ico` == `Partner.Ico`; `supplier.name` == `Partner.Name`; `supplier.dic` == `Partner.Dic` when not nil; `totals.gross` numerically equal to `Totals.Gross` (`decimal.Equal`); `totals.net` and `totals.vat` numerically equal when the label has them. Also: no candidate has `Conf != 99` or a source other than `isdoc`; `payment.method` is `bank_transfer` for all four; `isdoc.paid_amount` exists but no field key contains `paid` other than `isdoc.paid_amount` and `totals.paid_deposits`.
   - `TestEmptyElementsAreAbsent`, `TestForeignCurrencyUsesCurrVariants` (inline XML: `ForeignCurrencyCode` EUR, `TaxInclusiveAmountCurr` 100.00 and `TaxInclusiveAmount` 2433.50 -> `currency` EUR, `totals.gross` 100.00, and `fx.rate_printed` present), `TestForeignSupplierIdIsOtherTaxId` (party ID `IE1234567T`, country `IE`, `CompanyID` `IE1234567T` -> `supplier.other_tax_id`, `supplier.vat_id`, no `supplier.ico`, no `supplier.dic`), `TestPaymentMeansCodes` (table 10, 20, 31, 42, 48, 49, 50, 97, 99), `TestStreetJoin` (street only, building only, both), `TestNotIsdoc` (root `Invoice` in another namespace, root `Foo`, garbage bytes -> `ErrNotIsdoc` or a parse error), `TestAnonymousCustomer` (no `buyer.*`), `TestMalformedDateIsSkippedWithIssue`.
   Inline XML uses a helper `wrap(body string) []byte` that adds `<Invoice xmlns="http://isdoc.cz/namespace/2013" version="6.0.2">` plus minimal `DocumentType`, `ID`, `IssueDate`, `LocalCurrencyCode`. Do not edit the test after it is written.
4. Run §6.

## 5. Do not touch

`xmlnode`, `golden`, `packages/`, `apps/`, golden documents (read-only; only the extraction command reads the PDFs). No new dependency (`shopspring/decimal` already approved). Hard rules 1, 4.

## 6. Commands

- `cd backend && go test ./internal/extraction/field/... ./internal/extraction/isdoc/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok
- From the repo root: `python3 scripts/pii_guard.py 2>&1 | tail -30` (if the script needs arguments, read its first 20 lines; if it flags `testdata/isdoc`, STOP and report)

## 7. Acceptance

- [ ] 4/4 golden invoices match their labels on every field of the test; absent DUZP stays absent on the two non-payer invoices
- [ ] No float (`grep -rn "float\|ParseFloat" backend/internal/extraction/isdoc backend/internal/extraction/field | head` is empty)
- [ ] New issue id `EXT_ISDOC_FIELD_INVALID` listed in the report for the orchestrator to add to the M03 catalog

## 8. Stop and ask

Stop if: an ISDOC element differs from the table (report the element and the file); the PII guard flags a fixture; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0166-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/extraction/isdoc/parse.go` and `field/field.go` (ISDOC amounts, DIČ and dates are accepted without LLM or user review; a mapping error here books wrong numbers).

## Owner steps

None.
