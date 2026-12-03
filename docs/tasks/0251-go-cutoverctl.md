# 0251: Go cutover control tool: read-only preflight and status checks

Status: todo
Ticket: GO-51 | Depends on: 0190, 0246, 0193 | Base commit: 0374ca9 | Branch: task/0251-go-cutoverctl | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add `backend/cmd/cutoverctl` with two read-only subcommands, `preflight` and `status`, that the owner runs before, during and after cut-over (0250). Every check prints PASS or FAIL with one line of reason; the exit code is 1 if any check fails. It never changes a row.

## 2. Context

- Source of truth for what must be true: `docs/tasks/0189-decision.md` sections (c), (e), (g), (h) (read those). Queue catalog and retry policy: `pipeline.JobNames`, `pipeline.DefaultRetry` (0180). Reader: 0190. G3 verdict: `shadow.Verdict` (0246).
- Connection: `DATABASE_URL` (service role) for queue checks; `SHADOW_DATABASE_URL` for the G3 check; all queries inside read-only transactions (reuse `queue.Reader`).
- `preflight` checks: (1) `pgboss.version` equals the version recorded in the decision (constant `ExpectedPgbossVersion` from the decision; add the constant with a comment naming the decision section); (2) for every job that the Go worker registers (the list `docextract.DocExtractJob` plus `ops.heartbeat`; list defined in one slice `RegisteredQueues` in the command) the queue and its `.dlq` exist and have `retry_limit`, `retry_delay`, `retry_backoff` equal to `pipeline.DefaultRetry` (heartbeat: `retry_limit 0`); (3) G3: the shadow verdict is PASS (calls the same code as `shadowreport`, default thresholds, `--min-jobs`, `--min-days` flags); (4) job depth per queue and state printed (information, always PASS); (5) no job older than 1 hour in `created` or `retry` state (a backlog before the switch is a FAIL unless `--allow-backlog`); (6) `--require-drained` (used after stopping the TypeScript worker): zero jobs in state `active` across all queues.
- `status` checks (after Go is live): `ops.heartbeat` has a completed job newer than 2 minutes; `doc.extract` has no job in `failed` created in the last hour (DLQ size 0 for the last hour, informational count otherwise); `active` jobs older than the queue's expiry time (stuck): count; prints queue depth. `--watch 30s` repeats.
- Output format, one line per check: `PASS  queue_defs  all 2 queues match`, `FAIL  drained  3 active jobs (queues: doc.extract)`. Never prints job data, payloads or ids of documents (queue names and counts only).
- Pure core: `type Check struct{Name string; OK bool; Detail string}`; `func RunPreflight(ctx, r ReaderAPI, v VerdictFunc, opts Options) []Check`, with `ReaderAPI` the subset of `queue.Reader` used (so tests use a fake).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/cmd/cutoverctl/main.go | create | flags and printing |
| backend/internal/cutover/checks.go | create | `Check`, `RunPreflight`, `RunStatus` |
| backend/internal/cutover/checks_test.go | create | tests with a fake reader |

No other file may change.

## 4. Steps

1. Test first with a fake reader: each preflight check passes and fails separately (wrong pgboss version; missing DLQ; retry options differ in one queue; verdict FAIL; backlog older than 1 h with and without `--allow-backlog`; one active job with and without `--require-drained`); `status`: heartbeat 3 minutes old fails, 1 minute passes; stuck active job counted; output lines never contain a payload (the fake rows carry `SECRET-DOC-1` in `Data`: assert absent).
2. Implement `checks.go`, then the thin `main.go` (flags, connection, printing, exit code). Do not edit the test.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, any write to the database. Hard rule 4.

## 6. Commands

- `cd backend && go test ./internal/cutover/... 2>&1 | tail -30`
- `cd backend && go build -o /dev/null ./cmd/cutoverctl 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`
- `cd backend && grep -rn "INSERT\|UPDATE\|DELETE" internal/cutover cmd/cutoverctl | tail -5`

## 7. Acceptance

- [ ] All tests pass; `go build` passes
- [ ] The grep prints nothing
- [ ] Output never includes `Data` (asserted)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0251-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/cutover/checks.go` (the owner decides to switch on these lines).

## Owner steps

None.
