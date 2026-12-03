# 0207: Go lint test: database access only inside `backend/internal/db`

Status: todo
Ticket: GO-DB-08 | Depends on: 0201 | Base commit: 0c9c758 | Branch: task/0207-go-db-import-ban | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a Go test that fails when any Go file outside `backend/internal/db/` imports a database driver. With the `scope` package (0201) this is the Go version of `check:tenant-sql`: a query can only run inside a tenant, user or service scope.

## 2. Context

- rules.md Database (after 0200): "No raw SQL outside `packages/db` and `backend/internal/db` (Go: only `backend/internal/db/...` imports pgx; enforced by brief 0207)."
- TS twin: `scripts/check-tenant-sql.ts` ("a Drizzle query on a tenant table that is not inside a withTenant()/withServiceRole() callback ... is an error").
- Pattern to copy: `backend/internal/nofloat/nofloat_test.go` (0100): walks `../../` with `filepath.WalkDir`, parses `.go` files with `go/parser`. Read it first and reuse its walk.
- Banned import paths (prefix match): `github.com/jackc/pgx`, `github.com/jackc/pgconn`, `github.com/lib/pq`, `database/sql`, `gorm.io`, `github.com/jmoiron/sqlx`. Allowed only when the file path (slash form, relative to `backend/`) starts with `internal/db/`.
- Test files count too: an API test must reach the database through `dbtest` and the scopes, not with its own pool. Exception: none.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/dbimports/dbimports_test.go | create | the ban |

No other file may change.

## 4. Steps

1. Create `backend/internal/dbimports/dbimports_test.go`, package `dbimports`, one test `TestDatabaseImportsOnlyInInternalDB`: walk `../../`, skip directories named `testdata` and `.git`, parse each `.go` file (including `_test.go`) with `parser.ImportsOnly`, and for each import path with a banned prefix in a file whose relative path does not start with `internal/db/`, record `file: import "path"`. Fail with all records, sorted. Also fail if the walk found fewer than 3 `.go` files under `internal/db/` (guards a wrong root).
2. Prove it: create `backend/internal/dbimports/tmp_probe.go` with `package dbimports` and `import _ "database/sql"`, run §6 command 2, expect FAIL naming `internal/dbimports/tmp_probe.go`; delete the file; rerun → ok.
3. Run §6.

## 5. Do not touch

Everything outside §3. No dependency.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. `cd backend && go test ./internal/dbimports/ 2>&1 | tail -30` → ok
3. `cd backend && go test ./... 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] The test passes on the tree and failed on the planted probe (output in the report)

## 8. Stop and ask

Stop if: an existing file outside `internal/db/` already imports a banned path (report it, do not move it); 25 tool calls.

## 9. Report

`docs/tasks/0207-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

None beyond the test itself.

## Owner steps

None.
