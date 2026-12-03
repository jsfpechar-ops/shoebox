# 0247: Go queue maintenance: expire stuck jobs, archive, delete (needed from cut-over)

Status: todo
Ticket: GO-47 | Depends on: 0191, 0189 | Base commit: 0374ca9 | Branch: task/0247-go-queue-maintenance | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement the housekeeping that pg-boss runs on its own schedule (expire active jobs that exceeded their time, archive completed jobs, delete old archived jobs), so that when TypeScript pg-boss is stopped at cut-over the queue does not fill with stuck `active` rows. It is never started in shadow mode.

## 2. Context

- Source of truth: `docs/tasks/0189-decision.md` section (d) parts "expire", "archive and delete" (exact SQL and default intervals) and (e). Implement them as recorded; if the decision marks them `unverified` STOP.
- API (package `queue`, file `maintenance.go`): `type Maintenance struct`, `NewMaintenance(db *sql.DB, schema string, log *slog.Logger, now func() time.Time) *Maintenance`; `RunOnce(ctx) (MaintenanceResult, error)` executing, in order, expire, archive, delete; `Run(ctx, every time.Duration)` loops (default every 60 s); `MaintenanceResult{Expired, Archived, Deleted int64}`.
- Single runner: `RunOnce` first takes a Postgres advisory lock `pg_try_advisory_xact_lock(hashtext('shoebox.queue.maintenance'))` inside its transaction; when not obtained it returns a zero result and no error (two Go instances never both run it). The decision (g) says whether the TypeScript pg-boss maintenance must be stopped first (it is, at cut-over); this code does not detect it.
- Logging: this code logs nothing (count keys are not in the log allowlist of 0184); it returns `MaintenanceResult` and the caller logs `jobName: "queue.maintenance"` and `durationMs`.
- Expiry of an active job: per the decision, the job goes to `retry` (with the queue's backoff) or `failed`/DLQ when out of retries; the error text is the fixed code `expired`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/queue/maintenance.go | create | housekeeping |
| backend/internal/queue/maintenance_test.go | create | DB tests |

No other file may change.

## 4. Steps

1. Test first (DB, skipped without `TEST_DATABASE_URL`, schema helper from 0190): (a) an active job started longer ago than its `expire_seconds` is expired once and goes to retry with `retry_count` per the decision; one out of retries goes to the DLQ with error `expired`; a fresh active job is untouched; (b) completed jobs older than the archive age move to archive and are gone from `job`; younger stay; (c) archived rows older than the delete age are deleted; (d) two concurrent `RunOnce` calls: one does the work, the other returns zeros (assert totals equal a single run); (e) `RunOnce` on an empty schema returns zeros; (f) the clock is injected, no wall clock; intervals come from queue rows or the decision constants, each constant carries a comment `// pg-boss 12.35.1`.
2. Implement until it passes; do not edit the test. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `queue.go` behaviour (read only).

## 6. Commands

- `cd backend && go test ./internal/queue/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass with a database (else skipped, CI required)
- [ ] Concurrency test shows no double work

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0247-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/queue/maintenance.go` (deletes rows of a live queue; reviewer compares every statement to decision (d)).

## Owner steps

None.
