# 0202: Migration 0020: database role `app_api` for the Go HTTP API

Status: todo
Ticket: GO-DB-03 | Depends on: 0200 | Base commit: 0c9c758 | Branch: task/0202-app-api-role | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a login role `app_api` that has no table privilege of its own and can only become `authenticated` (or `anon`) inside a transaction. The Go API (0203 `WithUser`) then runs every user request under the same RLS policies as a Supabase session, and a bug that forgets the role switch reads nothing instead of everything.

## 2. Context

- **Precondition (rule 7, new setting):** `grep -n "app_api" docs/context/decisions.md` must print an owner line. If it prints nothing, STOP (owner step 1 below).
- Why not an existing role: `postgres` (DATABASE_URL) bypasses RLS; Supabase's `authenticator` may also `set role service_role` (bypasses RLS); `app_worker` is scoped by org, not by user, so owner-only and accountant rules (05 §10.2) would not apply.
- Pattern to copy: `packages/db/migrations/0003_app_worker.sql`, verbatim start:
  ```sql
  do $$
  begin
    if not exists (select 1 from pg_roles where rolname = 'app_worker') then
      create role app_worker login noinherit nobypassrls;
    end if;
  end $$;
  ```
- Postgres 16+: `grant authenticated to app_api` gives the SET option (may `set role`); with `noinherit` the member does not inherit privileges. `[verify]` in the Postgres 16 docs (GRANT, "WITH INHERIT / SET") that a `noinherit` member gets `INHERIT FALSE, SET TRUE` by default, and record the URL. `[verify]` on the CI local Supabase (Postgres 17) that the migration runs as `postgres` without "permission denied to grant role" (CI job `db` proves it; if it fails there, STOP).
- Journal: `packages/db/migrations/meta/_journal.json`, last entry verbatim:
  ```json
      {
        "idx": 8,
        "version": "7",
        "when": 1760745600008,
        "tag": "0015_onboarding",
        "breakpoints": true
      }
  ```
  Numbers 0009–0014 are reserved by the Phase 1 thread; use **0020**. If any `00[2-9]*` migration already exists at your base, STOP.
- Test pattern to copy: `packages/db/test/with-tenant.db.test.ts` (its `describe.skipIf(DATABASE_URL === undefined)`, `runMigrations(serviceUrl)` in `beforeAll`, and `workerUrlFrom`).
- CI job `db` env and step (verbatim):
  ```yaml
      WORKER_DATABASE_URL: postgresql://app_worker:ci-local-only@127.0.0.1:54322/postgres
  ```
  ```yaml
      - name: Give app_worker a CI-only password (local Supabase uses scram, app_worker has none)
        run: psql "$DATABASE_URL" -c "alter role app_worker password 'ci-local-only'"
  ```
- Rule 5: a schema change is a migration plus a 05 edit. Anchor in `docs/v3/05-data-model.md` §10.1 (verbatim): `- **Default write roles** = \`owner\`, \`member\`. \`accountant\` and \`viewer\` read everything in the org.`

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/db/migrations/0020_app_api.sql | create | the role |
| packages/db/migrations/meta/_journal.json | edit | idx 9 entry |
| packages/db/test/migrations/app-api.db.test.ts | create | role tests |
| docs/v3/05-data-model.md | edit | one bullet in §10.1 |
| .github/workflows/ci.yml | edit | job `db`: env + password |

No other file may change.

## 4. Steps

1. Create the migration, exactly:
   ```sql
   -- 0020_app_api: login role of the Go HTTP API (docs/tasks/go-migration-plan.md, brief 0202).
   -- app_api has no table privilege and no BYPASSRLS. Inside one transaction it sets the verified
   -- JWT claims and then `set local role authenticated` (or anon), so the user policies of 05 §10
   -- apply exactly as for a Supabase session (backend/internal/db WithUser). It is not a member of
   -- service_role or app_worker. The password is set by the owner outside migrations. Forward-only.
   do $$
   begin
     if not exists (select 1 from pg_roles where rolname = 'app_api') then
       create role app_api login noinherit nobypassrls;
     end if;
   end $$;
   grant authenticated to app_api;
   grant anon to app_api;
   ```
2. Journal: append after the **current** last entry `{ "idx": <last idx + 1>, "version": "7", "when": <last when + 1>, "tag": "0020_app_api", "breakpoints": true }` (same formatting; at this base that is idx 9, when 1760745600009, but another brief such as 0241 may have added an entry first). Run `pnpm --filter @shoebox/db exec drizzle-kit check 2>&1 | tail -5`.
3. Create `app-api.db.test.ts` with these cases (API URL = `process.env.API_DATABASE_URL ?? ` DATABASE_URL with user `app_api` and no password, as `workerUrlFrom` does):
   - `creates role app_api with login, noinherit, no BYPASSRLS, not superuser` (pg_roles as the app_worker test).
   - `app_api is a member of exactly anon and authenticated`: `select r.rolname from pg_auth_members m join pg_roles r on r.oid = m.roleid join pg_roles u on u.oid = m.member where u.rolname = 'app_api' order by 1` → `['anon', 'authenticated']`.
   - `as app_api without set role a tenant table raises 42501`: `select count(*) from organizations` on the app_api connection → SQLSTATE `42501`.
   - `as app_api, set local role authenticated without claims sees 0 organizations` (inside `sql.begin`).
   - `app_api cannot become service_role, app_worker or postgres`: each `set local role <r>` → `42501`.
4. 05 §10.1: insert before the anchor bullet:
   `- The Go API connects as \`app_api\` (\`API_DATABASE_URL\`, migration 0020_app_api): \`login noinherit nobypassrls\`, member of \`authenticated\` and \`anon\` only, no table privilege of its own. Each request runs in one transaction that sets \`request.jwt.claims\` and \`request.jwt.claim.sub\` from the verified token and then \`set local role authenticated\` (\`WithUser\`, backend/internal/db), so the user policies above apply as for a Supabase session.`
5. CI job `db`: add env `API_DATABASE_URL: postgresql://app_api:ci-local-only@127.0.0.1:54322/postgres` under `WORKER_DATABASE_URL`; rename the password step to `Give app_worker and app_api CI-only passwords (local Supabase uses scram)` and make its run `psql "$DATABASE_URL" -c "alter role app_worker password 'ci-local-only'" -c "alter role app_api password 'ci-local-only'"`.
6. Run §6.

## 5. Do not touch

Every other migration (forward-only), `packages/db/src/`, the RLS suite, `backend/`. Hard rules 3, 5, 7. No dependency.

## 6. Commands

1. `packages/db/scripts/local-pg.sh start 2>&1 | tail -3`, `export DATABASE_URL=postgresql://postgres@127.0.0.1:54399/shoebox_test`
2. `pnpm --filter @shoebox/db test -- migrations rls 2>&1 | tail -30` → all pass, including `app-api`
3. `pnpm --filter @shoebox/db exec drizzle-kit check 2>&1 | tail -5` → no error
4. `pnpm --filter @shoebox/db typecheck 2>&1 | tail -30`
5. `python3 scripts/context_lint.py 2>&1 | tail -30` → OK

## 7. Acceptance

- [ ] Five new cases pass; the existing migrations and RLS suites still pass (meta-test included)
- [ ] 05 §10.1 bullet added; CI `db` job sets `API_DATABASE_URL` and the password
- [ ] `[verify]` findings (Postgres GRANT defaults) recorded with their URL

## 8. Stop and ask

Stop if: the precondition grep is empty; a later migration number exists; any RLS meta-test fails (the new role must not change the catalog audit); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0202-report.md` (600 tokens max), as in 0200, plus the `[verify]` findings. Set `Status: review`.

## Risk list

`packages/db/migrations/0020_app_api.sql` (role and grants), `.github/workflows/ci.yml`.

## Owner steps

1. Before the brief starts: tell the orchestrator "approve app_api" so it adds to `docs/context/decisions.md`: `- 2026-12-xx [db] New login role app_api (member of authenticated and anon only) and env API_DATABASE_URL for the Go API; brief 0202. (owner)`.
2. After merge, in the Supabase dashboard of each project: SQL editor → run `alter role app_api password '<new long random password>';` → store the URL `postgresql://app_api:<password>@<host>:5432/postgres` as secret `API_DATABASE_URL` where the Go API will run (not before the API deploy brief).
