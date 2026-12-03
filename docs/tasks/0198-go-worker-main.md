# 0198: Go worker entry point and end-to-end test on a real queue schema

Status: todo
Ticket: GO-38 | Depends on: 0183, 0184, 0187, 0191, 0192, 0193, 0196, 0197 | Base commit: 0374ca9 | Branch: task/0198-go-worker-main | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/cmd/worker/main.go` that wires config, logger, database, queue, registry, health, heartbeat and `doc.extract`, refuses to run in `shadow` mode, and add one end-to-end test that enqueues a `doc.extract` job in a fresh pgboss test schema and sees it completed by the Go worker with fakes for the model and the store.

## 2. Context

- TypeScript twin: `apps/worker/src/main.ts` and `worker.ts` `startWorker`: config from env, `configureDb`, pg-boss started on the service URL, `ops.heartbeat` cron registered (every minute) recording a tick, doc.extract registered only when `ANTHROPIC_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` are set (otherwise a warning with the missing names), health server on `PORT`, SIGTERM/SIGINT: mark stopped, close server, stop gracefully (30 s), close pools, exit 0 (1 on error).
- Package names to use: `config` (0183), `logging` (0184), `blobstore` (0187), `queue` (0191), `worker` (0192, 0193), `docextract` (0196, 0197), `rules` (0103), `pipeline` (0180). The database wrapper and the real `Store`, `Extractor`, `Checker` come from the DB-layer, extraction and validation areas (prose: "package db layer ported", "package extraction ported", "package validation ported"). If a constructor you need does not exist, STOP and name it in the report; never invent a stand-in outside tests.
- Shadow guard (design of 0240): when `cfg.Mode == "shadow"`, `main` prints `shadow mode runs cmd/shadow, not cmd/worker` to stderr, exits 2 and starts nothing (so a mis-set variable can never make the shadow process claim live jobs).
- The cron scheduler is NOT wired here (0248); the heartbeat is registered as a system job and, until 0248 is merged, `main` calls `registry.Enqueue` for it once per minute with a `time.Ticker` and singleton key `ops.heartbeat:<unix minute>`. Mark this block `// TODO(0248): replace by the cron scheduler`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/cmd/worker/main.go | create | entry point (thin: calls `run(ctx, cfg, deps) error`) |
| backend/cmd/worker/run.go | create | `run` with injected dependencies |
| backend/cmd/worker/e2e_test.go | create | end-to-end test with the test schema (skips without TEST_DATABASE_URL), shadow-guard test, config-missing test |

No other file may change.

## 4. Steps

1. Test first (`e2e_test.go`, package main): (a) shadow guard: `run` with Mode shadow returns the sentinel `errShadow` and the fake consumer records zero `Fetch` calls; (b) missing doc.extract variables: worker starts, heartbeat registered, `doc.extract` not registered, a warning with variable names only; (c) end to end (DB test, copy the schema helper pattern of `internal/queue/testdb_test.go`): `EnsureQueue` for `doc.extract`, enqueue with the registry's `Enqueue` for a document id, run the worker with a fake `Store` (document `received`), fake `Reader` returning `ready`, and assert within 2 s that the job row is `completed`, the fake `Save` was called once and the log output contains `job completed` and no document text; enqueue the same key twice and assert one job row; (d) graceful stop: cancel the context, `/healthz` stops answering, `run` returns nil.
2. Implement `run.go` and `main.go` until it passes; do not edit the test.
3. Run §6, plus `go build ./cmd/worker` (binary is not committed).

## 5. Do not touch

`apps/`, `packages/`, `Dockerfile`/deploy files (the owner deploys). No dependency beyond those the other briefs introduced.

## 6. Commands

- `cd backend && go test ./cmd/worker/... 2>&1 | tail -30`
- `cd backend && go build -o /dev/null ./cmd/worker 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`
- `cd backend && go test ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] End-to-end test passes with a database (else skipped, CI required)
- [ ] Shadow guard test passes
- [ ] `go build` succeeds
- [ ] `go test ./...` is green (all briefs of this area together)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0198-report.md`, 600 tokens max, as in 0100, plus the list of constructors from other areas that were missing (if any).

## Risk list

`backend/cmd/worker/run.go` (wiring: tenant wrapper, queue options, shutdown).

## Owner steps

None here. Deployment of this binary is in 0250.
