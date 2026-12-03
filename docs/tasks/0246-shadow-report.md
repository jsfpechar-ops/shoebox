# 0246: Go shadow report and G3 verdict command (with purge)

Status: todo
Ticket: GO-46 | Depends on: 0243, 0245 | Base commit: 0374ca9 | Branch: task/0246-shadow-report | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add `backend/cmd/shadowreport`: prints counts per outcome and per day, the most frequent difference paths, and the verdict PASS or FAIL for gate G3 with the reason, and can purge old shadow rows. Exit code 0 for PASS, 1 for FAIL.

## 2. Context

- Thresholds and retention: `docs/tasks/0240-design.md` sections Thresholds and Retention (read those only). Defaults if the design is silent: span between first and last result at least 7 days; at least `--min-jobs` (default 50) distinct jobs; zero of `mismatch`, `go_error`, `key_mismatch`, `payload_invalid`; `missing_input` at most 1 % of jobs; counted for the latest `runner_version` only (a result of an older version is shown but does not count).
- Flags: `--min-jobs N`, `--min-days N` (default 7), `--runner-version V` (default the constant exported by `shadow.RunnerVersion`: add `const RunnerVersion` in a new file `backend/internal/shadow/version.go` and make `runner.go` use it: this is the one edit to 0244 code, one line), `--purge-older-than 14d` (deletes from `shadow_inputs` and `shadow_results` older than the given age; requires `--confirm`; uses the admin URL `DATABASE_URL`, because the shadow role cannot delete), `--json`.
- Reads with `SHADOW_DATABASE_URL`. Output never shows a value: only counts, outcome names, paths and job ids.
- Pure function `Verdict(stats Stats, th Thresholds) (pass bool, reasons []string)` in `backend/internal/shadow/verdict.go`, tested without a database.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/shadow/version.go | create | `RunnerVersion` constant |
| backend/internal/shadow/runner.go | edit | use `RunnerVersion` instead of the local constant |
| backend/internal/shadow/verdict.go | create | `Stats`, `Thresholds`, `Verdict` |
| backend/internal/shadow/verdict_test.go | create | verdict tests |
| backend/cmd/shadowreport/main.go | create | command |

No other file may change.

## 4. Steps

1. Test first for `Verdict`: PASS case; each failing reason separately (span 6 days, 49 jobs, one mismatch, one go_error, one key_mismatch, one payload_invalid, missing_input 2 %); old-runner-version rows ignored; boundary: exactly 1 % missing passes, span exactly 7 days passes; reasons are listed in a fixed order.
2. Implement `verdict.go`, `version.go`, the one-line edit and `main.go` (flags, queries with `database/sql`, purge guarded by `--confirm`, prints a table). Do not edit the test.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, migration, `internal/queue`.

## 6. Commands

- `cd backend && go test ./internal/shadow/... 2>&1 | tail -30`
- `cd backend && go build -o /dev/null ./cmd/shadowreport 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] Verdict tests pass (boundaries included)
- [ ] `go build` passes
- [ ] `--purge-older-than` without `--confirm` prints what it would delete and deletes nothing (test by a fake or dry output test)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0246-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/shadow/verdict.go` (this decides whether G3 passes) and the purge path of the command.

## Owner steps

None.
