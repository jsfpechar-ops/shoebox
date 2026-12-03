# 0174: Go QR image decoding (PDF pages and raster files) into payload text

Status: todo
Ticket: GO-38 | Depends on: 0168, 0169 | Base commit: 0c9c758 | Branch: task/0174-go-qr-image | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Read QR codes from a document: render the first two and the last page of a PDF (or take a PNG/JPEG file), decode every QR symbol, and hand the payload texts to the parser of 0168. This is the stage that turns the "QR Platba" printed on Czech invoices into an amount, IBAN and symbols without any LLM.

## 2. Context

- **Owner decision required first (rule 7).** `grep -n "gozxing" docs/context/decisions.md | head -3`. No line -> STOP: "needs owner decision: Go dependency `github.com/makiuchi-d/gozxing` (pure-Go port of ZXing, Apache-2.0) for QR decoding". TypeScript's plan was `zxing-wasm`; there is no QR decoder in the Go standard library. With the line present: `cd backend && go get github.com/makiuchi-d/gozxing@latest`, then write the exact resolved version in `go.mod` and in your report. Nothing else may be added.
- Spec (M02 4.3): pages = first 2 and last page of the document's page range (at most 3, deduplicated); PDFs rendered at 150 DPI grayscale (`pdftools.Tools.RenderPNG`, 0169); if **no symbol** is found on a page whose text contains `qr platba`, `qr faktura` or `spayd` (folded text, `textlayer.Fold`), re-render that page at 300 DPI. Raster inputs (PNG/JPEG files): the image as is, and a copy scaled so that the long edge is 1600 px (nearest-neighbour or bilinear, stdlib `image/draw` only; never upscale). EXIF rotation is **not** handled (stdlib has no EXIF reader): list this limitation in the report. Decoder options: QR code only, try harder, up to 4 symbols per image (`github.com/makiuchi-d/gozxing/multi/qrcode` `NewQRCodeMultiReader` with hint `DecodeHintType_TRY_HARDER`; keep the first 4 results).
- Output: `Symbol{Page int; Text string}` per decoded symbol (position/bbox is not returned in this brief; list it as a gap), de-duplicated by text. Texts are payloads that contain IBANs: never log them (rule 4); the function returns them, callers pass them to `qr.Parse`.
- Wiring function: `func Extract(ctx, tools pdftools.Tools, pdf []byte, firstPage, lastPage int, pageTexts map[int]string) ([]Symbol, error)` and `func FromImage(data []byte) ([]Symbol, error)` for PNG/JPEG (register `image/jpeg` and `image/png` decoders; a GIF/WebP -> error `ErrUnsupportedImage`). Limits: refuse an image above 40 megapixels before decoding (`image.DecodeConfig`).
- The golden PDFs `Faktura_260807.pdf`, `Faktura_260907.pdf` (QR Platba), `Faktura_2026091_Havranek M.pdf`, `Faktura_2026098_Havranek M.pdf` (QR Platba+F; the second carries a DUZP that the text does not) are expected to contain a QR code (see `testdata/golden-v1/README.md`). **Decoding them with gozxing is unverified at the time of writing**: if a code does not decode at 150 and 300 DPI, STOP and report which; do not weaken the test.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/go.mod, backend/go.sum | edit | the one dependency, version pinned |
| backend/internal/extraction/qr/image.go | create | `Symbol`, `Extract`, `FromImage` |
| backend/internal/extraction/qr/image_test.go | create | tests (step 2) |

## 4. Steps

1. Check the decisions line, add the dependency, `cd backend && go build ./... 2>&1 | tail -30`.
2. `image_test.go` first (package `qr`, external test data under `../../../../testdata/golden-v1/docs/`). Tests:
   - `TestGoldenQRCodesDecode`: for each of the four PDFs, `Extract(ctx, pdftools.Poppler{}, pdf, 1, pages, pageTexts)` (page texts from `Poppler.Text`, keyed by page number, folded by the function itself) returns at least one symbol whose text starts with `SPD*1.0*`; feed each symbol to `Parse(text, fakeRates)` (0168): `CRC32` valid or absent, `totals.amount_due` equals the label gross of that document (`golden.Load`; numeric `decimal.Equal`), `payment.iban` present. For the two Havranek invoices (QR Platba+F) the parse also yields `document.number` equal to the label number. For `Faktura_2026098_Havranek M.pdf`, the SID part carries `dates.duzp`; assert that it is present and print its value in the report (the label has no DUZP because the text has none: this is the "QR carries a DUZP the text does not" case; the merge brief decides).
   - `TestRenderedAt300OnlyWhenHinted`: a `pdftools.Fake`-style stub (a small local type implementing `pdftools.Tools`) whose `RenderPNG(page, 150)` returns a blank white PNG and whose `RenderPNG(page, 300)` returns a real page rendered once at test start with `Poppler.RenderPNG` from `Faktura_260807.pdf`. With page text containing `QR Platba` the stub sees DPI 150 then 300 (once) and a symbol is returned; with page text lacking the hint it sees only 150 and no symbol is returned.
   - `TestPageSelection`: pages 1..5 -> pages 1, 2, 5 rendered; 1..2 -> 1, 2; 1..1 -> 1 (fake counts calls).
   - `TestFromImageRaster`: render page 1 of `Faktura_260807.pdf` at 150 DPI with `Poppler.RenderPNG`, then `FromImage(png)` -> the same symbol text as `Extract`; JPEG round trip via `image/jpeg.Encode` at quality 90 still decodes; a 100x100 white PNG -> no symbols and no error; `[]byte("not an image")` -> error; a GIF header -> `ErrUnsupportedImage`; an image declared 10000x10000 (craft a PNG header with `image.DecodeConfig` limits using a generated 1x1 file is not enough: build a valid 8-bit gray PNG of 7000x7000 with `png.Encode` of a `image.NewGray`, 49 MP, and expect the megapixel refusal; it compresses to a few KB).
   - `TestDedup`: two pages with the same code -> one symbol.
3. Implement `image.go` until the tests pass; do not edit the test.
4. Run §6.

## 5. Do not touch

`payload.go`, `pdftools`, `packages/`. Only the one dependency. Hard rule 4: no payload in logs or error texts.

## 6. Commands

- `cd backend && go test ./internal/extraction/qr/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok
- `cd backend && grep -n "gozxing" go.mod | head -3` -> exactly one require line

## 7. Acceptance

- [ ] All four golden PDFs yield an SPD symbol whose amount equals the label gross
- [ ] Exactly one new module in `go.mod`, version stated in the report; no payload text in any error string (`grep -n "Errorf" image.go` reviewed)
- [ ] Limitations listed in the report: no EXIF rotation, no bbox

## 8. Stop and ask

Stop if: the decisions line is missing; a golden QR does not decode at 150 and 300 DPI (report the file; a second attempt by Sonnet 5.5 or an owner decision on a different decoder follows); more than one new dependency is pulled in; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0174-report.md`, 600 tokens at most, as in 0100, plus the decoder version, per-document decode result (decoded at 150 / needed 300 / failed) and the Havranek 2026098 DUZP value.

## Risk list

`go.mod` (new dependency), `image.go` (parses attacker-supplied images: size limit before decode).

## Owner steps

1. Add the decisions line approving `github.com/makiuchi-d/gozxing` (or name another decoder).
