# 0190: Go queue reader: read-only access to the pgboss schema (shadow-mode basis)

Status: todo
Ticket: GO-30 | Depends on: 0189, 0181 | Base commit: 0374ca9 | Branch: task/0190-go-queue-reader | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add `backend/internal/queue` with a `Reader` that can list queues, count jobs per queue and state, peek jobs and read one job, using only read-only transactions on the existing `pgboss` schema. The shadow runner (0242) uses it; it cannot claim, lock or change any row.

## 2. Context

- Source of truth: `docs/tasks/0189-decision.md` sections (c), (d) and (f), and `testdata/pgboss/schema-12.35.1.sql` (both written by 0189). Read those sections only. If either file is missing STOP: 0189 is not merged.
- Database access: `database/sql` only. The driver is registered by the DB-layer area (pgx stdlib adapter, owner-approved there). If `backend/go.mod` has no Postgres driver, STOP and report (do not add one).
- Tests need a database: they read `TEST_DATABASE_URL`; when it is empty they `t.Skip("TEST_DATABASE_URL not set")` and the report says so. Each test creates a random schema name `pgboss_t_<8 hex>`, applies the schema file with every `pgboss` replaced by that name (`strings.ReplaceAll`), and drops it with CASCADE at the end. The Reader takes the schema name in its constructor (validated `^[a-z_][a-z0-9_]*$`, as in `PGBOSS_SCHEMA` of `worker.ts`).
- Read-only: every method runs `BeginTx(ctx, &sql.TxOptions{ReadOnly: true})` and rolls back; no `FOR UPDATE`; no function that writes.
- CI: the `go` job (added in 0100) gets a Postgres 17 service container and `TEST_DATABASE_URL`. Existing job format: copy the `services:` style of any other job in `.github/workflows/ci.yml` that already has a Postgres service (grep `postgres:`); if none exists STOP.
- Types: `type JobRow struct{ ID, Name, State string; Data json.RawMessage; RetryCount int; CreatedOn, StartAfter time.Time; StartedOn, CompletedOn *time.Time; SingletonKey *string }` (field names mapped from the real columns in 0189 (c); if a column differs, follow the SQL file and say so in the report). `type QueueInfo struct{ Name string; DeadLetter *string; RetryLimit int; RetryDelay int; RetryBackoff bool }`.
- Methods: `ListQueues(ctx) ([]QueueInfo, error)`; `Depth(ctx) (map[string]map[string]int64, error)` (queue to state to count); `Peek(ctx, name string, states []string, after time.Time, limit int) ([]JobRow, error)` ordered by `created_on, id`; `Get(ctx, id string) (*JobRow, error)`; `Version(ctx) (int, error)` reads `pgboss.version`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/queue/reader.go | create | `Reader`, types, methods |
| backend/internal/queue/reader_test.go | create | DB tests (skip without TEST_DATABASE_URL) |
| backend/internal/queue/testdb_test.go | create | helper: random schema from the dump |
| .github/workflows/ci.yml | edit | job `go`: Postgres service and `TEST_DATABASE_URL` |

No other file may change.

## 4. Steps

1. `testdb_test.go`: helper `newSchema(t) (db *sql.DB, schema string)` as in §2.
2. `reader_test.go` first: insert 5 jobs into 2 queues with raw SQL in different states (columns per the dump); assert `ListQueues`, `Depth`, `Peek` ordering, `limit`, `after`, `Get` found and not found (nil, no error), `Version`; one test `TestReaderIsReadOnly`: take the reader's transaction path and prove a write fails: expose an unexported `r.tx(ctx)` used by every method and assert `INSERT` inside it returns the error `cannot execute INSERT in a read-only transaction`; one test that `Peek` leaves `state`, `started_on` and `retry_count` unchanged (compare before and after).
3. Implement reader.go until the tests pass; do not edit tests. Validate queue names with `^[a-z][a-z0-9_.]*$` before they reach SQL and pass them only as parameters; the schema name is the only interpolated identifier (quoted with `pq`-style double quotes by hand: `"` + name + `"` after validation).
4. Edit the CI job. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `testdata/pgboss` (read only), go.mod (no dependency). Hard rule 3 (org scope): this package never queries tenant tables.

## 6. Commands

- `cd backend && go test ./internal/queue/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`
- `echo "TEST_DATABASE_URL set? ${TEST_DATABASE_URL:+yes}" | tail -3`

## 7. Acceptance

- [ ] Tests pass with a database (or are listed as skipped, with the reason, in the report: the reviewer then requires the CI run)
- [ ] `TestReaderIsReadOnly` and the unchanged-rows test exist and pass
- [ ] No SQL string contains `FOR UPDATE`, `INSERT`, `UPDATE`, `DELETE` outside test files (grep, show result)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0190-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/queue/reader.go` (must stay read-only: shadow safety); `.github/workflows/ci.yml`.

## Owner steps

None.
