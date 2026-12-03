# 0193: Go worker health endpoint and heartbeat

Status: todo
Ticket: GO-33 | Depends on: 0180, 0184 | Base commit: 0374ca9 | Branch: task/0193-go-worker-health | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `apps/worker/src/health.ts`: `GET /healthz` is 200 while the queue consumer is started and the last heartbeat tick is younger than 2 minutes, else 503. Cloud Run uses it (M12 §4.2).

## 2. Context

- TypeScript source (`apps/worker/src/health.ts`), behaviour: `CRON_TICK_MAX_AGE_MS = 120_000`; report fields `ok`, `pgBoss` (`started|stopped`), `lastCronTickAt` (ISO or null), `cronTickAgeMs` (null when not started); before the first tick the age counts from the start, so a fresh instance is healthy for 2 minutes; `ok = started && age !== null && age < 120000`; JSON response with `content-type: application/json`; every path other than `GET /healthz` is 404 with body `{"error":"not_found"}`; port 0 picks a free port.
- Go (package `worker`, file `health.go`): `type Health struct` with injectable `now func() time.Time`; methods `MarkStarted()`, `MarkStopped()`, `RecordTick()`, `Report() HealthReport`; `HealthReport` JSON tags `ok`, `queue` (replaces `pgBoss`: values `started|stopped`; this is the one intended difference, the web does not read it), `lastCronTickAt`, `cronTickAgeMs` (int64 or null). `func (h *Health) Handler() http.Handler`; `func ServeHealth(ctx context.Context, h *Health, addr string) (*http.Server, net.Addr, error)`.
- The heartbeat job itself (`ops.heartbeat`, cron `* * * * *`, retryLimit 0) is registered in main (0196); here only `RecordTick`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/worker/health.go | create | health state and server |
| backend/internal/worker/health_test.go | create | tests |

No other file may change.

## 4. Steps

1. Test first: fake clock; (a) fresh started instance is `ok` at +119 s and not ok at +120 s; (b) a tick at +100 s makes it ok until +219 s; (c) not started: `ok` false, `queue` `stopped`, age null; (d) `Handler` returns 200/503 accordingly, JSON decodes, `lastCronTickAt` is RFC3339 UTC with milliseconds; (e) `POST /healthz` and `GET /x` return 404 with the exact body; (f) `ServeHealth` on `127.0.0.1:0` serves and shuts down on ctx cancel.
2. Implement until it passes; do not edit the test. Run §6.

## 5. Do not touch

`apps/`, `packages/`. No dependency.

## 6. Commands

- `cd backend && go test ./internal/worker/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass
- [ ] The 120 s boundary is tested at 119 s and 120 s

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0193-report.md`, 600 tokens max, as in 0100.

## Risk list

None beyond `health.go` itself (no data access, no secrets).


## Owner steps

None.
