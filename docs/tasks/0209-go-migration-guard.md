# 0209: Go migration guard: refuse to run on a schema that is behind

Status: todo
Ticket: GO-DB-10 | Depends on: 0201 | Base commit: 0c9c758 | Branch: task/0209-go-migration-guard | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Write down the migration story for Go and enforce its one runtime rule: a Go process built for migration N refuses to start when the database has fewer applied migrations than it was built for. Drizzle (`packages/db/migrations`, `pnpm db:migrate`) stays the single source of the schema; Go never migrates.

## 2. Context

- `packages/db/src/migrate.ts` (verbatim): "Applies every migration listed in `migrations/meta/_journal.json` that is not yet recorded, in journal order, each in its own transaction. Forward-only." Ledger: `MIGRATIONS_SCHEMA = 'drizzle'`, table `drizzle.__drizzle_migrations`.
- CI job `db` already checks `select count(*) from drizzle.__drizzle_migrations` equals the journal entry count.
- `[verify]` the ledger columns with `psql "$DATABASE_URL" -c '\d drizzle.__drizzle_migrations'` (expected `id`, `hash`, `created_at bigint` = the journal `when`); record the output in the report.
- Go `embed` cannot reach outside the module (`backend/`), so Go embeds a **copy** of the journal; a unit test fails when the copy differs from `packages/db/migrations/meta/_journal.json` (same pattern as the money vectors in 0101/0102).
- `app_worker` and `app_api` have no grant on schema `drizzle`; the guard runs on the service pool (`WithService(ctx, db.ReasonMigration, ...)`). A process without a service pool skips the guard and says so in its startup log (the deploy brief decides; not this one).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/migrations_journal.json | create | byte copy of the journal |
| backend/internal/db/migrations.go | create | RequireMigrated |
| backend/internal/db/migrations_unit_test.go | create | copy in sync; parse |
| backend/internal/db/migrations_test.go | create | `//go:build dbtest` |
| backend/README.md | edit | "Migrations" paragraph |

No other file may change.

## 4. Steps

1. `cp packages/db/migrations/meta/_journal.json backend/internal/db/migrations_journal.json`.
2. `migrations.go`:
   ```go
   //go:embed migrations_journal.json
   var journalJSON []byte

   var ErrSchemaBehind = errors.New("db: database schema is behind this build; run pnpm db:migrate")

   // Expected returns the number of journal entries and the largest "when" this build knows.
   func Expected() (count int, lastWhen int64, err error)
   // RequireMigrated compares drizzle.__drizzle_migrations with Expected(). Fewer rows, or a smaller
   // max(created_at), returns an error wrapping ErrSchemaBehind with both counts (no other detail).
   // A database ahead of the build is fine (forward-only migrations keep old columns).
   func (d *DB) RequireMigrated(ctx context.Context) error
   ```
3. `migrations_unit_test.go`: `bytes.Equal(journalJSON-from-file, os.ReadFile("../../../packages/db/migrations/meta/_journal.json"))` with the message "run: cp packages/db/migrations/meta/_journal.json backend/internal/db/migrations_journal.json"; `Expected()` count equals the number of `"tag"` entries and is ≥ 9.
4. `migrations_test.go` (dbtest): on the migrated test DB `RequireMigrated` returns nil; inside `WithService(ReasonMigration)` in a transaction you roll back, `delete from drizzle.__drizzle_migrations where created_at = (select max(created_at) from drizzle.__drizzle_migrations)` then run the same comparison query and assert it would report "behind" (test the comparison through an unexported helper `checkLedger(count int, maxWhen int64) error` that `RequireMigrated` uses; unit-test that helper too: equal → nil, fewer → ErrSchemaBehind, more → nil).
5. README "Migrations": Drizzle owns the schema; order of a deploy = `pnpm db:migrate` then the Go process; Go refuses to start on a behind schema; when you add a migration, recopy the journal (the unit test tells you).
6. Run §6.

## 5. Do not touch

`packages/db/` (read only), migrations. Never write to the ledger outside the rolled-back test transaction.

## 6. Commands

1. `cd backend && go test ./internal/db/ 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 -run Migrat ./internal/db/ 2>&1 | tail -30`
3. `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] Copy-in-sync test passes, and fails after appending a space to the copy (show, then revert)
- [ ] `RequireMigrated` nil on the migrated DB; `checkLedger` cases pass; `[verify]` ledger columns in the report

## 8. Stop and ask

Stop if: the ledger columns differ from §2; the test would need to commit a ledger change; 25 tool calls.

## 9. Report

`docs/tasks/0209-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/migrations.go`.

## Owner steps

None.
