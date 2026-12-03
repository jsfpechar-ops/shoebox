# 0100: Go workspace, CI job, float ban

Status: todo
Ticket: GO-01 | Depends on: none | Base commit: 0374ca9 | Branch: task/0100-go-workspace | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create an empty, building Go module under `backend/` with a CI job and a test that fails if `float32`/`float64` appears outside one allowed package. Every later Go brief builds on this.

## 2. Context

- Money is never a float (AGENTS.md rule 1, ADR-007). In Go: no `float32`/`float64` anywhere except `backend/internal/ratio` (future, for non-money ratios).
- Module path: `github.com/jsfpechar-ops/shoebox/backend`. Go version: the newest stable 1.x installed on the CI image (`actions/setup-go` with `go-version-file: backend/go.mod`). Write the version you find with `go version` into go.mod.
- CI file `.github/workflows/ci.yml` has jobs like `typecheck:`. Add a job `go:` after `unit:` in the same style (copy the `checkout` step of `unit:`; do not copy pnpm steps).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/go.mod | create | module + go version, no dependencies |
| backend/README.md | create | 5 lines: purpose, how to test |
| backend/internal/nofloat/nofloat_test.go | create | the float-ban test (full text below) |
| .github/workflows/ci.yml | edit | add job `go` |
| docs/context/test-map.md | edit | add one row for `backend/` |

No other file may change.

## 4. Steps

1. `mkdir -p backend/internal/nofloat`; run `go version`; create go.mod with that version.
2. Create `backend/internal/nofloat/nofloat_test.go`: package `nofloat`; one test `TestNoFloatTypes` that walks `../../` (the `backend` dir) with `filepath.WalkDir`, parses each `.go` file (skip `_test.go` files and any path containing `/internal/ratio/`) with `go/parser` + `ast.Inspect`, and fails with file:line for every `*ast.Ident` named `float32` or `float64`. Do not edit the test after it passes.
3. Create backend/README.md.
4. Add the CI job: runs on ubuntu-latest, steps: checkout, setup-go, `cd backend && go vet ./...`, `cd backend && go test ./...`.
5. Add the test-map row: `| \`backend/\` (Go) | \`cd backend && go test ./... 2>&1 | tail -30\` and \`go vet ./... 2>&1 | tail -30\` |`.

## 5. Do not touch

`apps/`, `packages/`, `package.json`, any existing CI job. Hard rule 7: no Go dependency yet.

## 6. Commands

- `cd backend && go vet ./... 2>&1 | tail -30` → no output
- `cd backend && go test ./... 2>&1 | tail -30` → `ok  .../internal/nofloat`
- From root: `python3 scripts/context_lint.py 2>&1 | tail -30` → `context lint: OK`
- Prove the ban: temporarily add `var _ float64` in a new file `backend/internal/nofloat/tmp.go`, run the test, expect FAIL naming that line, delete the file.

## 7. Acceptance

- [ ] go vet and go test pass; the ban fails on a planted float64 and passes after removal
- [ ] CI job `go` added; test-map row added; lint OK

## 8. Stop and ask

Stop if: Go is not installed; the `ci.yml` structure differs from §2; any dependency seems needed; you reach 25 tool calls.

## 9. Report

`docs/tasks/0100-report.md` (600 tokens max): files changed, each command's last 5 lines, §7 ticked, deviations, questions. Set `Status: review`.

## Risk list

`.github/workflows/ci.yml` (shared CI).

## Owner steps

None.
