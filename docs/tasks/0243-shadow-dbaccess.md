# 0243: Go shadow database access: a narrow interface and a privilege test

Status: todo
Ticket: GO-43 | Depends on: 0241, 0190 | Base commit: 0374ca9 | Branch: task/0243-shadow-dbaccess | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/internal/shadow` with the only database interface the shadow runner may use: list captured inputs, read completed jobs, insert a result. A test connected as role `shadow_runner` proves the database itself refuses everything else (invariant S1).

## 2. Context

- Tables and role: migration of 0241 (`shadow_inputs`, `shadow_results`, role `shadow_runner`); final columns in `docs/tasks/0240-design.md` section Tables (read that section only).
- Tests use `TEST_SHADOW_DATABASE_URL` (a connection as `shadow_runner`) and `TEST_DATABASE_URL` (admin, to seed); both empty: `t.Skip` with the reason printed. CI: extend the `go` job of 0190 with a step that applies the migration SQL file of 0241 to the service database and creates the login with a throw-away password for the job (`alter role shadow_runner login password 'ci-only'`; the CI database is destroyed after the job).
- Interface (package `shadow`):

```go
type Input struct { OrgID, DocumentID, JobID string; Extraction, Expected json.RawMessage }
type Result struct { OrgID, DocumentID, JobID, RunnerVersion, Outcome string; DiffPaths []string; GoDurationMs int; JobCompletedOn time.Time }
type DB interface {
    CompletedJobs(ctx context.Context, after time.Time, limit int) ([]queue.JobRow, error) // doc.extract, state completed, ordered by completed_on; reads job and archive
    InputFor(ctx context.Context, jobID string) (*Input, error)                          // nil, nil when absent
    LastCompletedOn(ctx context.Context, runnerVersion string) (time.Time, error)         // cursor, zero when none
    InsertResult(ctx context.Context, r Result) error                                      // on conflict (job_id, runner_version) do nothing
}
```
- `New(db *sql.DB) DB`. `CompletedJobs` reuses `queue.Reader` (0190) for job reads: construct it from the same `*sql.DB`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/shadow/db.go | create | interface and implementation |
| backend/internal/shadow/db_test.go | create | tests |
| .github/workflows/ci.yml | edit | extend job `go` |

No other file may change.

## 4. Steps

1. Test first: (a) seed an input and a completed job (admin), `InputFor` finds it, a missing id returns `nil, nil`; (b) `InsertResult` twice with the same `(job_id, runner_version)` stores one row; (c) `CompletedJobs` respects `after` and `limit` and returns only `doc.extract` completed jobs; (d) `TestRoleCannotWrite`: with the shadow connection each of these statements fails with SQLSTATE 42501 (permission denied): `update shadow_results set outcome='x'`, `delete from shadow_results`, `insert into shadow_inputs ...`, `update shadow_inputs ...`, `select 1 from documents limit 1`, `update pgboss.job set state='created'` (use the test schema name when the tests run in a random pgboss schema: grant the role on that schema in the seed step), `drop table shadow_results`; (e) the package source contains no `UPDATE`/`DELETE`/`INSERT` except the one in `InsertResult` (a test greps the file).
2. Implement until the tests pass; do not edit the test.
3. Extend CI. Run §6.

## 5. Do not touch

`packages/`, `apps/`, the migration, `internal/queue` (use only).

## 6. Commands

- `cd backend && go test ./internal/shadow/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] Privilege test passes with a database (else skipped and CI required)
- [ ] Source grep test passes

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0243-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/shadow/db.go` and the CI edit.

## Owner steps

None.
