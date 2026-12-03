# 0192: Go job registry: tenant and system handlers, enqueue with idempotency, run loop

Status: todo
Ticket: GO-32 | Depends on: 0180, 0181, 0184, 0191 | Base commit: 0374ca9 | Branch: task/0192-go-worker-registry | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `apps/worker/src/registry.ts` to `backend/internal/worker`: register tenant and system handlers, enqueue with the idempotency key, poll the queues, run each handler inside the tenant wrapper, record success or failure, and stop gracefully. It runs against interfaces, so it is fully unit-tested without a database.

## 2. Context

- TypeScript behaviour to mirror (`apps/worker/src/registry.ts`): a job name can be registered once (second registration errors); tenant handler gets the parsed payload and runs inside `db.withTenant(payload.orgId, tx => ...)`; system handler runs without a tenant; payload parse failure is thrown before the handler (the job fails); `enqueue` validates the payload, ensures the queue (DLQ first), then for a tenant job sends with `{id: jobIdFromKey(key), singletonKey: key}` and returns the id or null when it already existed; log fields `jobName, jobId, orgId, durationMs` on success (`job completed`) and `errorCode` on failure (`job failed`); the log never carries the error message; `attempt = retryCount + 1`; polling interval default 2 s, `batchSize` 1, one worker loop per queue; graceful stop waits for the running job.
- Pieces from earlier briefs (package names): `pipeline` (0180 names, payload, retry; 0181 `IdempotencyKey`, `JobIDFromKey`), `queue` (0191 `Consumer`, `Producer`, `EnsureQueue`), `logging` (0184). The database wrapper comes from the DB-layer area (package `db layer ported`, a `WithTenant` that sets `app.org_id` and uses the `app_worker` role): this brief only defines the interface it needs:

```go
type TenantRunner[Tx any] interface {
    WithTenant(ctx context.Context, orgID string, fn func(ctx context.Context, tx Tx) error) error
}
```
- Types (package `worker`, generic over `Tx`): `JobContext{JobID string; Attempt int}`; `TenantPayload interface{ GetOrgID() string; GetEntityID() string }`; `TenantJob struct{ Name pipeline.JobName; Version int; Retry pipeline.RetryPolicy; Parse func([]byte) (TenantPayload, error) }`; `SystemJob struct{ Name pipeline.JobName; Retry pipeline.RetryPolicy; Parse func([]byte) (any, error); Cron string }`; `TenantHandler[Tx] func(ctx context.Context, p TenantPayload, jc JobContext, tx Tx) error`; `SystemHandler func(ctx context.Context, p any, jc JobContext) error`. `Registry[Tx]` methods: `RegisterTenant`, `RegisterSystem`, `Enqueue(ctx, job TenantJob, payload TenantPayload, raw json.RawMessage) (string, error)`, `Run(ctx) error` (blocks until ctx is cancelled), `Stop(timeout time.Duration) error`, `Names() []pipeline.JobName`. `New(cons queue.Consumer, prod queue.Producer, ensure func(ctx, name, retry) error, runner TenantRunner[Tx], log *slog.Logger, poll time.Duration)`.
- A handler that panics is recovered, the job fails with code `panic`. Failure code = `Code() string` of the error when it has one, else the Go type name (`%T`), as in 0184.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/worker/registry.go | create | registry and run loop |
| backend/internal/worker/registry_test.go | create | tests with fakes |

No other file may change.

## 4. Steps

1. Write `registry_test.go` first with fake `Consumer`, `Producer`, `TenantRunner` (records `orgID`) and a buffer logger: (a) duplicate registration errors; (b) tenant job: runner called with the payload orgID, handler gets `Attempt = RetryCount+1`, `Complete` called; (c) handler error: `Fail` called with the error code, log has `errorCode` and not the error text (use an error whose text is `secret ACME`); (d) panic is recovered and fails with `panic`; (e) `Parse` error fails the job and the handler is not called and the runner is not entered; (f) `Enqueue` calls `ensure` once per name, sends id `JobIDFromKey(IdempotencyKey(...))` and the same key as `SingletonKey`; a second send returning `""` gives `("", nil)`; (g) `Run` polls with the given interval (use 1 ms), exits when ctx is cancelled; `Stop(1s)` returns after an in-flight job finishes and errors with `timeout` when it does not.
2. Implement until it passes; do not edit the test.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `internal/queue` (read only, call through interfaces), `internal/pipeline`. No dependency.

## 6. Commands

- `cd backend && go test ./internal/worker/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass with `-race`: run `cd backend && go test -race ./internal/worker/... 2>&1 | tail -30` too
- [ ] Log output never contains the failing error text (asserted)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0192-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/worker/registry.go` (tenant isolation wrapper, retry behaviour).

## Owner steps

None.
