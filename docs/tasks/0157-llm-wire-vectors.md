# 0157: LLM wire vectors from TypeScript (canonical JSON, request hash, Anthropic body, response mapping, proto request)

Status: todo
Ticket: GO-21 | Depends on: 0156 | Base commit: 0c9c758 | Branch: task/0157-llm-wire-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Record, from the TypeScript code, exactly what the Go LLM layer must reproduce: the canonical JSON and SHA-256 request hash (the cassette key, so Go and TypeScript share `testdata/golden-v1/cassettes/`), the Anthropic request body, the response mapping, and the full proto request for sample files. One JSON file plus a TypeScript test that keeps it in sync.

## 2. Context

- TypeScript source (read-only): `packages/testkit/src/llm/cassette.ts` (`canonicalJson`, `requestHash`, `cassettePath`), `packages/extraction/src/llm/anthropic.ts` (`anthropicRequestBody`, `anthropicResponseOf`, `strictJsonSchema`), `packages/extraction/src/proto/schema.ts` (`buildProtoRequest`). `LlmRequest`, `LlmResponse` shapes are in `packages/extraction/src/llm/client.ts`.
- `canonicalJson(v)` = `JSON.stringify` of the value with object keys sorted (default JS sort = UTF-16 code units) at every depth, arrays kept, `undefined` object values dropped. `requestHash(r)` = SHA-256 hex of `canonicalJson(r)`. `cassettePath(r)` = `{model}/{promptVersion}/{hash}.json`.
- Rule 4: vectors contain synthetic text only; file bytes in proto vectors are the made-up strings below, never a real document.
- Vector file `testdata/go-parity/llm-wire-vectors-v1.json`:

```
{ "canonical": [ { "name", "input": <raw JSON text as a string>, "output": <canonicalJson(JSON.parse(input))> } ],
  "requests":  [ { "name", "request": <LlmRequest>, "hash", "path", "anthropicBody": <canonicalJson(anthropicRequestBody(request))> } ],
  "responses": [ { "name", "request": <LlmRequest>, "body": <Anthropic body or null>, "latencyMs": 42,
                   "expected": <the LlmResponse as JSON> | { "error": "<message of the thrown error>" } } ],
  "proto":     [ { "name", "model", "maxTokens": <number or null>, "mediaType", "fileBase64", "request": <LlmRequest>, "hash", "anthropicBody" } ] }
```
- Cases to include (each case is one array element; names are free):
  - `canonical` (10+): nested objects with keys out of order; arrays of objects; empty object and array; `null`, `true`, `false`; integers (`4096`, `0`, `-3`); strings with `"`, `\`, newline, tab, a control char `\u0001`, `<>&`, ` `, ` `, `é`, `Žluťoučký`, an emoji; keys `"￿"` and `"😀"` together (TypeScript sorts by UTF-16 so `"😀"` comes before `"￿"`; code point order would be the opposite: this case catches it); a key with a non-ASCII letter.
  - `requests` (9+): minimal text-only; system block with `cache: true`; two system blocks; image block; document block; `effort: 'low'`; `output` with a nested object schema with an array of objects (strict-schema recursion); no `output`; an `assistant` message; Unicode text.
  - `responses` (11+): normal with `thinking` block + text and cache usage; `refusal`; `pause_turn` (-> `end_turn`); `max_tokens`; `stop_sequence`; bad JSON text with `output` set (json null); same body without `output` in the request (json null); two text blocks joined; no `usage`; no `model` (falls back to the request model); `body: null` and `content` not an array (both are errors).
  - `proto` (4): bytes `"%PDF-1.4 synthetic test file"` as `application/pdf` with `claude-haiku-5-5` and default tokens; same with `claude-sonnet-5-5` and `maxTokens: 8192`; bytes `[0x89,0x50,0x4e,0x47]` as `image/png`; bytes `[0xff,0xd8,0xff]` as `image/jpeg`.
- Numbers in requests are small integers only (`maxTokens`), so integer text is identical in both languages.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/testkit/test/go-llm-vectors.test.ts | create | builds, compares, rewrites on `GO_VECTORS_UPDATE=1` |
| testdata/go-parity/llm-wire-vectors-v1.json | create | generated, committed |

## 4. Steps

1. Create the test with this skeleton (fill `CANONICAL_INPUTS`, `REQUESTS`, `RESPONSES`, `PROTO_FILES` with the cases of §2):

```ts
import { readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import {
  anthropicRequestBody,
  anthropicResponseOf,
  buildProtoRequest,
  type LlmRequest,
} from '@shoebox/extraction';
import { describe, expect, it } from 'vitest';
import { canonicalJson, cassettePath, requestHash } from '../src/llm/cassette';

const OUT = join(__dirname, '..', '..', '..', 'testdata', 'go-parity', 'llm-wire-vectors-v1.json');

const CANONICAL_INPUTS: Array<{ name: string; input: string }> = [/* >= 10 */];
const REQUESTS: Array<{ name: string; request: LlmRequest }> = [/* >= 9 */];
const RESPONSES: Array<{ name: string; request: LlmRequest; body: unknown }> = [/* >= 11 */];
const PROTO_FILES: Array<{ name: string; model: string; maxTokens?: number; mediaType: 'application/pdf' | 'image/png' | 'image/jpeg'; bytes: Uint8Array }> = [/* 4 */];

function build() {
  return {
    canonical: CANONICAL_INPUTS.map((c) => ({ ...c, output: canonicalJson(JSON.parse(c.input)) })),
    requests: REQUESTS.map((c) => ({
      name: c.name,
      request: c.request,
      hash: requestHash(c.request),
      path: cassettePath(c.request),
      anthropicBody: canonicalJson(anthropicRequestBody(c.request)),
    })),
    responses: RESPONSES.map((c) => {
      let expected: unknown;
      try {
        expected = JSON.parse(JSON.stringify(anthropicResponseOf(c.body, c.request, 42)));
      } catch (error) {
        expected = { error: (error as Error).message };
      }
      return { name: c.name, request: c.request, body: c.body, latencyMs: 42, expected };
    }),
    proto: PROTO_FILES.map((c) => {
      const request = buildProtoRequest({
        model: c.model,
        file: { bytes: c.bytes, mediaType: c.mediaType },
        ...(c.maxTokens === undefined ? {} : { maxTokens: c.maxTokens }),
      });
      return {
        name: c.name, model: c.model, maxTokens: c.maxTokens ?? null, mediaType: c.mediaType,
        fileBase64: Buffer.from(c.bytes).toString('base64'),
        request, hash: requestHash(request),
        anthropicBody: canonicalJson(anthropicRequestBody(request)),
      };
    }),
  };
}

describe('LLM wire vectors for the Go port', () => {
  it('match the committed file', () => {
    const vectors = JSON.parse(JSON.stringify(build()));
    if (process.env.GO_VECTORS_UPDATE === '1') {
      writeFileSync(OUT, `${JSON.stringify(vectors, null, 2)}\n`);
    }
    expect(vectors.canonical.length).toBeGreaterThanOrEqual(10);
    expect(vectors.requests.length).toBeGreaterThanOrEqual(9);
    expect(vectors.responses.length).toBeGreaterThanOrEqual(11);
    expect(vectors.proto).toHaveLength(4);
    expect(JSON.parse(readFileSync(OUT, 'utf8'))).toEqual(vectors);
  });
});
```
   The ` ` in `CANONICAL_INPUTS` must be written in the **JSON text** as the six characters ` ` (inside a TypeScript string: `'"\\u2028"'`), so the file stays valid and readable.
2. Generate: `GO_VECTORS_UPDATE=1 pnpm --filter @shoebox/testkit test -- go-llm-vectors 2>&1 | tail -30`; run again without it. `wc -c testdata/go-parity/llm-wire-vectors-v1.json`. Check by `grep -c '"hash"' testdata/go-parity/llm-wire-vectors-v1.json` -> at least 13 (9 requests + 4 proto).
3. Run §6.

## 5. Do not touch

`packages/extraction/src/`, `packages/testkit/src/`, other tests. No dependency. Hard rule 4.

## 6. Commands

- `pnpm --filter @shoebox/testkit test -- go-llm-vectors 2>&1 | tail -30` -> pass
- `pnpm --filter @shoebox/testkit typecheck 2>&1 | tail -30` -> clean

## 7. Acceptance

- [ ] The four sections have at least 10, 9, 11, 4 vectors
- [ ] Editing one `hash` in the file makes the test fail (try once, revert)
- [ ] The file has no text from a real document (the golden documents are not read by this brief)

## 8. Stop and ask

Stop if: an exported function in §2 is not importable from the places given; `anthropicResponseOf` throws for a case that §2 says is normal; the test would need a `src/` change; 25 tool calls.

## 9. Report

`docs/tasks/0157-report.md`, 600 tokens at most, as in 0100, plus the vector counts and the hash of the `proto[0]` request.

## Risk list

`testdata/go-parity/llm-wire-vectors-v1.json` (cassette keys: a mismatch silently makes every cassette miss).

## Owner steps

None.
