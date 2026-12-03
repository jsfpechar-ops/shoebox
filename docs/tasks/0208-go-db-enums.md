# 0208: Go enums match the live database (`pg_enum` parity test)

Status: todo
Ticket: GO-DB-09 | Depends on: 0113, 0200 | Base commit: 0c9c758 | Branch: task/0208-go-db-enums | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add one DB test that compares the Go enum package (`backend/internal/enums`, brief 0113) with the enum types of the migrated database. 0113 checks Go against the text of `0001_enums.sql`; this test also catches a value added by any later migration (`alter type ... add value`), so a Go repository can never write a value Postgres does not know or miss one it does (rule 5).

## 2. Context

- 0113 API (verbatim from its brief): `func Names() []string` ("the 25 SQL enum type names in 05 order"), `func Values(name string) ([]string, bool)` ("the values of the named enum in order"), `func IsValue(name, value string) bool`.
- Repositories in this range (0210–0215, 0222) use those types (`enums.MemberRole`, `enums.DocumentStatus`, …); there is no second Go enum package.
- `dbtest.Open`, `dbtest.Query1` (0200/0201). `backend/internal/db/dbtest` is importable from any package under `backend/` (Go internal rule: the parent of `internal` is `backend/`).
- Query for the live catalog (service role), one JSON text value:
  ```sql
  select json_object_agg(typname, vals order by typname)::text from (
    select t.typname::text as typname, json_agg(e.enumlabel order by e.enumsortorder) as vals
    from pg_type t join pg_enum e on e.enumtypid = t.oid join pg_namespace n on n.oid = t.typnamespace
    where n.nspname = 'public' group by t.typname) x
  ```

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/enums/enums_db_test.go | create | `//go:build dbtest`, package `enums_test` |

No other file may change.

## 4. Steps

1. Create `enums_db_test.go` with one test `TestEnumsMatchTheDatabase`: run the query through `dbtest.Query1(t, dbtest.Open(t), q)`, `json.Unmarshal` into `map[string][]string`; build the Go side from `enums.Names()` and `enums.Values`; fail with one line per difference: a DB type Go lacks, a Go type the DB lacks, or a value list that differs (print both lists). Order of values matters (Postgres sorts enums by declaration).
2. Prove it bites (do not commit): temporarily append `"x"` to the Go-side list of `member_role` inside the test before comparing, run §6 command 2, see FAIL naming `member_role`, revert. (Never `alter type` the test database: an added enum value cannot be removed.)
3. Run §6.

## 5. Do not touch

`backend/internal/enums/enums.go` and its own test (0113), migrations. Rule 5: if the DB and Go differ, STOP and report; do not edit either side.

## 6. Commands

1. Local DB per the test-map row `backend/internal/db` (local-pg.sh start, export DATABASE_URL, `pnpm db:migrate`)
2. `cd backend && go test -tags dbtest -count=1 ./internal/enums/ 2>&1 | tail -30` → ok
3. `cd backend && go test ./internal/enums/ ./internal/dbimports/ 2>&1 | tail -30` → ok (untagged run skips the file)

## 7. Acceptance

- [ ] The parity test passes and failed once on the temporary probe (output in the report); type count in the report (25 at this base)

## 8. Stop and ask

Stop if: 0113 is not merged (`backend/internal/enums` missing); the DB and Go differ; 25 tool calls.

## 9. Report

`docs/tasks/0208-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

None beyond the test (it guards canonical names).

## Owner steps

None.
