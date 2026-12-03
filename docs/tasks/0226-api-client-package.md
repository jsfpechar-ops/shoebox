# 0226: `packages/api-client`: generated TypeScript client with a freshness check

Status: todo
Ticket: GO-API-11 | Depends on: 0216 | Base commit: 0c9c758 | Branch: task/0226-api-client-package | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `@shoebox/api-client`: TypeScript types generated from `backend/api/openapi.yaml` and a small typed client over them, plus a CI step that fails when the generated file is stale. `apps/web` will call the Go API only through this package (wiring is the cut-over, not this brief).

## 2. Context

- Plan: "The TypeScript client and types are generated from it, never hand-written. CI fails if the generated client is stale."
- **Precondition (rule 7):** `grep -n "openapi-fetch" docs/context/decisions.md` must print an owner line. If not, STOP (owner step 1). `openapi-typescript` (dev-only code generator) is covered by the 2026-12-03 line "OpenAPI codegen"; `openapi-fetch` is a runtime dependency and needs its own line.
- Pins: run `pnpm view openapi-typescript version` and `pnpm view openapi-fetch version`, use those exact versions (no `^`), and write them in the report. `[verify]` both are published by the `openapi-ts` project (npm page → repository) and record the URL.
- Package pattern to copy: `packages/testkit/package.json` (fields `name`, `version`, `private`, `type`, `description`, `exports` with `types`/`default` → `./src/index.ts`, scripts `typecheck`, `test`), `packages/db/tsconfig.json` (`extends ../../tsconfig.base.json`, `include ["src","test"]`), `packages/db/vitest.config.ts`. Workspace already globs `packages/*`.
- Biome lints every file except the ignored list in `biome.json` (verbatim): `"includes": ["**", "!docs", "!research", "!testdata", "!.cursor", "!pnpm-lock.yaml"]`. Add `"!packages/api-client/src/schema.gen.ts"`.
- CI job `typecheck:` in `.github/workflows/ci.yml` uses `./.github/actions/setup` then pnpm steps; add the freshness step there.
- Money: `DecimalString` must come out as `string` in TypeScript (no `number` anywhere in the generated money types).

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/api-client/package.json | create | deps pinned, scripts |
| packages/api-client/tsconfig.json | create | as packages/db |
| packages/api-client/vitest.config.ts | create | as packages/db, without fileParallelism |
| packages/api-client/src/schema.gen.ts | create | generated, committed |
| packages/api-client/src/index.ts | create | createApiClient, types, isProblem |
| packages/api-client/test/client.test.ts | create | below |
| biome.json | edit | ignore the generated file |
| pnpm-lock.yaml | edit | by `pnpm install` |
| .github/workflows/ci.yml | edit | job `typecheck`: freshness step |
| docs/context/test-map.md | edit | one row |

No other file may change.

## 4. Steps

1. `package.json`: name `@shoebox/api-client`, description "Typed client for the Go API, generated from backend/api/openapi.yaml.", scripts `"gen": "openapi-typescript ../../backend/api/openapi.yaml -o src/schema.gen.ts"`, `typecheck`, `test`; dependencies `openapi-fetch` (exact); devDependencies `openapi-typescript` (exact), `typescript: catalog:`, `vitest: catalog:`. Then `pnpm install 2>&1 | tail -5` and `pnpm --filter @shoebox/api-client gen 2>&1 | tail -5`.
2. `src/index.ts`:
   ```ts
   import createClient, { type Client } from 'openapi-fetch';
   import type { components, paths } from './schema.gen';

   export type { components, paths };
   export type Problem = components['schemas']['Problem'];
   export type ProblemCode = components['schemas']['ProblemCode'];
   export type DecimalString = components['schemas']['DecimalString'];
   export type ApiClient = Client<paths>;

   export interface ApiClientOptions {
     /** Origin of the Go API, e.g. http://127.0.0.1:8080. Server-side only. */
     baseUrl: string;
     /** The signed-in user's Supabase access token. Never logged. */
     accessToken: string;
     fetch?: typeof globalThis.fetch;
   }

   /** A client that sends the user's token on every request. Use only in server code. */
   export function createApiClient(options: ApiClientOptions): ApiClient {
     return createClient<paths>({
       baseUrl: options.baseUrl,
       headers: { Authorization: `Bearer ${options.accessToken}` },
       fetch: options.fetch,
     });
   }

   const CODES: readonly string[] = [
     'unauthenticated', 'forbidden', 'not_found', 'invalid_request', 'already_has_firm',
     'invalid_profile', 'rate_limited', 'unavailable', 'internal',
   ] satisfies readonly ProblemCode[];

   /** True for a Problem body of the contract. */
   export function isProblem(value: unknown): value is Problem {
     if (typeof value !== 'object' || value === null) return false;
     const v = value as Record<string, unknown>;
     return typeof v.status === 'number' && typeof v.code === 'string' && CODES.includes(v.code)
       && typeof v.title === 'string' && typeof v.requestId === 'string';
   }
   ```
3. `test/client.test.ts`, do not edit after it passes:
   ```ts
   import { describe, expect, expectTypeOf, it } from 'vitest';
   import { type components, createApiClient, type DecimalString, isProblem } from '../src/index';

   function fakeFetch(status: number, body: unknown, seen: Request[]): typeof fetch {
     return async (input: RequestInfo | URL, init?: RequestInit) => {
       const req = input instanceof Request ? input : new Request(input, init);
       seen.push(req);
       return new Response(JSON.stringify(body), {
         status,
         headers: { 'Content-Type': status >= 400 ? 'application/problem+json' : 'application/json' },
       });
     };
   }

   describe('@shoebox/api-client', () => {
     it('sends the bearer token and parses a 200', async () => {
       const seen: Request[] = [];
       const api = createApiClient({
         baseUrl: 'http://api.test',
         accessToken: 'tok',
         fetch: fakeFetch(200, { userId: 'u', memberships: [] }, seen),
       });
       const { data, error } = await api.GET('/v1/me');
       expect(error).toBeUndefined();
       expect(data?.memberships).toEqual([]);
       expect(seen[0]?.headers.get('authorization')).toBe('Bearer tok');
       expect(seen[0]?.url).toBe('http://api.test/v1/me');
     });

     it('returns a Problem on 403', async () => {
       const problem = { status: 403, code: 'forbidden', title: 'Not allowed.', requestId: 'r1' };
       const api = createApiClient({ baseUrl: 'http://api.test', accessToken: 't', fetch: fakeFetch(403, problem, []) });
       const { data, error } = await api.GET('/v1/orgs/{orgId}/documents', {
         params: { path: { orgId: 'bbbbbbbb-0000-4000-8000-00000000000b' } },
       });
       expect(data).toBeUndefined();
       expect(isProblem(error)).toBe(true);
     });

     it('rejects non-problems', () => {
       expect(isProblem({ status: 403, code: 'nope', title: '', requestId: '' })).toBe(false);
       expect(isProblem(null)).toBe(false);
     });

     it('types money as strings, never numbers', () => {
       expectTypeOf<DecimalString>().toEqualTypeOf<string>();
       expectTypeOf<components['schemas']['Amount']['value']>().toEqualTypeOf<string>();
       expectTypeOf<components['schemas']['VatLine']['base']>().toEqualTypeOf<string>();
     });
   });
   ```
4. `biome.json`, CI and test-map: CI job `typecheck`, a new last step:
   ```yaml
      - name: Generated API client is fresh (backend/api/openapi.yaml)
        run: pnpm --filter @shoebox/api-client gen && git diff --exit-code -- packages/api-client/src/schema.gen.ts
   ```
   test-map row: `| \`packages/api-client\` | \`pnpm --filter @shoebox/api-client gen\`, then \`pnpm --filter @shoebox/api-client test\` and \`pnpm --filter @shoebox/api-client typecheck\` |`.
5. Run §6.

## 5. Do not touch

`apps/web` (no wiring yet), `backend/` (the spec is 0216's), other CI jobs. Rules 1, 6 (no UI strings here), 7.

## 6. Commands

1. `pnpm --filter @shoebox/api-client test 2>&1 | tail -30` → 4 passed
2. `pnpm --filter @shoebox/api-client typecheck 2>&1 | tail -30`
3. `pnpm --filter @shoebox/api-client gen && git diff --stat -- packages/api-client/src/schema.gen.ts 2>&1 | tail -5` → empty
4. `pnpm exec biome ci packages/api-client biome.json 2>&1 | tail -15` and `pnpm depcruise 2>&1 | tail -15`
5. `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] Tests, typecheck, biome, depcruise pass; regeneration is a no-op
- [ ] Two exact versions in the report; `grep -n "number" packages/api-client/src/schema.gen.ts` lists only `status`, `pausalRate`, `pausalDanBand`

## 8. Stop and ask

Stop if: the precondition grep is empty; depcruise forbids the new package (report the rule); the generator emits `number` for a money field; 25 tool calls.

## 9. Report

`docs/tasks/0226-report.md` (600 tokens max), as in 0200, plus the versions and `[verify]` finding. Set `Status: review`.

## Risk list

`packages/api-client/src/index.ts`, `pnpm-lock.yaml`, `.github/workflows/ci.yml`.

## Owner steps

1. Before the brief starts: tell the orchestrator "approve openapi-fetch" so it adds to `docs/context/decisions.md`: `- 2026-12-xx [deps] TS: openapi-fetch (runtime client of packages/api-client) and openapi-typescript (codegen) for the Go API contract; brief 0226. (owner)`.
