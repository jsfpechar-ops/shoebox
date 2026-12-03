# 0167: Go ISDOC parser, part 2: lines, VAT recap, type hints, ISDOCX, XSD hook, attachment choice

Status: todo
Ticket: GO-31 | Depends on: 0166 | Base commit: 0c9c758 | Branch: task/0167-go-isdoc-rest | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Finish the ISDOC stage: invoice lines, the VAT recap (TaxSubTotal), document-type and VATApplicable hints, unzipping `.isdocx`, choosing among several candidate attachments, and an optional XSD validation hook (via `xmllint`, which the repo already shells out to). PDF attachment extraction is brief 0169 (it needs the PDF tools wrapper); here discovery works on already extracted `(name, bytes)` pairs.

## 2. Context

- Rules as in 0166 (amounts are decimal strings, no float, stdlib + `xmlnode` + `shopspring/decimal`; no document content in logs). Read `backend/internal/extraction/isdoc/parse.go` and `field/field.go` first (their exported names: `grep -n "^func \|^type " ...`).
- Add to `field` (exact), used by this and later briefs:

```go
// Line is one document line as read from a source. Amount strings are decimals.
type Line struct {
	Position          int    `json:"position"`
	SourceID          string `json:"sourceId,omitempty"`
	Description       string `json:"description,omitempty"`
	Code              string `json:"code,omitempty"`
	Quantity          string `json:"quantity,omitempty"`
	Unit              string `json:"unit,omitempty"`
	UnitPrice         string `json:"unitPrice,omitempty"` // net
	Net               string `json:"net,omitempty"`
	Vat               string `json:"vat,omitempty"`       // CZK documents only
	VatCzk            string `json:"vatCzk,omitempty"`    // foreign-currency documents
	Gross             string `json:"gross,omitempty"`
	VatRatePct        string `json:"vatRatePct,omitempty"`
	VatApplicable     string `json:"vatApplicable,omitempty"` // "true" | "false" | ""
	LocalReverseCharge bool  `json:"localReverseCharge,omitempty"`
}

// RecapRow is one printed VAT summary row. Base and Vat are in CZK on a CZK document; on a
// foreign-currency document they are the CZK recap and BaseForeign/VatForeign the document-currency one.
type RecapRow struct {
	RatePct     string `json:"ratePct"`
	Base        string `json:"base"`
	Vat         string `json:"vat"`
	Gross       string `json:"gross,omitempty"`
	BaseForeign string `json:"baseForeign,omitempty"`
	VatForeign  string `json:"vatForeign,omitempty"`
}

// Hints are classification hints from a deterministic source; M01 owns the class, M02 never overrides it.
type Hints struct {
	DocClass       string `json:"docClass,omitempty"`      // received_invoice, received_credit_note, ...
	TaxDocStatus   string `json:"taxDocStatus,omitempty"`  // full_tax_document, not_tax_document, simplified_tax_document
	CorrectionKind string `json:"correctionKind,omitempty"` // "debit" for ISDOC type 3
}
```
  and extend `isdoc.Result` with `Lines []field.Line; Recap []field.RecapRow; Hints field.Hints` (append the fields; do not reorder).
- Mapping (M02 4.2):
  - `InvoiceLines/InvoiceLine[i]`: `Position = i+1`; `ID` -> `SourceID`; `InvoicedQuantity` (+ `@unitCode`) -> `Quantity`, `Unit`; `LineExtensionAmount(Curr)` -> `Net`; `LineExtensionTaxAmount` -> `Vat` on a CZK document, `VatCzk` on a foreign one (it has no `Curr` variant); `LineExtensionAmountTaxInclusive(Curr)` -> `Gross`; `UnitPrice` -> `UnitPrice` (the net unit price; the Curr variant `UnitPriceCurr` does not exist: use `UnitPrice`); `ClassifiedTaxCategory/Percent` -> `VatRatePct`; `ClassifiedTaxCategory/VATApplicable` -> `VatApplicable`; `ClassifiedTaxCategory/LocalReverseChargeFlag` (`true`) -> `LocalReverseCharge`; `Item/Description` -> `Description`; `Item/SellersItemIdentification/ID` -> `Code`. A document is foreign when `ForeignCurrencyCode` is present; then `Curr` variants (`LineExtensionAmountCurr`, `LineExtensionAmountTaxInclusiveCurr`) carry the document currency. An empty element means absent (empty string).
  - Recap: `TaxTotal/TaxSubTotal[k]`: `TaxCategory/Percent` -> `RatePct`; CZK document: `TaxableAmount` -> `Base`, `TaxAmount` -> `Vat`, `TaxInclusiveAmount` -> `Gross`; foreign document: `TaxableAmount`/`TaxAmount` (CZK) -> `Base`/`Vat`, `TaxableAmountCurr`/`TaxAmountCurr` -> `BaseForeign`/`VatForeign`, `TaxInclusiveAmountCurr` -> `Gross`.
  - Hints: `DocumentType` 1 -> `received_invoice` / `full_tax_document`; 2 -> `received_credit_note`; 3 -> `received_credit_note` + `CorrectionKind "debit"`; 4 -> `received_proforma` / `not_tax_document`; 5 -> `received_advance_tax_doc`; 6 -> `received_credit_note`; 7 -> `received_receipt` / `simplified_tax_document`; unknown type -> no hint and `Issue{EXT_ISDOC_FIELD_INVALID, info, path: DocumentType}`. `VATApplicable == false` forces `TaxDocStatus = not_tax_document`. Direction (`issued_*`) is decided by the merge step, not here.
  - Credit notes (types 2, 3, 6): the parser keeps the **printed** values; the sign convention is the merge's job (04 section 3). Do not negate anything here.
- Attachment choice (`research/registries-and-formats.md 7.5`, M02 4.2): candidates are attachments whose name matches `(?i)\.isdoc$`, else `(?i)\.xml$` whose root element is `Invoice` in namespace `http://isdoc.cz/namespace/2013`. Several -> the one whose `ID` equals the document number read from the PDF text layer (passed in, may be empty), else the first; more than one candidate -> `Issue{EXT_ISDOC_MULTIPLE, info}`.
- ISDOCX: a ZIP (stored or deflate, no encryption); `manifest.xml` (namespace `http://isdoc.cz/namespace/2013/manifest`) has `<maindocument filename="x.isdoc"/>`; fallback: the first root-level `*.isdoc`. Cap the unzipped size at 20 MiB (zip bomb) and refuse entries whose name contains `..` or starts with `/`.
- XSD: a `Validator` interface; an `xmllint` implementation that pipes the XML on stdin: `xmllint --noout --schema <xsd> -`. A failure never stops parsing: `Issue{EXT_ISDOC_SCHEMA_INVALID, info}` and parsing continues. The signature (`dsig`) is not verified in the MVP. The real `isdoc-invoice-6.0.2.xsd` is not in the repo (owner step); tests use a tiny XSD of their own.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/field/field.go | edit | append `Line`, `RecapRow`, `Hints` (anchor: `grep -nF "func Dec(" ...`) |
| backend/internal/extraction/isdoc/parse.go | edit | lines, recap, hints (extend `Result`) |
| backend/internal/extraction/isdoc/discover.go | create | `Candidate`, `Select`, `FromISDOCX` |
| backend/internal/extraction/isdoc/xsd.go | create | `Validator`, `Xmllint`, `ParseValidated` |
| backend/internal/extraction/isdoc/rest_test.go | create | tests (step 3) |
| backend/internal/extraction/isdoc/testdata/mini.xsd | create | tiny schema for the hook test |

## 4. Steps

1. Append the `field` types (exact text above). `go build ./internal/extraction/field/`.
2. Extend `parse.go` (anchor: `grep -nF "type Result struct" ...`; not found -> STOP) with lines, recap and hints per section 2.
3. Write `rest_test.go`, then `discover.go` and `xsd.go`. Tests:
   - `TestGoldenLinesAndRecap`: the four fixtures (labels via `golden.Load`): number of lines equals `len(label.Lines)` (if it does not, STOP and report the file and both counts); the sum of `Gross` over lines equals `Totals.Gross` (`decimal`); for `faktura_260807` and `faktura_260907` the recap has one row with `RatePct` `21`, `Base` and `Vat` numerically equal to the label `vat_summary`; for the two non-payer invoices `Hints.TaxDocStatus == "not_tax_document"` (VATApplicable false) or the recap is empty (report which).
   - `TestHintsByDocumentType` (table 1..7, 8 -> issue), `TestVatApplicableFalseWins`, `TestForeignLineAndRecapUseCurr` (inline XML: EUR document, line with `LineExtensionAmountCurr` 100.00, `LineExtensionAmount` 2433.50, `LineExtensionTaxAmount` 511.04; recap with Curr values), `TestLocalReverseCharge`, `TestEmptyLineElementsAreAbsent`.
   - `TestSelectPicksByDocumentNumber` (three attachments: two `.isdoc` with IDs `A1`, `B2`, one `readme.txt`; doc number `B2` -> second; empty number -> first; `EXT_ISDOC_MULTIPLE` issued), `TestSelectXmlNeedsInvoiceRoot` (`x.xml` with root `Invoice` in the ISDOC namespace accepted; root `Order` rejected; wrong namespace rejected), `TestSelectNone`.
   - `TestISDOCX`: build a zip in memory with `manifest.xml` naming `main.isdoc` plus two other `.isdoc` -> main chosen; manifest missing -> first root-level `.isdoc`; entry named `../evil.isdoc` ignored; a corrupt zip -> error; a 25 MiB entry -> error (generate it in memory, deflate compresses it small).
   - `TestXsdHook`: a `stubValidator` returning an error -> parse result still has fields plus `EXT_ISDOC_SCHEMA_INVALID`; with `Xmllint` and `testdata/mini.xsd` (an XSD that requires an `Invoice` element with a child `ID`; write it yourself, 10 lines) valid XML passes, invalid XML yields the issue; `if _, err := exec.LookPath("xmllint"); err != nil { t.Fatal("xmllint is required") }` (CI installs it: `libxml2-utils`; if it is missing, STOP and report, do not skip).
   API (exact): `type Candidate struct{ Name string; Data []byte }`; `func Select(cands []Candidate, docNumber string) (*Candidate, []field.Issue)`; `func FromISDOCX(zipData []byte) ([]byte, error)`; `type Validator interface{ Validate(xml []byte) error }`; `type Xmllint struct{ Bin, XSD string }` (Bin default `xmllint`); `func ParseValidated(data []byte, v Validator) (*Result, error)`.
4. Run §6.

## 5. Do not touch

`xmlnode`, `golden`, `packages/`. No new dependency. Hard rules 1, 4. Do not commit the real ISDOC XSD.

## 6. Commands

- `cd backend && go test ./internal/extraction/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] Golden lines and recap tests pass; line counts and gross sums match the labels for all four
- [ ] No test skipped (xmllint present)
- [ ] No float; ISDOCX size cap and path check covered by tests

## 8. Stop and ask

Stop if: a golden line count or sum differs from the label (report file, counts, sums); the shape of a golden recap differs from section 2; `xmllint` missing; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0167-report.md`, 600 tokens at most, as in 0100, plus whether the non-payer invoices have a recap.

## Risk list

`backend/internal/extraction/isdoc/parse.go`, `discover.go` (zip handling parses untrusted input: size cap and path check).

## Owner steps

1. Approve vendoring the public ISDOC schema `isdoc-invoice-6.0.2.xsd` (from isdoc.cz) into `testdata/xsd/` and add a line to decisions.md; a later small brief then switches the golden tests to the real schema. Optional for this brief.
