# 0228: End-to-end contract test: TypeScript client against the running Go API

Status: todo
Ticket: GO-API-13 | Depends on: 0204, 0223, 0224, 0226 | Base commit: 0c9c758 | Branch: task/0228-api-contract-e2e | PR base: main
Executor: Sonnet 5.5 (reason: cross-language design, TS client against the Go server and the RLS fixture) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Prove the whole path in CI: the generated TypeScript client, a real HS256 token, the Go API binary, `app_api` and RLS on the migrated database. A user of org A gets A's data with amounts as strings and is refused org B. This is what the web will rely on at cut-over.

## 2. Context

- Fixture (0204): org A `aaaaaaaa-0000-4000-8000-00000000000a`, org B `bbbbbbbb-0000-4000-8000-00000000000b`, owner of A `aaaaaaaa-0000-4000-8000-0000000a0001`, seeded by `pnpm --filter @shoebox/db seed:go-fixture` (CI job `db`, step `Seed the Go RLS fixture ...`). Copy these three ids as constants with a comment pointing at `packages/db/test/rls/helpers.ts`; do not import that file (it pulls postgres and testkit into api-client).
- `cmd/api` env (0218/0221): `API_ADDR`, `API_DATABASE_URL`, `SUPABASE_URL`, `SUPABASE_JWT_SECRET` (≥ 32 bytes). The test mints HS256 tokens itself with `node:crypto` (no dependency), so the secret is a throwaway value chosen by CI and the test; it is not Supabase's secret. Issuer = `SUPABASE_URL + '/auth/v1'`, `aud` `authenticated`, `role` `authenticated`, `sub`, `session_id`, `iat`, `exp`.
- The CI job `db` env has `API_DATABASE_URL` (0202). Steps added by 0200/0204: `Seed the Go RLS fixture ...`, `Go DB tests (backend, build tag dbtest)`.
- `createApiClient`, `isProblem` from `@shoebox/api-client` (0226).
- A token value or the secret is never printed; on failure print only status and problem code.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/api-client/test-contract/contract.test.ts | create | the cases |
| packages/api-client/test-contract/token.ts | create | `mintToken(claims, secret)` with node:crypto |
| packages/api-client/vitest.contract.config.ts | create | include `test-contract/**/*.test.ts` |
| packages/api-client/package.json | edit | script `test:contract` |
| .github/workflows/ci.yml | edit | job `db`: build, start, test, stop |
| docs/context/test-map.md | edit | the `packages/api-client` row |

No other file may change.

## 4. Steps

1. `token.ts`: `export function mintToken(claims: Record<string, unknown>, secret: string): string`: base64url header `{"alg":"HS256","typ":"JWT"}`, base64url payload, HMAC-SHA256 signature (`createHmac`), joined with dots.
2. `contract.test.ts` reads `SHOEBOX_API_URL`, `SHOEBOX_CONTRACT_JWT_SECRET`, `SUPABASE_URL` (fail with a clear message when missing). Cases:
   - `GET /v1/health` with a client whose token is `"x"` → 200 `{status:'ok'}` (health ignores tokens).
   - `GET /v1/me` with token `"x"` → 401 and `isProblem(error)` with code `unauthenticated`.
   - Owner of A → `GET /v1/me` → memberships contain `{orgId: ORG_A, role: 'owner'}` and no entry for ORG_B.
   - Owner of A → `GET /v1/orgs/{ORG_A}/documents` → 200; every item with a `total` has `typeof total.value === 'string'` matching `^-?(0|[1-9][0-9]{0,12})\.[0-9]{2}$`; the raw response text has no `null`.
   - Owner of A → first item's detail → 200; every `vatLines[].base` and `vat` is such a string.
   - Owner of A → `GET /v1/orgs/{ORG_B}/documents` → 403 `forbidden`.
   - Owner of A → detail `/v1/orgs/{ORG_A}/documents/<a random v4 uuid>` → 404 `not_found`.
   - Expired token (exp = now − 120 s) → 401; token with `iss` of another host → 401; token signed with another secret → 401.
   If the fixture has no document for A, the list cases assert `items` is an array and skip nothing else; say in the report how many items A had.
3. `vitest.contract.config.ts` as `vitest.config.ts` with `include: ['test-contract/**/*.test.ts']`; `package.json` script `"test:contract": "vitest run --config vitest.contract.config.ts"`. The default `test` script must not pick up `test-contract/`.
4. CI job `db`, after `Go DB tests (backend, build tag dbtest)`:
   ```yaml
      - name: Contract test (TS client against the Go API)
        env:
          API_ADDR: 127.0.0.1:18080
          SUPABASE_URL: http://127.0.0.1:54321
          SUPABASE_JWT_SECRET: ci-contract-only-secret-0123456789abcdef
          SHOEBOX_CONTRACT_JWT_SECRET: ci-contract-only-secret-0123456789abcdef
          SHOEBOX_API_URL: http://127.0.0.1:18080
        run: |
          (cd backend && go build -o "$RUNNER_TEMP/shoebox-api" ./cmd/api)
          "$RUNNER_TEMP/shoebox-api" > "$RUNNER_TEMP/api.log" 2>&1 &
          api_pid=$!
          for i in $(seq 1 30); do curl -sf http://127.0.0.1:18080/v1/health >/dev/null && break; sleep 1; done
          status=0
          pnpm --filter @shoebox/api-client test:contract || status=$?
          kill "$api_pid" || true
          tail -20 "$RUNNER_TEMP/api.log"
          exit $status
   ```
5. test-map: append to the `packages/api-client` row: `; contract: local DB + seed (row \`backend/internal/db\`), start \`cd backend && go run ./cmd/api\` with the env of the CI step, then \`pnpm --filter @shoebox/api-client test:contract\``.
6. Run §6.

## 5. Do not touch

`backend/` code, `src/` of api-client, `apps/web`. Rule 4 (no token or secret printed; the CI secret is a throwaway literal for an ephemeral database only).

## 6. Commands

1. Local DB per the test-map row `backend/internal/db`, then `pnpm --filter @shoebox/db seed:go-fixture 2>&1 | tail -5`
2. `cd backend && (API_ADDR=127.0.0.1:18080 API_DATABASE_URL=postgresql://app_api@127.0.0.1:54399/shoebox_test SUPABASE_URL=http://127.0.0.1:54321 SUPABASE_JWT_SECRET=local-contract-only-secret-0123456789ab go run ./cmd/api > "${TMPDIR:-/tmp}/api.log" 2>&1 &)`, wait until `curl -sf http://127.0.0.1:18080/v1/health` answers
3. `SHOEBOX_API_URL=http://127.0.0.1:18080 SHOEBOX_CONTRACT_JWT_SECRET=local-contract-only-secret-0123456789ab SUPABASE_URL=http://127.0.0.1:54321 pnpm --filter @shoebox/api-client test:contract 2>&1 | tail -30` → all pass
4. Stop the server; `pnpm --filter @shoebox/api-client test 2>&1 | tail -10` (default suite unchanged) and `pnpm --filter @shoebox/api-client typecheck 2>&1 | tail -10`

## 7. Acceptance

- [ ] All contract cases pass locally; the CI step is in place; the default `test` does not run them
- [ ] Report: item count for org A, and the last 5 lines of the API log (no token or secret in it)

## 8. Stop and ask

Stop if: a case fails because of Go behaviour (report it; the fix belongs to the Go brief, not here); the fixture lacks org A; a test seems wrong; 25 tool calls.

## 9. Report

`docs/tasks/0228-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`.github/workflows/ci.yml` (background process in CI), `packages/api-client/test-contract/token.ts`.

## Owner steps

None.
