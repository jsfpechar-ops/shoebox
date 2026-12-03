# 0241: Migration: shadow_inputs, shadow_results and the shadow_runner database role

Status: todo
Ticket: GO-41 | Depends on: 0240 | Base commit: 0374ca9 | Branch: task/0241-shadow-tables-migration | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add the two shadow tables with RLS and an RLS test, and a database role `shadow_runner` that can only read `shadow_inputs` and the queue tables and insert into `shadow_results`. Hard rule 3 (RLS and test in the same PR) and rule 5 (a 05 edit with the migration).

## 2. Context

- Final columns are in `docs/tasks/0240-design.md` section Tables; copy them exactly (if the file is missing, STOP).
- Conventions: migrations live in `packages/db/migrations/` (newest today: `0015_onboarding.sql`; the next number is the next free one: `ls packages/db/migrations | tail -3`), drizzle schema in `packages/db/src/schema/`, data model doc `docs/v3/05-data-model.md` (tables under their module headings; add a new `## Shadow-mode tables (temporary, removed after G4)` at the end). Pattern to copy: the newest migration that creates a tenant table with policies and the matching test: `grep -ln "row level security\|policy" packages/db/migrations/*.sql | tail -2` and `ls packages/db/test | grep -i rls`.
- RLS: both tables `enable row level security`; no policy for `authenticated` or `anon` (no user may read them, they hold extracted document content); the service role bypasses RLS; role `shadow_runner` (`create role shadow_runner nologin` guarded by `do $$ ... if not exists`) gets `grant usage on schema public, pgboss`, `grant select on shadow_inputs`, `grant select on pgboss.job, pgboss.archive` (the archive table only if it exists: wrap in a `do` block that checks `to_regclass`), `grant insert, select on shadow_results`; and nothing else. A login for the role is created by the owner (§Owner steps), not in SQL, so no password is committed.
- `org_id` on both tables references `organizations(id) on delete cascade`.
- Down path: add a comment block at the top `-- Remove after gate G4: drop table shadow_results, shadow_inputs; drop role shadow_runner;`.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/db/migrations/<next>_shadow_tables.sql | create | DDL |
| packages/db/src/schema/shadow.ts | create | drizzle tables (match neighbours in the folder) |
| packages/db/src/schema/index.ts | edit | export the new file (one line) |
| packages/db/test/shadow-rls.test.ts | create | RLS test |
| docs/v3/05-data-model.md | edit | append the section |

No other file may change.

## 4. Steps

1. Read the pattern files named in §2 (head only). Create the migration SQL.
2. Create the drizzle schema file and add its export.
3. Create the RLS test (use the helper style of the neighbouring RLS tests): (a) an `authenticated` user of org A selects zero rows from both tables even when rows exist for org A; (b) insert as `authenticated` is denied; (c) role `shadow_runner` (via `set role` inside the test transaction) can select `shadow_inputs`, insert into `shadow_results`, and gets `permission denied` on `update shadow_results`, `delete from shadow_inputs`, `insert into shadow_inputs`, `update documents`, `select from documents`, `update pgboss.job` (skip the pgboss assertions when the schema does not exist in the test database, with a logged reason); (d) the unique `(job_id, runner_version)` rejects a duplicate.
4. Edit 05. Run §6.

## 5. Do not touch

Existing migrations and tables, `apps/`, hard rule 3 (do not add a policy that lets a user read these tables), hard rule 5.

## 6. Commands

- `pnpm --filter @shoebox/db test -- shadow-rls 2>&1 | tail -30`
- `pnpm --filter @shoebox/db typecheck 2>&1 | tail -30`
- `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] RLS test passes (needs the database test setup: if it cannot run here report the exact reason and mark `blocked`)
- [ ] `shadow_runner` has no privilege other than those in §2 (the test proves 6 denials)
- [ ] 05 has the new section

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0241-report.md`, 600 tokens max, as in 0100.

## Risk list

The migration (RLS and grants) and `shadow-rls.test.ts`: reviewer reads all of it.

## Owner steps

After merge, the owner applies the migration the usual way (the same command as for the last migration) and then creates the login:
1. Open the Supabase dashboard, SQL editor.
2. Run `alter role shadow_runner login password '<a new long random password>';` (generate the password in your password manager, never paste it in chat).
3. Save the connection string `postgres://shadow_runner:<password>@<host>:5432/postgres` as secret `SHADOW_DATABASE_URL` in the place where worker secrets live (0249 tells where).
