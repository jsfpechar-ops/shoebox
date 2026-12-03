# 0191: Go queue producer and consumer on the pgboss schema (claim, complete, fail, send)

Status: todo
Ticket: GO-31 | Depends on: 0190, 0181 | Base commit: 0374ca9 | Branch: task/0191-go-queue-consumer | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add `Send`, `Fetch`, `Complete` and `Fail` to `backend/internal/queue` with the exact semantics of pg-boss 12.35.1 recorded in the decision document, so that after cut-over Go claims jobs from the same tables and TypeScript can take them back on rollback. Nothing in shadow mode calls these methods (the shadow runner of 0244 uses only the Reader).

## 2. Context

- Source of truth: `docs/tasks/0189-decision.md` sections (c), (d), (e). Implement each SQL exactly as recorded there (parameterised, one statement per operation unless the decision says a CTE). If the decision file is missing or marks an operation `unverified` STOP.
- Interfaces consumed by 0192 (write these exactly, in `queue.go`):

```go
type Job struct { ID, Name string; Data json.RawMessage; RetryCount int }
type Consumer interface {
    Fetch(ctx context.Context, name string, limit int) ([]Job, error)
    Complete(ctx context.Context, name, id string) error
    Fail(ctx context.Context, name, id, errorCode string) error
}
type SendOptions struct { ID, SingletonKey string }
type Producer interface {
    // returns the job id, or "" when a job with the same id or singleton key already exists
    Send(ctx context.Context, name string, data json.RawMessage, opt SendOptions) (string, error)
}
```
- Rules from the decision: the error stored on a failed job is the error code only (never the message: it can carry document content; hard rule 4). Retry delay and backoff come from the queue row (`retry_limit`, `retry_delay`, `retry_backoff`, `retry_delay_max`), not from Go constants. A job that exhausted retries goes to the dead-letter queue exactly as pg-boss does it (decision (d)).
- `EnsureQueue(ctx, name string, retry pipeline.RetryPolicy) error`: creates `<name>.dlq` then `<name>` with `deadLetter` and the policy, only if absent; if present with different options it returns an error and changes nothing (0189 (e): Go never alters queues). Uses `pipeline.DeadLetterName` and `pipeline.DefaultRetry` from 0180.
- Type name `Queue` implements `Consumer` and `Producer`; constructor `New(db *sql.DB, schema string) *Queue`. Same testing setup as 0190 (`TEST_DATABASE_URL`, random schema).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/queue/queue.go | create | interfaces, `Queue`, SQL |
| backend/internal/queue/queue_test.go | create | DB tests |
| backend/internal/queue/compat_test.go | create | replays the pg-boss behaviour table |

No other file may change.

## 4. Steps

1. Write `queue_test.go` first (skip without DB): (a) `Send` twice with the same `ID` returns the id then `""`; same `SingletonKey` with a different id returns `""`; (b) `Fetch(limit 1)` claims the oldest `created` job, sets state `active`, a second concurrent `Fetch` (two goroutines, 20 jobs, 4 workers) never returns the same job twice (assert unique ids over 20 jobs); (c) `Fetch` skips jobs with `start_after` in the future; (d) `Complete` sets `completed`; (e) `Fail` on a queue with `retry_limit 4`: first four failures return the job to retry with `start_after` increasing per the backoff in decision (d), the fifth moves it to the DLQ; a test with `retry_limit 0` goes to the DLQ at once; (f) the stored error text equals the code given and contains no other text; (g) `EnsureQueue` creates both queues, is idempotent, and errors on different options without modifying.
2. `compat_test.go`: one test that, for every `state` the decision lists, checks a `Fetch` does or does not claim it (table from decision (c)/(d)).
3. Implement until it passes; do not edit tests. Keep the SQL as constants at the top of queue.go with a comment `// pg-boss 12.35.1 plans.<fn>` per the decision.
4. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `reader.go` behaviour (read only; you may call it), the schema file. Hard rule 4. No dependency.

## 6. Commands

- `cd backend && go test ./internal/queue/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass with a database (else listed as skipped and CI required)
- [ ] Concurrency test shows no duplicate claims
- [ ] grep shows no `float` and no string concatenation into SQL except the quoted validated schema name

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0191-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/queue/queue.go` (claims and failures decide whether a job runs twice or is lost; reviewer compares each SQL to decision (d)).

## Owner steps

None.
