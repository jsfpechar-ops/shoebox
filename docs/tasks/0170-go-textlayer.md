# 0170: Go text layer: normalisation, folding with index map, quality score

Status: todo
Ticket: GO-34 | Depends on: 0165, 0169 | Base commit: 0c9c758 | Branch: task/0170-go-textlayer | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create the text-layer helpers every regex extractor needs (M02 4.4.1): `Normalize` (NFC-like composition, unicode spaces, minus signs, ligatures), `Fold` (lower-case, no diacritics, with a map from folded positions back to the original text so a match can be quoted), page and document `Quality`, and `TextGood`. All of it without a Unicode library: a generated table in a new `textfold` package, which also replaces the table that 0165 generated inside the scorer.

## 2. Context

- Spec (M02 4.4.1 steps 3 and 4), copied:
  - Normalise: NFC; U+00A0, U+202F, U+2009 -> space; U+2212 and an en dash (U+2013) **between digits** -> `-`; ligatures (`ﬀ ﬁ ﬂ ﬃ ﬄ ﬅ ﬆ`) expanded to their letters (`ff fi fl ffi ffl st st`).
  - **Folded** copy: lower-case, NFD, strip combining marks (U+0300 to U+036F), with an index map back to the original. Folding is mandatory: real PDFs lose háčky (Alza prints `IC:`, `DIC:`, `Cislo uctu`). Folded text and the original have different lengths; `back[i]` is the byte offset in the original string where the character that produced folded byte `i` starts; `back` has `len(folded)+1` entries and the last is `len(original)`.
  - Quality per page, in integer per-mille (the repo bans floats): 0 if the page text has fewer than 30 characters (runes); else `Q = (4*P + 3*T + 3*K) / 10` (integer division) where `P = 1000 * printable / runes`, `T = 1000 - min(1000, 10 * R)`, `R = 1000 * replacement / runes`, `K = 1000` if the folded text contains any of `faktura|doklad|celkem|dph|invoice|total|castka|k uhrade|uctenka|receipt` else 0. Printable: not a control character (newline and tab are printable), not U+FFFD, not private use (U+E000 to U+F8FF). Replacement count: each U+FFFD, each private-use character, each occurrence of the text `(cid:`.
  - Document quality = the minimum page quality over **non-empty** pages (a page whose trimmed text is empty is ignored; all pages empty -> 0). This is the literal reading of the spec (a nearly empty "Page 2 of 2" footer page scores 0 and sends the document to image mode, the safe and costlier choice); say in the report that the owner may want to change it.
  - `TextGood(quality, goodMin, digits, producer, creator)`: `quality >= goodMin && digits >= 10 && !ocrProducer`; `digits` = count of ASCII digits in all pages; `ocrProducer` = `(?i)scan|ocr|abbyy|finereader|tesseract|readiris` matches producer or creator. `goodMin` is a parameter in per-mille (rule `extraction.text.good_min`, value 0.8 = 800, supplied by the caller from the rules snapshot: no literal in this code).
- `textfold` package (new, generated): `Base(r rune) (rune, bool)` returns the ASCII base letter of a precomposed letter (e.g. `Č` -> `C`), `Compose(base, mark rune) (rune, bool)` returns the precomposed letter. Tables are generated with the Python below from Python's `unicodedata` (the same NFD as JavaScript).
- The scorer of 0165 (`backend/internal/extraction/score`) has its own generated `fold_table.go`; this brief makes it use `textfold.Base` and deletes its table (it must keep passing its vectors).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/textfold/table.go | create | generated (step 1) |
| backend/internal/textfold/textfold.go | create | `Base`, `Compose`, `IsMark` |
| backend/internal/textfold/textfold_test.go | create | tests |
| backend/internal/extraction/score/score.go | edit | use `textfold.Base` |
| backend/internal/extraction/score/fold_table.go | delete | replaced |
| backend/internal/extraction/textlayer/textlayer.go | create | `Normalize`, `Fold`, `PageQuality`, `DocQuality`, `TextGood` |
| backend/internal/extraction/textlayer/textlayer_test.go | create | tests |

## 4. Steps

1. Generate the table (exact; output goes to a file, never to the terminal):

```
python3 -c '
import unicodedata
print("package textfold\n\n// Code generated from Python unicodedata; DO NOT EDIT.\n")
print("var baseTable = map[rune]rune{")
for c in range(0x80, 0x3000):
    d = unicodedata.normalize("NFD", chr(c))
    if len(d) > 1 and d[0].isascii() and d[0].isalpha() and all(0x300 <= ord(x) <= 0x36F for x in d[1:]):
        print("\t0x%X: %r," % (c, d[0]))
print("}\n\nvar composeTable = map[[2]rune]rune{")
for c in range(0x80, 0x3000):
    d = unicodedata.normalize("NFD", chr(c))
    if len(d) == 2 and d[0].isascii() and d[0].isalpha() and 0x300 <= ord(d[1]) <= 0x36F and unicodedata.normalize("NFC", d) == chr(c):
        print("\t{0x%X, 0x%X}: 0x%X," % (ord(d[0]), ord(d[1]), c))
print("}")
' > backend/internal/textfold/table.go
```
   Then `gofmt -w backend/internal/textfold/table.go` and `wc -l` it (about 870 lines).
2. `textfold.go` + `textfold_test.go`: `Base('Č')=='C'`, `Base('ž')=='z'`, `Base('ß')` not found, `Compose('C', 0x30C)=='Č'`, `Compose('z', 0x30C)=='ž'`, `Compose('x', 0x30C)` not found, `IsMark(0x301)`, not `IsMark('a')`.
3. In `score.go` replace the lookup of the old table by `textfold.Base` (anchor: `grep -n "foldTable" backend/internal/extraction/score/score.go`; not found -> STOP), `git rm` the old `fold_table.go`, run `cd backend && go test ./internal/extraction/score/... 2>&1 | tail -30` -> still ok (all vectors).
4. Write `textlayer_test.go` first (package `textlayer`), then `textlayer.go`. Tests:
   - `TestNormalize` table: `"a b c d" -> "a b c d"`; `"1− 5"` -> `"1- 5"`; `"10–20"` -> `"10-20"` but `"a–b"` unchanged; `"ﬁnal ﬂow"` -> `"final flow"`; decomposed `"číslo"` -> `"číslo"` (composed); already composed text unchanged; the ASCII-only string unchanged.
   - `TestFoldMapsBack`: `Fold("Číslo účtu: 123")` folded `"cislo uctu: 123"`; for the match of `uctu` (find with `strings.Index` in folded) `orig[back[s]:back[e]] == "účtu"`; `back` length is `len(folded)+1`, last equals `len(orig)`; a decomposed input (`"Čislo"`) folds to `"cislo"` with `orig[back[0]:back[5]] == "Čislo"`... use the offsets to check the slice equals the whole original.
   - `TestFoldLowercaseAndSpecials`: `"ŁÓDŹ"` folds to `"łodz"`? (`Ł` has no decomposition; JavaScript keeps `ł`): assert `"łodź"` is the lowercase of... compute: `Fold("ŁÓDŹ")` = `"ł"+"odz"`. Assert exactly that (non-decomposable letters stay, lower-cased).
   - `TestPageQuality`: a 20-character page -> 0; a 200-character realistic page containing `Faktura` -> >= 900; the same without any keyword -> exactly 300 lower than with it (K term: 3*1000/10 = 300); a page with 30 U+FFFD among 200 characters -> `R=150`, `T=0`, so quality drops by 300 and by P; a page with `(cid:12)(cid:13)` repeated -> counted as replacement.
   - `TestDocQuality`: `["Faktura ... (long)", ""]` -> equals page 1 quality (empty page ignored); `["long good", "short"]` -> 0 (literal reading); no pages -> 0.
   - `TestTextGood`: table over quality 800/799, digits 10/9, producers `ABBYY FineReader`, `Microsoft Word`, `Tesseract 5`, creator `Scanner`.
   - `TestGoldenPDF` (uses `pdftools.Poppler{}` and `../../../../testdata/golden-v1/docs/Faktura_260807.pdf`): text of page 1 -> `DocQuality >= 800`, `TextGood(q, 800, digits, info.Producer, info.Creator)` is true, and folded text contains `datum vystaveni` and `variabilni symbol`.
   API (exact): `func Normalize(s string) string`; `func Fold(s string) (folded string, back []int)`; `func PageQuality(page string) int`; `func DocQuality(pages []string) int`; `func CountDigits(pages []string) int`; `func TextGood(quality, goodMin, digits int, producer, creator string) bool`. Do not edit the test after it is written.
5. Run §6.

## 5. Do not touch

`pdftools`, `packages/`. No Go dependency (`golang.org/x/text` is not approved: if you think you need it, STOP). Hard rule 4.

## 6. Commands

- `cd backend && go test ./internal/textfold/... ./internal/extraction/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] Score vectors (0165) still 100 % after the table move; `git status` shows `fold_table.go` deleted
- [ ] `TestGoldenPDF` passes with real poppler (no skip)
- [ ] `go.mod` unchanged

## 8. Stop and ask

Stop if: a generated table has fewer than 300 base entries; the score vectors fail after the move (revert only that step, report); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0170-report.md`, 600 tokens at most, as in 0100, plus the quality number of the golden page and the note about "non-empty pages".

## Risk list

`backend/internal/extraction/textlayer/textlayer.go` (`TextGood` decides whether the LLM receives text or only images, hence cost and grounding checks).

## Owner steps

1. Decide whether a nearly empty page (footer only) should count in the document quality (default: yes, safe side).
