# 0169: Go PDF tools wrapper (text, render, info, embedded files) over poppler, with a fake

Status: todo
Ticket: GO-33 | Depends on: 0100, 0167 | Base commit: 0c9c758 | Branch: task/0169-go-pdf-tools | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Give the Go extraction code one interface for reading a PDF (per-page layout text, page count and producer, page rendering for QR decoding, embedded files for ISDOC), implemented by running poppler's command-line tools safely, plus an in-memory fake for tests of later briefs. The TypeScript plan used `pdfjs-dist` and `@napi-rs/canvas`; Go has no maintained pure-Go equivalent, and a Go PDF library would be a new dependency (rule 7), so the owner is asked to approve the system package `poppler-utils` instead.

## 2. Context

- **Owner decision required first (rule 7).** Before any step: `grep -n "poppler" docs/context/decisions.md | head -3`. No line -> STOP and report "needs owner decision: poppler-utils (pdftotext, pdftoppm, pdfinfo, pdfdetach) on the CI image and the Go worker image". Proposed text for the line: `2026-12-xx [go-pdf] Go extraction reads PDFs through poppler-utils (system binaries), not a Go library; XML validation through libxml2 xmllint. (owner)`.
- Untrusted input: a PDF is attacker-controlled. Rules for the exec wrapper: the PDF bytes are written to a fresh `os.MkdirTemp` directory (mode 0700) as `in.pdf`; no argument ever comes from the PDF; every command has a timeout (default 30 s) and an output cap (8 MiB for text, 16 MiB for a rendered page); stderr is **discarded** (it can quote document text, rule 4); the temp directory is removed in all cases; a page range is validated (`1 <= first <= last <= pageCount`, at most 50 pages per call). Never use `pdfdetach -saveall`: before poppler 24.03 it writes files under the name the PDF gives (any path). Use `pdfdetach -save N -o <our own path>`.
- Commands (poppler 24.x): `pdfinfo in.pdf` (lines `Pages:`, `Producer:`, `Creator:`, `Encrypted: yes|no`), `pdftotext -layout -enc UTF-8 -f A -l B in.pdf -` (pages separated by a form feed `\f`, one trailing `\f`), `pdftoppm -gray -png -r DPI -f P -l P -singlefile in.pdf <prefix>` (writes `<prefix>.png`; DPI at most 300), `pdfdetach -list in.pdf` (output `N embedded files` then `N: name`; some builds quote the name `'name'`: accept both) and `pdfdetach -save N -o <path> in.pdf`.
- Binary directory is an option (`BinDir`, default: search `PATH`), so tests can point at fake scripts.
- Embedded names are sanitised to a base name (strip any directory part, `..`, NUL and control characters, cut to 200 characters; an empty result becomes `attachment-N`). At most 10 attachments, each at most 20 MiB.
- This sandbox may block `pdfdetach -save` (a wrapper script says so). If so, the one integration test of `Attachments` is gated by the environment variable `SHOEBOX_TEST_PDFDETACH_SAVE=1` (CI sets it, step 3); it must then be reported as **skipped with that reason**, and `docs/tasks/0169-report.md` must say so. Every other test must run for real.
- Golden PDFs exist in `testdata/golden-v1/docs/` (anonymised): `Faktura_260807.pdf` has one embedded file `invoice.isdoc` and the text `Faktura 260807`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/pdftools/tools.go | create | `Tools` interface, `Attachment`, `Info`, errors |
| backend/internal/extraction/pdftools/poppler.go | create | exec implementation |
| backend/internal/extraction/pdftools/fake.go | create | `Fake` |
| backend/internal/extraction/pdftools/pdftools_test.go | create | tests (step 2) |
| .github/workflows/ci.yml | edit | in job `go`: install packages, set the env var |

## 4. Steps

1. Create `tools.go` (exact):

```go
package pdftools

import (
	"context"
	"errors"
)

type Info struct {
	Pages     int
	Producer  string
	Creator   string
	Encrypted bool
}

type Attachment struct {
	Name string
	Data []byte
}

var (
	ErrTimeout      = errors.New("pdftools: command timed out")
	ErrOutputTooBig = errors.New("pdftools: output too large")
	ErrEncrypted    = errors.New("pdftools: encrypted pdf")
	ErrBadRange     = errors.New("pdftools: bad page range")
	ErrNotFound     = errors.New("pdftools: tool not found")
)

// Tools reads one PDF held in memory. Pages are 1-based. Implementations never log document content.
type Tools interface {
	Info(ctx context.Context, pdf []byte) (Info, error)
	// Text returns the layout text of pages first..last, one string per page.
	Text(ctx context.Context, pdf []byte, first, last int) ([]string, error)
	// RenderPNG renders one page as an 8-bit grayscale PNG at the given DPI (<= 300).
	RenderPNG(ctx context.Context, pdf []byte, page, dpi int) ([]byte, error)
	Attachments(ctx context.Context, pdf []byte) ([]Attachment, error)
}
```
2. Write `pdftools_test.go` first (package `pdftools`), then `poppler.go` and `fake.go`. Tests:
   - `TestInfoGolden`: `Info` of `Faktura_260807.pdf` (`../../../../testdata/golden-v1/docs/...`): `Pages >= 1`, not encrypted.
   - `TestTextGolden`: `Text(pdf, 1, 1)` has 1 entry containing `Faktura 260807` and `DODAVATEL` (the text layer keeps háčky: also assert it contains `Datum vystavení`); a second call with `(1, 99)` returns `ErrBadRange`.
   - `TestRenderGolden`: PNG signature `\x89PNG\r\n\x1a\n`, decode with `image/png`: grayscale model, width between 1100 and 1400 pixels at 150 DPI; `dpi = 301` -> `ErrBadRange`.
   - `TestAttachmentsGolden` (gated, see §2): returns exactly one attachment named `invoice.isdoc`, data starts with `<?xml`, and `isdoc.Parse` (0166) accepts it (import `.../extraction/isdoc`).
   - `TestSanitizeName` table: `../../etc/passwd -> passwd`, `a\x00b.isdoc -> ab.isdoc`, `"" -> attachment-1`, 300-character name cut to 200, `C:\x\y.xml -> y.xml`.
   - `TestTimeout`: create `t.TempDir()` with an executable shell script named `pdfinfo` containing `#!/bin/sh` and `sleep 5`, `Poppler{BinDir: dir, Timeout: 100*time.Millisecond}` -> `Info` returns `ErrTimeout` in under 2 s.
   - `TestMissingTool`: `BinDir` an empty temp dir -> `ErrNotFound`.
   - `TestStderrIsNotInErrors`: a script `pdfinfo` that writes `SECRET-DOC-TEXT` to stderr and exits 1 -> `err.Error()` does not contain `SECRET-DOC-TEXT`.
   - `TestTempDirRemoved`: after a call, no `in.pdf` is left under `os.TempDir()` (list entries starting with `shoebox-pdf-`; the wrapper names its temp dir `shoebox-pdf-*`).
   - `TestFake`: `Fake{InfoValue, TextPages, PNG map[int][]byte, Files}` returns them, honours the page range, and `Calls()` counts.
   Constructor and types (exact): `type Poppler struct{ BinDir string; Timeout time.Duration }` (zero value usable); `var _ Tools = Poppler{}`; `type Fake struct{ InfoValue Info; TextPages []string; PNG map[int][]byte; Files []Attachment; Err error }` with methods on `*Fake` and `func (f *Fake) Calls() int`.
3. Edit `.github/workflows/ci.yml`: anchor `grep -nF "go:" .github/workflows/ci.yml | head -3` (the job from 0100; absent -> STOP). In that job add a step before the Go test step: `- run: sudo apt-get update && sudo apt-get install -y poppler-utils libxml2-utils` and set `env: SHOEBOX_TEST_PDFDETACH_SAVE: "1"` on the job's test step. Run `python3 -c "import yaml,sys; yaml.safe_load(open('.github/workflows/ci.yml'))" 2>&1 | tail -3` -> no error (skip this check if `yaml` is missing, and say so).
4. Run §6.

## 5. Do not touch

Other CI jobs, `packages/`, the `isdoc` package. No Go dependency. Hard rule 4: no test may print PDF text beyond the asserted substrings.

## 6. Commands

- `cd backend && go test ./internal/extraction/pdftools/... -v 2>&1 | tail -40` -> ok; note any SKIP and its reason
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] All tests pass; at most one skip (`TestAttachmentsGolden`) and only with the stated reason
- [ ] Temp directory removed on success, error and timeout; stderr never in an error text
- [ ] `grep -rn "saveall" backend/ | head` prints only the comment that forbids it

## 8. Stop and ask

Stop if: the decisions line is missing; a poppler tool is not installed (`which pdftotext pdftoppm pdfinfo`); output formats differ from section 2 (report the first 5 lines of the real output of `pdfinfo` and `pdfdetach -list`); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0169-report.md`, 600 tokens at most, as in 0100, plus poppler version (`pdftotext -v 2>&1 | head -1`) and the skip note.

## Risk list

`backend/internal/extraction/pdftools/poppler.go` (runs external programs on attacker-supplied files: temp directory, arguments, timeouts, output caps) and the `ci.yml` edit.

## Owner steps

1. Add the decisions line for poppler-utils (text in section 2) and make sure the Go worker's Docker image installs `poppler-utils` and `libxml2-utils` (a later deploy brief does the Dockerfile).
