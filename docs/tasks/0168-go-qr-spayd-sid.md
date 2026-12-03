# 0168: Go QR payload parser (SPAYD QR Platba, SID QR Faktura, QR Platba+F)

Status: todo
Ticket: GO-32 | Depends on: 0166 | Base commit: 0c9c758 | Branch: task/0168-go-qr-payload | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Parse the text of a decoded QR code into field candidates: Czech QR Platba (`SPD*1.0*...`), QR Faktura (`SID*1.0*...`) and QR Platba+F (a SID inside the `X-INV` key of an SPD), with CRC32 checking. Image decoding is brief 0174; this brief is pure text. QR data is the second most trusted source after ISDOC (it carries amount, IBAN, symbols and, for SID, the VAT breakdown).

## 2. Context

- Spec (M02 4.3 and `research/registries-and-formats.md` section 5, `[O]` unless marked), copied:
  - Dispatch by prefix: `SPD*` SPAYD; `SID*` SID; `BCD\n` EPC (**disabled**: return kind `ignored` and no fields; `[verify EPC069-12 line layout]` is a later task); anything else (URLs, EET/FIK, loyalty codes) -> kind `ignored`, no error.
  - Syntax: split on `*`; part 0 is the header (`SPD` or `SID`), part 1 the version (`1.0`; accept any `1.x`, else `ErrUnsupportedVersion`); every other part is `KEY:VALUE` (split at the **first** `:`; keys are `[A-Z0-9-]+`); a part without `:` is ignored; values are URL-decoded (`%2A` -> `*`, `%20`, UTF-8 percent sequences; a bad escape keeps the raw text); empty trailing parts ignored.
  - `CRC32` (8 hex digits, case-insensitive on input): recompute = CRC-32 (IEEE, `hash/crc32`) over the UTF-8 bytes of the text `<HEADER>*<VERSION>` followed by, for every attribute except `CRC32` **sorted by key then by value** (byte order), `*KEY:VALUE` with the value exactly as it appears in the payload (still percent-encoded), written as 8 uppercase hex digits. `[verify]` against the ČBA spec PDF (`https://qr-platba.cz/wp-content/uploads/1645-standard-qr-v1-2-cerven-2021.pdf`): whether a trailing `*` is part of the checksummed text; the vectors below use no trailing `*`. Mismatch -> the whole payload is discarded: no fields, `Issue{EXT_QR_CRC_INVALID, info}`.
  - Confidence: 99 with a valid CRC, 96 without a CRC (integers, source `qr`).
  - Amounts: dot decimal (`field.Dec`), dates `YYYYMMDD` -> `YYYY-MM-DD` after a real-date check (invalid: skip and `Issue{EXT_QR_FIELD_INVALID, info, params key}`, new id, list it in the report).
  - SPAYD keys -> field keys: `ACC` (`IBAN` or `IBAN+BIC`) -> `payment.iban`, `payment.bic`; `ALT-ACC` -> `payment.alt_accounts` (raw text); `AM` -> `totals.amount_due`; `CC` -> `currency`; `DT` -> `dates.due_date`; `X-VS`, `X-KS`, `X-SS` -> `document.variable_symbol`, `document.constant_symbol`, `document.specific_symbol`; `RN` -> `qr.payee_name` (fields only; never a supplier-name winner); `MSG` -> `qr.message`; `X-INV` -> decode as SID (below) and append its fields.
  - SID keys: `ID` -> `document.number`; `DD` -> `dates.issue_date`; `AM` -> `totals.amount_due`; `TP` (`1` RPDP, `2` mixed; `0` none) -> `flags.reverse_charge_qr` = `"rpdp"`/`"mixed"` (nothing for 0); `TD` -> `qr.td` and a hint: `0` `not_tax_document`, `1` class `received_credit_note`, `2` class `received_advance_tax_doc`, `9` tax document (`full_tax_document`); other values: no hint; `SA` -> `qr.settles_advances` (`true`/`false`); `MSG` -> `qr.subject`; `ON` -> `document.order_number`; `VS` -> `document.variable_symbol`; `VII` -> `supplier.dic`; `INI` -> `supplier.ico`; `VIR` -> `buyer.dic`; `INR` -> `buyer.ico`; `DUZP` -> `dates.duzp`; `DPPD` -> `dates.dppd`; `DT` -> `dates.due_date`; `CC` -> `currency`; `FX`/`FXA` -> `fx.rate_printed` (`Value` = FX, `Raw` = `FX/FXA`; no division); `ACC` -> `payment.iban`/`payment.bic`; `TB0`+`T0`, `TB1`+`T1`, `TB2`+`T2` -> a `field.RecapRow` each, whose rate is looked up through an injected resolver (below); `NTB` -> a `RecapRow{RatePct:"0", Base:<NTB>, Vat:"0"}` flagged in `Raw` as `none` (vat_rate_type `none` is the merge's job).
  - **Rates are never typed here** (hard rule 1): `type RateResolver func(slot int, date string) (ratePct string, ok bool)` with slot 0 = standard, 1 = first reduced, 2 = second reduced, `date` = `DUZP` if present else `DD`. The caller passes a resolver built from `packages/domain/rules` data (0103's Go loader). A slot with no rate -> `Issue{EXT_UNKNOWN_VAT_RATE, warning}` and the row is kept with `RatePct:""`. Tests use a fake resolver (`0 -> "21"`, `1 -> "12"`, `2 -> no rate`).
  - Several SPD/SID symbols on one document whose `AM` differ: all their amount candidates (`totals.*`, recap rows) are dropped and `Issue{EXT_QR_MULTIPLE, warning}` is added (implemented by `Combine`).
- Rules: no float; stdlib only (`hash/crc32`, `net/url`, `time`, `sort`); never log payloads (they contain IBANs).
- CRC test vectors (computed by the brief author with the rule above):
  - `V1` = `SPD*1.0*ACC:CZ6508000000192000145399*AM:480.50*CC:CZK*CRC32:6A47C63B*MSG:Faktura 2026001*X-VS:1234567890` (valid)
  - `V1bad` = same text with `X-VS:1234567891` and the same CRC `6A47C63B` (the valid CRC for `...891` is `1D40F6AD`)
  - `V2` (SID) = `SID*1.0*AM:12960.84*DD:20260912*DT:20260926*DUZP:20260831*ID:260807*INI:20861176*INR:21737959*MSG:Sprava pronajmu*T0:2249.40*TB0:10711.44*VII:CZ8203142695*VS:260807*CRC32:596C2023`
  - `V3` (QR Platba+F, valid CRC) = `SPD*1.0*ACC:CZ6003000000000274082111*AM:12960.84*CC:CZK*DT:20260926*X-INV:SID%2A1.0%2AID:260807%2ADD:20260912%2ADUZP:20260831%2AINI:20861176%2AVII:CZ8203142695%2AT0:2249.40%2ATB0:10711.44*X-VS:260807*CRC32:3A7D3167`
  These vectors use identifiers already in the repo's PII allowlist or fictional ones (`CZ8203142695` is the synthetic DIČ of the fictional property manager).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/qr/payload.go | create | `Parse`, `Combine`, types |
| backend/internal/extraction/qr/payload_test.go | create | tests (step 1) |

## 4. Steps

1. Write `payload_test.go` first (package `qr`):
   - `TestV1Spayd`: fields `payment.iban == CZ6508000000192000145399`, no `payment.bic`, `totals.amount_due == 480.50`, `currency == CZK`, `qr.message == Faktura 2026001`, `document.variable_symbol == 1234567890`; every candidate `Source == qr`, `Conf == 99`; kind `spayd`.
   - `TestCrcMismatchDiscards`: `V1bad` -> no fields, one issue `EXT_QR_CRC_INVALID`; the same payload without the `CRC32` attribute parses with `Conf == 96`.
   - `TestSidV2`: `document.number 260807`, `dates.issue_date 2026-09-12`, `dates.duzp 2026-08-31`, `dates.due_date 2026-09-26`, `supplier.dic CZ8203142695`, `supplier.ico 20861176`, `buyer.ico 21737959`, `totals.amount_due 12960.84`, `qr.subject Sprava pronajmu`, one recap row `{RatePct "21", Base "10711.44", Vat "2249.40"}` (fake resolver), hint `taxDocStatus full_tax_document` is absent (TD not given), kind `sid`.
   - `TestPlatbaPlusF`: `V3` yields the SPAYD fields (`payment.iban CZ6003000000000274082111`, `dates.due_date 2026-09-26`) and the SID fields (`document.number 260807`, recap row), kind `spayd`, and `X-INV` itself is not a field.
   - `TestSidTD` (0, 1, 2, 9, 5 -> hints/none), `TestSidTP` (0, 1, 2), `TestIbanWithBic` (`ACC:CZ6508000000192000145399+GIBACZPX` -> iban and bic), `TestInvalidDateSkipped` (`DT:20261340` -> no `dates.due_date`, issue), `TestUnknownRateSlot` (TB2 -> issue, row with empty rate), `TestIgnored` (`https://example.com/x`, `BCD\n001\n...`, empty string -> kind `ignored`, no error), `TestUnsupportedVersion` (`SPD*2.0*...`), `TestPercentDecoding` (`MSG:A%2AB%20C%C5%BE` -> `A*B Cž`), `TestCrcUsesEncodedValues` (a payload with `%2A` in a value and its CRC computed in the test with `hash/crc32` the same way, valid).
   - `TestCombineDifferentAmounts`: two parsed SPDs with `AM` 100.00 and 200.00 -> `Combine` drops both `totals.amount_due`, keeps other fields, issue `EXT_QR_MULTIPLE`; two with the same `AM` -> nothing dropped.
   API (exact): `type Kind string` (`spayd`, `sid`, `ignored`); `type Result struct{ Kind Kind; Fields []field.Candidate; Recap []field.RecapRow; Hints field.Hints; Issues []field.Issue }`; `type RateResolver func(slot int, date string) (string, bool)`; `var ErrUnsupportedVersion = errors.New("qr: unsupported version")`; `func Parse(payload string, rates RateResolver) (*Result, error)`; `func Combine(results []*Result) ([]*Result, []field.Issue)`. Do not edit the test after it is written.
2. Write `payload.go`. Run §6.

## 5. Do not touch

`field`, `isdoc`, `packages/`. No dependency. Hard rules 1 (no rate literal in code: `grep -n '"21"\|"12"' backend/internal/extraction/qr/payload.go` must be empty), 4.

## 6. Commands

- `cd backend && go test ./internal/extraction/qr/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] V1, V2, V3 parse with valid CRC; V1bad is discarded
- [ ] No VAT rate literal in `payload.go`
- [ ] The `[verify]` on the CRC input (trailing `*` or not) is recorded in the report: say whether the spec PDF could be read

## 8. Stop and ask

Stop if: a CRC vector does not validate with the stated rule (re-check your sort first, then report the computed value); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0168-report.md`, 600 tokens at most, as in 0100, plus the `[verify]` finding and the new issue id.

## Risk list

`backend/internal/extraction/qr/payload.go` (QR amount and IBAN are trusted without review when they agree with the text; they are also used for payment suggestions in M07).

## Owner steps

None.
