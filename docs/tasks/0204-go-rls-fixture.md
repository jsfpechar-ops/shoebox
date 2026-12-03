# 0204: RLS fixture for the Go suite (org A and org B, every tenant table)

Status: todo
Ticket: GO-DB-05 | Depends on: 0203 | Base commit: 0c9c758 | Branch: task/0204-go-rls-fixture | PR base: main
Executor: Sonnet 5.5 (reason: cross-language design, TS fixture consumed by Go tests) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Reuse the TypeScript RLS fixture (one testkit factory row per tenant table for org A and org B, four users each) for Go: a TS entry point seeds it and leaves it in place, and Go test helpers discover every tenant table from the catalog and fail when the fixture misses one. 0205 and 0206 then prove isolation for every table without a second set of factories.

## 2. Context

- The fixture exists: `packages/db/test/rls/helpers.ts` (read only). Exports used here, verbatim:
  ```ts
  export const ORG_A = 'aaaaaaaa-0000-4000-8000-00000000000a';
  export const ORG_B = 'bbbbbbbb-0000-4000-8000-00000000000b';
  export const ROLES = ['owner', 'member', 'accountant', 'viewer'] as const;
  export const USERS = {
    A: { owner: 'aaaaaaaa-0000-4000-8000-0000000a0001', member: 'aaaaaaaa-0000-4000-8000-0000000a0002',
         accountant: 'aaaaaaaa-0000-4000-8000-0000000a0003', viewer: 'aaaaaaaa-0000-4000-8000-0000000a0004' },
    B: { owner: 'bbbbbbbb-0000-4000-8000-0000000b0001', member: 'bbbbbbbb-0000-4000-8000-0000000b0002',
         accountant: 'bbbbbbbb-0000-4000-8000-0000000b0003', viewer: 'bbbbbbbb-0000-4000-8000-0000000b0004' },
  };
  export function serviceSql(url: string): Sql
  /** Migrates, removes leftovers, then builds org A and org B (one row per tenant table, four users each). */
  export async function seedTenants(sql: Sql, url: string): Promise<Tenants>
  ```
  (USERS above is reformatted onto fewer lines; the values are exact.)
- `packages/db/src/rls-catalog.ts`: a tenant table has `org_id`, or is in `ORG_COLUMN = { organizations: 'id' }`.
- Vitest 4 has no `vite-node`; TS entry points that need workspace imports run as vitest files. The root `vitest.workspace.ts` project `db` includes only `packages/db/test/**/*.db.test.ts` and `apps/worker/test/**/*.db.test.ts`, so a file under `packages/db/test-go/` is never part of `pnpm test:db`.
- Every TS `*.db.test.ts` calls `seedTenants`/`cleanupTenants`, so the Go fixture must be seeded **after** `pnpm test:db` (CI) and Go tests must never delete org A or B.
- CI job `db` step added by 0200 (verbatim): `      - name: Go DB tests (backend, build tag dbtest)`.
- "No `select *` in app code" (rules.md): the helpers below are test code; the one `select *` lives in a `_test.go` file only.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/db/vitest.go-fixture.config.ts | create | include `test-go/**/*.db.test.ts` |
| packages/db/test-go/seed-rls-fixture.db.test.ts | create | seeds, never cleans |
| packages/db/package.json | edit | script `seed:go-fixture` |
| packages/db/src/rls-catalog.ts | edit | one comment line on ORG_COLUMN |
| backend/internal/db/rlsfixture_test.go | create | Go helpers + coverage test |
| .github/workflows/ci.yml | edit | seed step before the Go DB tests |
| docs/context/test-map.md | edit | the `backend/internal/db` row |

No other file may change.

## 4. Steps

1. `vitest.go-fixture.config.ts`: like `packages/db/vitest.config.ts` (read it) but `include: ['test-go/**/*.db.test.ts']`, `fileParallelism: false`.
2. `seed-rls-fixture.db.test.ts`, exactly:
   ```ts
   // Seeds org A and org B for the Go RLS suite (backend/internal/db/rls*_test.go) and LEAVES them.
   // Run with `pnpm --filter @shoebox/db seed:go-fixture` after `pnpm test:db`, never inside it.
   import { expect, it } from 'vitest';
   import { seedTenants, serviceSql } from '../test/rls/helpers';

   it('seeds org A and org B and leaves them for the Go RLS suite', async () => {
     const url = process.env.DATABASE_URL;
     expect(url, 'DATABASE_URL must be set').toBeTruthy();
     const sql = serviceSql(url as string);
     try {
       const { tables } = await seedTenants(sql, url as string);
       expect(tables.length).toBeGreaterThan(10);
     } finally {
       await sql.end();
     }
   });
   ```
3. `package.json` scripts: `"seed:go-fixture": "vitest run --config vitest.go-fixture.config.ts"`.
4. `rls-catalog.ts`: above `export const ORG_COLUMN` add `// Mirrored in backend/internal/db/rlsfixture_test.go (orgColumnOf); change both.`
5. `rlsfixture_test.go` (`//go:build dbtest`, package `db_test`), exactly these helpers (bodies yours; quote every identifier with `pgx.Identifier{"public", table}.Sanitize()` / `pgx.Identifier{col}.Sanitize()`, values always as `$n`):
   ```go
   const fixOrgA = "aaaaaaaa-0000-4000-8000-00000000000a"
   const fixOrgB = "bbbbbbbb-0000-4000-8000-00000000000b"
   var fixRoles = []string{"owner", "member", "accountant", "viewer"}
   var fixUsers = map[string]map[string]string{ /* USERS from §2, keys "A", "B" */ }

   type tenantTable struct{ Name, OrgColumn string }

   // tenantTables: every table of schema public with an org_id column, plus organizations (org column id), sorted.
   func tenantTables(t *testing.T, d *db.DB) []tenantTable
   // requireFixture fails (t.Fatalf) for each table without a row for fixOrgA and for fixOrgB, with the hint
   // "run pnpm --filter @shoebox/db seed:go-fixture (and add a testkit factory for a new table)".
   func requireFixture(t *testing.T, d *db.DB, tables []tenantTable)
   // rowJSON: to_jsonb of one row of table for org, read as the service role (order by ctid limit 1).
   func rowJSON(t *testing.T, d *db.DB, tt tenantTable, org string) string
   // The probes; conn is scope.Conn(tx) inside a scope that the caller rolls back.
   func visibleOrgs(ctx context.Context, conn pgx.Tx, tt tenantTable) ([]string, error) // select distinct col::text, null as "null", sorted
   func updateCount(ctx context.Context, conn pgx.Tx, tt tenantTable, org string) (int64, error) // update set col = col where col = $1
   func deleteCount(ctx context.Context, conn pgx.Tx, tt tenantTable, org string) (int64, error)
   func insertCopy(ctx context.Context, conn pgx.Tx, tt tenantTable, rowJSON string) error // insert into t select * from jsonb_populate_record(null::public.t, $1::jsonb)
   // errRollback is returned by probe callbacks so WithUser/WithTenant always roll back.
   var errRollback = errors.New("rollback")
   func TestRLSFixtureCoversEveryTenantTable(t *testing.T) // tenantTables non-empty, contains organizations, documents, memberships; requireFixture passes
   ```
   `orgColumnOf(name)` returns `"id"` for `organizations`, else `"org_id"` (the comment from step 4 points here).
6. CI job `db`: directly before the step `Go DB tests (backend, build tag dbtest)` insert:
   ```yaml
      - name: Seed the Go RLS fixture (org A and org B; after the TS DB suite)
        run: pnpm --filter @shoebox/db seed:go-fixture
   ```
7. test-map: in the `backend/internal/db` row insert `, \`pnpm --filter @shoebox/db seed:go-fixture\`` after `pnpm db:migrate`.
8. Run §6.

## 5. Do not touch

`packages/db/test/` (read only), `packages/testkit/`, migrations, `backend/internal/db/*.go` other than the new test file. Hard rules 3 and 4 (the fixture is synthetic factory data, never real data).

## 6. Commands

1. Local DB per the test-map row (local-pg.sh start, export DATABASE_URL, `pnpm db:migrate`)
2. `pnpm --filter @shoebox/db seed:go-fixture 2>&1 | tail -15` → 1 passed
3. `cd backend && go test -tags dbtest -count=1 -p 1 -run TestRLSFixture ./internal/db/ 2>&1 | tail -30` → ok
4. `pnpm --filter @shoebox/db test -- rls 2>&1 | tail -15` → still passes (and wipes A/B); then step 2 again
5. `pnpm --filter @shoebox/db typecheck 2>&1 | tail -30` and `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] The coverage test passes after the seed and fails (naming the tables) on a fresh `pnpm db:migrate` without the seed: show both outputs
- [ ] `pnpm test:db` does not pick up `test-go/` (command 4 output has no `seed-rls-fixture`)
- [ ] Report the tenant table count Go found and that it equals the TS `tenantTablesOf` count (from the seed test: print `tables.length` once with `--reporter=verbose` or a temporary log you remove)

## 8. Stop and ask

Stop if: `seedTenants` cannot run from `test-go/` (import or path error, report it); `jsonb_populate_record` cannot read a table's row (report the table and type); a TS file outside §3 would change; 25 tool calls.

## 9. Report

`docs/tasks/0204-report.md` (600 tokens max), as in 0200, plus the table count. Set `Status: review`.

## Risk list

`backend/internal/db/rlsfixture_test.go` (the probes 0205/0206 rely on), `.github/workflows/ci.yml`.

## Owner steps

None.
