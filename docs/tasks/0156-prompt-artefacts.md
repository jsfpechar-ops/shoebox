# 0156: Extraction prompt and schema as generated artefacts (byte-identical for Go)

Status: todo
Ticket: GO-20 | Depends on: 0100 | Base commit: 0c9c758 | Branch: task/0156-prompt-artefacts | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Make the TypeScript extraction prompt, user prompt and JSON schema (prompt version `m02-proto-v3`) available to Go **byte for byte**, without retyping anything: a TypeScript test writes them into `backend/internal/extraction/proto/prompt/`, fails when the files drift from the source, and a Go package embeds them and verifies their SHA-256. TypeScript stays the source of truth until cut-over.

## 2. Context

- Source (read-only; do not open other files): `packages/extraction/src/proto/schema.ts`. Exports used: `PROTO_PROMPT_VERSION` (`'m02-proto-v3'`), `PROTO_MAX_TOKENS` (4096), `PROTO_SYSTEM_PROMPT` (a string, the lines of an array joined with `'\n'`, Czech text, no trailing newline), `PROTO_USER_PROMPT` (`'Vytěž údaje z přiloženého dokladu.'`), `PROTO_RESPONSE_SCHEMA` (a JSON Schema object), `PROTO_KIND_HINTS` (13 strings), `PROTO_PAYMENT_METHODS` (5 strings), `documentClassOf(kind)`. All are re-exported from `packages/extraction/src/index.ts`.
- The prompt is Czech and stays Czech: this brief copies existing text, it writes none (rule 6 is about new strings). Never edit the text by hand; the only way to change it is the TypeScript source plus a regeneration.
- Rule 4: the prompt contains no document content. Rule 7: no new dependency (`node:crypto`, `node:fs` only; Go: `embed`, `crypto/sha256`).
- Artefact files (all UTF-8, LF):
  - `system.txt` = `PROTO_SYSTEM_PROMPT` exactly (no trailing newline added)
  - `user.txt` = `PROTO_USER_PROMPT` exactly
  - `schema.json` = `JSON.stringify(PROTO_RESPONSE_SCHEMA, null, 2) + '\n'` (key order as in the source object)
  - `meta.json` = `JSON.stringify(meta, null, 2) + '\n'` with `meta = { promptVersion, maxTokens, systemSha256, userSha256, schemaSha256, kindHints, paymentMethods, kindToClass }` where the three hashes are lowercase hex SHA-256 of the exact bytes of the three files above (schema hash over the file bytes including the final newline), and `kindToClass` maps each kind hint to `documentClassOf(kind)`.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/extraction/test/go-prompt-sync.test.ts | create | builds the four files in memory, compares to disk, rewrites on `GO_VECTORS_UPDATE=1` |
| backend/internal/extraction/proto/prompt/system.txt, user.txt, schema.json, meta.json | create | generated, committed |
| backend/internal/extraction/proto/prompt/prompt.go | create | embeds the files |
| backend/internal/extraction/proto/prompt/prompt_test.go | create | hash check |

## 4. Steps

1. Create the TypeScript test (exact):

```ts
import { createHash } from 'node:crypto';
import { mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import {
  documentClassOf,
  PROTO_KIND_HINTS,
  PROTO_MAX_TOKENS,
  PROTO_PAYMENT_METHODS,
  PROTO_PROMPT_VERSION,
  PROTO_RESPONSE_SCHEMA,
  PROTO_SYSTEM_PROMPT,
  PROTO_USER_PROMPT,
} from '../src/index';

const DIR = join(__dirname, '..', '..', '..', 'backend', 'internal', 'extraction', 'proto', 'prompt');
const sha = (text: string) => createHash('sha256').update(Buffer.from(text, 'utf8')).digest('hex');

function build(): Record<string, string> {
  const schema = `${JSON.stringify(PROTO_RESPONSE_SCHEMA, null, 2)}\n`;
  const meta = {
    promptVersion: PROTO_PROMPT_VERSION,
    maxTokens: PROTO_MAX_TOKENS,
    systemSha256: sha(PROTO_SYSTEM_PROMPT),
    userSha256: sha(PROTO_USER_PROMPT),
    schemaSha256: sha(schema),
    kindHints: [...PROTO_KIND_HINTS],
    paymentMethods: [...PROTO_PAYMENT_METHODS],
    kindToClass: Object.fromEntries(PROTO_KIND_HINTS.map((k) => [k, documentClassOf(k)])),
  };
  return {
    'system.txt': PROTO_SYSTEM_PROMPT,
    'user.txt': PROTO_USER_PROMPT,
    'schema.json': schema,
    'meta.json': `${JSON.stringify(meta, null, 2)}\n`,
  };
}

describe('Go prompt artefacts', () => {
  it('are byte-identical to the TypeScript source', () => {
    const files = build();
    if (process.env.GO_VECTORS_UPDATE === '1') {
      mkdirSync(DIR, { recursive: true });
      for (const [name, text] of Object.entries(files)) writeFileSync(join(DIR, name), text, 'utf8');
    }
    for (const [name, text] of Object.entries(files)) {
      expect(readFileSync(join(DIR, name)).equals(Buffer.from(text, 'utf8')), name).toBe(true);
    }
    expect(PROTO_KIND_HINTS).toHaveLength(13);
  });
});
```
2. Generate once: `GO_VECTORS_UPDATE=1 pnpm --filter @shoebox/extraction test -- go-prompt-sync 2>&1 | tail -30`, then run it again without the variable. Check sizes: `wc -c backend/internal/extraction/proto/prompt/* | tail -6`. Do not print the files.
3. Create `prompt_test.go` first (exact), then `prompt.go`:

```go
package prompt

import (
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"testing"
)

type meta struct {
	PromptVersion string            `json:"promptVersion"`
	MaxTokens     int               `json:"maxTokens"`
	SystemSha256  string            `json:"systemSha256"`
	UserSha256    string            `json:"userSha256"`
	SchemaSha256  string            `json:"schemaSha256"`
	KindHints     []string          `json:"kindHints"`
	PaymentMethods []string         `json:"paymentMethods"`
	KindToClass   map[string]string `json:"kindToClass"`
}

func sum(b []byte) string { h := sha256.Sum256(b); return hex.EncodeToString(h[:]) }

func TestArtefactsMatchMetaHashes(t *testing.T) {
	var m meta
	if err := json.Unmarshal(metaJSON, &m); err != nil {
		t.Fatal(err)
	}
	if got := sum([]byte(System())); got != m.SystemSha256 {
		t.Errorf("system prompt hash %s != %s", got, m.SystemSha256)
	}
	if got := sum([]byte(User())); got != m.UserSha256 {
		t.Errorf("user prompt hash %s != %s", got, m.UserSha256)
	}
	if got := sum(SchemaJSON()); got != m.SchemaSha256 {
		t.Errorf("schema hash %s != %s", got, m.SchemaSha256)
	}
	if m.PromptVersion != Version || m.MaxTokens != MaxTokens {
		t.Errorf("version/max tokens differ: %s %d", m.PromptVersion, m.MaxTokens)
	}
	if len(m.KindHints) != 13 || len(m.KindToClass) != 13 || len(m.PaymentMethods) != 5 {
		t.Errorf("meta lists: %d %d %d", len(m.KindHints), len(m.KindToClass), len(m.PaymentMethods))
	}
}

func TestSchemaIsJSONObjectAndPromptHasNoCarriageReturn(t *testing.T) {
	var v map[string]any
	if err := json.Unmarshal(SchemaJSON(), &v); err != nil || v["type"] != "object" {
		t.Fatalf("schema: %v %v", err, v["type"])
	}
	for _, b := range []byte(System() + User()) {
		if b == '\r' {
			t.Fatal("CR in prompt")
		}
	}
}
```
   `prompt.go`: `package prompt`; `//go:embed system.txt` into `var system string`, `user.txt` -> `user string`, `schema.json` -> `schema []byte`, `meta.json` -> `metaJSON []byte` (import `_ "embed"`); exported `const Version = "m02-proto-v3"`, `const MaxTokens = 4096`; functions `System() string`, `User() string`, `SchemaJSON() []byte` (returns a copy). Run `cd backend && go test ./internal/extraction/proto/prompt/... 2>&1 | tail -30` -> ok.
4. Run §6.

## 5. Do not touch

`packages/extraction/src/` (any edit to the prompt is a different brief and needs the owner), other tests. Hard rules 4, 6.

## 6. Commands

- `pnpm --filter @shoebox/extraction test -- go-prompt-sync 2>&1 | tail -30` -> pass
- `pnpm --filter @shoebox/extraction typecheck 2>&1 | tail -30` -> clean
- `cd backend && go test ./internal/extraction/proto/prompt/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean

## 7. Acceptance

- [ ] Four artefact files committed; TypeScript test compares bytes and passes; changing one character in `system.txt` makes BOTH the TypeScript test and the Go hash test fail (try once, revert)
- [ ] `git diff --stat` shows no change under `packages/extraction/src/`

## 8. Stop and ask

Stop if: an export in §2 is missing; the schema contains something `JSON.stringify` drops (functions, `undefined`); 25 tool calls.

## 9. Report

`docs/tasks/0156-report.md`, 600 tokens at most, as in 0100, plus the three SHA-256 values.

## Risk list

`backend/internal/extraction/proto/prompt/*` (the prompt defines every extracted value; also the LLM cache and cassette keys).

## Owner steps

None.
