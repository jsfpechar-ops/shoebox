# 0151: ARES parity vectors (TypeScript generates, Go replays)

Status: todo
Ticket: GO-11 | Depends on: 0150 | Base commit: 0c9c758 | Branch: task/0151-ares-parity-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Record what the TypeScript ARES client returns for 14 raw ARES answers, commit that as a JSON file, keep it in sync with a TypeScript test, and make the Go client of 0150 reproduce every vector. This is the parity proof for the registries ARES port.

## 2. Context

- TypeScript client under test: `createAresClient({ fetch, now })` from `packages/registries/src/index.ts` (already exported; do not change it). `now` is fixed at `new Date('2026-10-25T10:00:00.000Z')`.
- Existing test helper pattern (copy it, in `packages/registries/test/ares.test.ts`): a fake `fetch` returning `new Response(body, { status })`, or rejecting with `new TypeError('fetch failed')`.
- Vector file: `testdata/go-parity/ares-vectors-v1.json`, an array of
  `{ "name": string, "ico": string, "http": { "status": number, "body": string } | { "network": true }, "expected": <the JSON of the TypeScript result> }`.
  `expected` is `JSON.parse(JSON.stringify(result))`. The Go `Result[AresSubject]` marshals to the same keys (0150), so the Go test compares both as decoded JSON, not as text.
- The 14 cases (`F` = the contents of `packages/registries/test/fixtures/ares-27082440.json`):
  1. `ok-fixture`: ico 27082440, 200, F
  2. `not-found-404`: ico 12345679, 404, `{"kod":"NENALEZENO"}`
  3. `invalid-ico`: ico 12345678, 200, F (expected `not_found`; the Go test also asserts no request was made)
  4. `http-503`: 27082440, 503, `oops`
  5. `network-error`: 27082440, network
  6. `body-missing-name`: 27082440, 200, `{"ico":"27082440"}`
  7. `body-not-json`: 27082440, 200, `not json`
  8. `minimal`: 27082440, 200, `{"ico":"27082440","obchodniJmeno":"X","sidlo":{}}`
  9. `no-sidlo`: 27082440, 200, `{"ico":"27082440","obchodniJmeno":"X"}`
  10. `name-spaces`: 27082440, 200, `{"ico":"27082440","obchodniJmeno":"  A   B  c "}`
  11. `wrong-types`: 27082440, 200, `{"ico":"27082440","obchodniJmeno":"X","sidlo":{"psc":"17000","cisloDomovni":"1","nazevObce":5,"kodStatu":"CZ"},"dic":7,"czNace2008":[1,"26110",null,"532"]}`
  12. `vat-inactive`: 27082440, 200, F with `"stavZdrojeDph":"NEAKTIVNI"` (build with `JSON.parse` then change the field, then `JSON.stringify`)
  13. `ceased`: 27082440, 200, F plus `"datumZaniku":"2024-12-31"`
  14. `unicode-name`: 27082440, 200, `{"ico":"27082440","obchodniJmeno":"Žluťoučký kůň s.r.o."}`
- Do not put real personal data in vectors; the fixture is a public company (already in the repo).

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/registries/test/ares-vectors.test.ts | create | builds the vectors, compares to the JSON, rewrites it when `GO_VECTORS_UPDATE=1` |
| testdata/go-parity/ares-vectors-v1.json | create | generated, committed |
| backend/internal/registries/ares_parity_test.go | create | Go replay |

## 4. Steps

1. Create the TypeScript test (exact skeleton; fill `CASES` from §2 with `body` strings built as stated):

```ts
import { readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { createAresClient } from '../src/index';

const FIXTURE = readFileSync(join(__dirname, 'fixtures', 'ares-27082440.json'), 'utf8');
const OUT = join(__dirname, '..', '..', '..', 'testdata', 'go-parity', 'ares-vectors-v1.json');
const NOW = () => new Date('2026-10-25T10:00:00.000Z');

type Http = { status: number; body: string } | { network: true };
interface Case { name: string; ico: string; http: Http }

const CASES: Case[] = [ /* the 14 cases of brief 0151 §2, in that order */ ];

async function build() {
  const out = [];
  for (const c of CASES) {
    const fn = (async () => {
      if ('network' in c.http) throw new TypeError('fetch failed');
      return new Response(c.http.body, { status: c.http.status });
    }) as unknown as typeof fetch;
    const result = await createAresClient({ fetch: fn, now: NOW }).subject(c.ico);
    out.push({ name: c.name, ico: c.ico, http: c.http, expected: JSON.parse(JSON.stringify(result)) });
  }
  return out;
}

describe('ARES vectors for the Go port', () => {
  it('match the committed file', async () => {
    const vectors = await build();
    if (process.env.GO_VECTORS_UPDATE === '1') {
      writeFileSync(OUT, `${JSON.stringify(vectors, null, 2)}\n`);
    }
    expect(vectors).toHaveLength(14);
    expect(JSON.parse(readFileSync(OUT, 'utf8'))).toEqual(vectors);
  });
});
```
2. `mkdir -p testdata/go-parity`, then run once with `GO_VECTORS_UPDATE=1` to create the file: `GO_VECTORS_UPDATE=1 pnpm --filter @shoebox/registries test -- ares-vectors 2>&1 | tail -30`. Run again without the variable: pass. Look at vector 11 (`wrong-types`) once with `grep -c . testdata/go-parity/ares-vectors-v1.json`; do not print the file.
3. Create `ares_parity_test.go` (package `registries`, helper names must not clash with `ares_test.go`; reuse its `fakeDoer`, `reply`, `fixedNow`). One test `TestAresParity`: read `../../../testdata/go-parity/ares-vectors-v1.json` (struct with `Name, Ico string; Http struct{Status int; Body string; Network bool}; Expected json.RawMessage`), for each vector build a `fakeDoer` (`Network` -> returns `errors.New("fetch failed")`, else `reply(Status, Body)`), call `Subject`, `json.Marshal` the result, decode both JSON documents with `json.Unmarshal` into `any`, and compare with `reflect.DeepEqual`. On mismatch `t.Errorf("%s: got %s want %s", name, got, want)`. For `invalid-ico` also assert `len(d.calls) == 0`. Print `t.Logf("vectors: %d", n)`.
4. Run §6.

## 5. Do not touch

`packages/registries/src/`, `ares_test.go`, `ares.go` (if a vector fails, report which vector and the Go vs TypeScript JSON; do not change TypeScript to match Go, and do not edit `ares.go` unless the difference is a plain Go bug in an area covered by 0150 §2, then fix it in one edit and say so in the report). Hard rule 4.

## 6. Commands

- `pnpm --filter @shoebox/registries test -- ares-vectors 2>&1 | tail -30` -> pass
- `pnpm --filter @shoebox/registries typecheck 2>&1 | tail -30` -> clean
- `cd backend && go test ./internal/registries/... -run Parity -v 2>&1 | tail -30` -> PASS, `vectors: 14`
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] 14 vectors committed; editing one `expected` value makes the TypeScript test fail (try once, revert)
- [ ] Go replays 14/14, count in the log
- [ ] No file outside §3 changed

## 8. Stop and ask

Stop if: a vector differs and the cause is not a plain Go bug (then it is a decision: report both outputs); the TypeScript test needs a source change; 25 tool calls.

## 9. Report

`docs/tasks/0151-report.md`, 600 tokens at most, as in 0100, plus the list of vectors where TypeScript behaviour surprised you.

## Risk list

`testdata/go-parity/ares-vectors-v1.json` (truth for the registry mapping).

## Owner steps

None.
