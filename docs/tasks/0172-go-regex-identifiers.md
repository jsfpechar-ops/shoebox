# 0172: Go text extractors, part 1: IČO, DIČ and VAT ID, symbols, CZ account, IBAN, BIC

Status: todo
Ticket: GO-36 | Depends on: 0170, 0171 | Base commit: 0c9c758 | Branch: task/0172-go-regex-ids | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the identifier part of M02 4.4.4 (`runRegexExtractors`) to `backend/internal/extraction/textex`: find IČO, DIČ or foreign VAT ID, variable/constant/specific symbols, Czech bank accounts, IBAN and BIC in the text layer, validate each with its checksum, and assign the party (supplier or buyer). Checksums, not the LLM, decide whether an identifier is real; a checksum-invalid value never becomes a candidate.

## 2. Context

- No TypeScript code exists; the spec below is the source (M02 4.4.4). Hard rules: 1 (no tax or rate literal; here: the foreign VAT ID shapes come from the rule `validation.vat_id_patterns` and the bank-code list from `reference.cz_bank_codes`, both **injected**), 4 (never log text), stdlib only (Go `regexp` is RE2: no lookbehind, no backreferences; boundaries are checked in code).
- Input: `Doc{Pages []Page}`, `Page{Number int; Orig string; Folded string; Back []int}` where `Orig` is normalised text, `Folded` and `Back` come from `textlayer.Fold` (0170). Patterns run on `Folded`, except IBAN which runs on `Orig` (case matters). A match yields the quote `Orig[Back[s]:Back[e]]`.
- Context: `Ctx{OwnIco, OwnDic string; VatPatterns map[string]*regexp.Regexp; BankCodes map[string]bool}`.
- Confidence integers: see each row. Output type `Result{Fields []field.Candidate; Ambiguous []field.Candidate}`; `Ambiguous` holds candidates that could not be assigned to a party (`FieldKey` `ico.candidate`, `dic.candidate`, `vat_id.candidate`).
- Extractors (patterns are on folded text; `\s` is ASCII whitespace there):
  1. **IČO**: `\bico?\b\s*[:.]?\s*(\d{2}\s?\d{3}\s?\d{3}|\d{6,8})` (this also matches the folded `IC`; `ico?` means `ic` with an optional `o`). Rejected when the 25 characters before the match contain any of `ubytovani`, `objednav`, `zakaznick`, `klient`, `pod cislem`, `registr`, `cislo uctu`. Remove spaces, left-pad to 8 digits with zeros, validate mod 11 (`s = sum d_i*(8-i) for i=0..6; r = s mod 11; c = 1 if r==0, 0 if r==1, else 11-r; valid iff c == d_7`); invalid -> dropped. Conf 97.
  2. **DIČ / VAT ID**: `\b(?:dic|vat(?:\s?(?:id|no\.?|number|reg\.?\s?no\.?))?|ic dph|tax id|ust-?id(?:nr)?|btw)\b\s*[:.]?\s*([a-z]{2}\s?[0-9a-z]{2,13})`; upper-case, remove spaces. `CZ` + 8 digits: valid iff the 8 digits pass the IČO mod 11 -> `dic`, conf 95. `CZ` + 9 digits: shape only -> `dic`, conf 85. `CZ` + 10 digits: valid iff the 10-digit number mod 11 is 0, or mod 11 is 10 with last digit 0 (`[verify]` against the DIČ rule for natural persons) -> `dic`, conf 95; invalid -> dropped. `CZ699` + 7 digits: accepted unchecked, conf 85. Any other country: the value (without spaces) must match `VatPatterns[country]` (map key = the 2-letter prefix; the pattern is anchored over the whole value) -> `vat_id`, conf 85; no pattern for the country -> dropped.
  3. **Symbols**: `\b(?:vs|var\.?\s*symbol|variabilni\s+symbol)\b\s*[:.]?\s*(\d{1,10})\b`; constant: `ks|konst\.?\s*symbol|konstantni\s+symbol`; specific: `ss|spec\.?\s*symbol|specificky\s+symbol` (same tail). First match per symbol in page order wins. Fields `document.variable_symbol`, `document.constant_symbol`, `document.specific_symbol`. Conf 95.
  4. **CZ account**: `(?:(\d{1,6})-)?(\d{2,10})\s?/\s?(\d{4})` with code-checked boundaries: the character before the match is not a digit and not `-`; the character after is not a digit (this replaces the spec's `(?<![\d-])` and `(?!\d)`). Validation: prefix (if present) and number each pass the mod-11 check with weights, right-aligned (rightmost digit first): `1,2,4,8,5,10,9,7,3,6` (i.e. `sum(digit * weight) mod 11 == 0`); the number part has at least 2 non-zero digits; the bank code is in `Ctx.BankCodes`. Fields `payment.account_number` (`prefix-number` or `number`) and `payment.bank_code`. Conf 97 when a label `ucet|account|bankovni spojeni|c\. ?u\.` appears on the same row or the row above (rows = lines of the page text), else 80.
  5. **IBAN**: on `Orig`: `\b([A-Z]{2}\d{2}(?:\s?[A-Z0-9]{4}){2,7}(?:\s?[A-Z0-9]{1,3})?)\b`; remove spaces; country length table `CZ 24, SK 24, DE 22, IE 22, NL 18, AT 20, PL 28, GB 22, FR 27, IT 27, ES 24, BE 16, LU 20, HU 28, CH 21` (`[verify]` against the SWIFT IBAN registry; put it in a clearly named Go `var`); mod 97: move the first 4 characters to the end, map letters to 10..35, the number mod 97 must be 1 (compute with `math/big` or by chunks; **no float**). Known country with the wrong length, or checksum failure -> dropped. Unknown country with a valid mod 97 -> kept with conf 90. Valid known country -> conf 98. Field `payment.iban`.
  6. **BIC**: `\b(?:bic|swift)\b\s*[:.]?\s*([a-z]{6}[a-z0-9]{2}(?:[a-z0-9]{3})?)` -> upper-case, `payment.bic`, conf 90.
- **Party assignment** (IČO, `dic`, `vat_id`): a value equal to `OwnIco` / `OwnDic` -> `buyer.ico` / `buyer.dic`. Of the remaining distinct valid values, exactly one -> `supplier.*`; more than one -> no winner: all go to `Ambiguous` with their quotes. A foreign `vat_id` equal to nothing known follows the same rule (`supplier.vat_id` / `buyer.vat_id` only by equality with `OwnDic`).
- Every candidate: `Source = field.SrcPDFText`, `Page`, `Raw` = the quote (at most 120 characters).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/textex/ids.go | create | checksums and extractors |
| backend/internal/extraction/textex/ids_test.go | create | tests (step 1) |

## 4. Steps

1. `ids_test.go` first (package `textex`). Helper `doc(texts ...string) Doc` builds pages with `textlayer.Fold`. Fixed test context: `OwnIco "21737959"`, `OwnDic "CZ7801011229"`, `VatPatterns` for `IE: ^IE\d{7}[A-Z]{1,2}$`, `NL: ^NL\d{9}B\d{2}$`, `DE: ^DE\d{9}$`, `SK: ^SK\d{10}$`, `AT: ^ATU\d{8}$`, `BankCodes` = `{"0100","0300","0800","2010"}`. Tests:
   - Checksums: `icoValid`: `27082440`, `20861176`, `21737959`, `23945125`, `12345679` true; `12345678` false. `czAccountValid`: `19`/`2000145399` true, `123457` true, `1234567890` false, number `0000000001`-style with only one non-zero digit false. `ibanValid`: `CZ6508000000192000145399`, `CZ6003000000000274082111`, `DE89370400440532013000`, `CZ7001000000000000123457` true; the first with the last digit changed false. `dicValid`: `CZ27082440`, `CZ8203142695` (10 digits, mod 11 = 0), `CZ7801011229`, `CZ6990000001` (699 prefix) true; `CZ27082441`, `CZ1234567890` false.
   - Extraction table over small texts: `"IČO: 20861176"` and `"IC 20 86 11 76"` and `"Ičo:20861176"` -> supplier ico `20861176`; `"IČO 1234567"`? (7 digits, left-padded to `01234567`, check digit result: compute in the test with the same function and expect drop or keep accordingly); `"Ubytování IČO 20861176"` (the word `ubytovani` within 25 characters before) -> dropped; `"Pod číslem IČO 20861176"` -> dropped.
   - Party: text with `IČO 20861176` and `IČO 21737959` -> `supplier.ico 20861176`, `buyer.ico 21737959`; text with three different valid IČO and no own one -> `Ambiguous` has 3, `Fields` has no `supplier.ico`; the own IČO only -> `buyer.ico` only.
   - DIČ: `"DIČ: CZ 8203142695"` -> `supplier.dic CZ8203142695` conf 95; `"VAT ID: IE 1234567T"` -> `supplier.vat_id IE1234567T` conf 85; `"VAT ID: XX123456"` (no pattern) -> dropped; `"DIČ CZ27082441"` -> dropped; `"IČ DPH: SK2020123456"` -> `supplier.vat_id` (pattern `SK\d{10}`).
   - Symbols: `"Variabilní symbol 260807"`, `"VS: 260807"`, `"Var. symbol: 12"`, `"Konstantní symbol 0308"`, `"SS 99"`; 11 digits -> not matched; two VS in the text -> the first.
   - Account: `"Bankovní účet 274082111/0300"` -> number `274082111`, bank `0300`, conf 97 (label on the same row); `"19-2000145399/0800"` -> `19-2000145399`, conf 80 (no label); label on the row above gives 97; bank code not in the list (`1234`) -> dropped; `"x12345/0100"`? (a letter before is fine, boundary is only digit and `-`) -> kept if valid; `"1234567890123/0100"` boundary: preceded by a digit inside a longer number -> not matched as a shorter account.
   - IBAN: `"IBAN: CZ60 0300 0000 0002 7408 2111"` -> `payment.iban CZ6003000000000274082111` conf 98; one digit changed -> dropped; `"DE89 3704 0044 0532 0130 00"` kept; `"LT121000011101001000"` (unknown country in the table, valid mod 97) -> conf 90 (verify the checksum by hand in the test comment); lower-case `cz65...` not matched.
   - BIC: `"BIC: CEKOCZPPXXX"` and `"SWIFT GIBACZPX"` upper-cased.
   - `TestGoldenInvoice`: `pdftools.Poppler{}` text of `Faktura_260807.pdf` (page 1) through `Fold` -> `supplier.ico 20861176`, `buyer.ico 21737959`, `supplier.dic CZ8203142695`, `document.variable_symbol 260807`, `payment.account_number 274082111`, `payment.bank_code 0300`; `buyer.dic` absent (the buyer prints no DIČ).
   API (exact): `type Page struct{ Number int; Orig, Folded string; Back []int }`; `type Doc struct{ Pages []Page }`; `type Ctx struct{ OwnIco, OwnDic string; VatPatterns map[string]*regexp.Regexp; BankCodes map[string]bool }`; `type Result struct{ Fields, Ambiguous []field.Candidate }`; `func Identifiers(d Doc, c Ctx) Result`; helpers `icoValid(string) bool`, `dicValid(string) bool`, `czAccountValid(prefix, number string) bool`, `ibanValid(string) (known bool, ok bool)`.
2. Implement `ids.go` until the tests pass; do not edit the test.
3. Run §6.

## 5. Do not touch

`textlayer`, `numparse`, `field`, `packages/`. No dependency. Hard rule 1: `grep -n 'CZ"\|"CZ' ids.go` may show only the `CZ` prefix logic; no VAT rate or limit.

## 6. Commands

- `cd backend && go test ./internal/extraction/textex/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] All tests pass without skips, including the golden invoice (real poppler)
- [ ] Invalid checksums are never in `Fields` or `Ambiguous`
- [ ] No float (`math/big` or integer chunks only)

## 8. Stop and ask

Stop if: a golden value differs (report which and the quote's first 40 characters); the natural-person DIČ rule needs a different formula; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0172-report.md`, 600 tokens at most, as in 0100, plus the `[verify]` notes (DIČ natural person, IBAN lengths).

## Risk list

`backend/internal/extraction/textex/ids.go` (identifiers drive partner matching, registry lookups and the unreliable-payer check).

## Owner steps

None.
