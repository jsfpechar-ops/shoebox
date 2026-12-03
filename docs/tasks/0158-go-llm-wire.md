# 0158: Go LLM wire layer (types, canonical JSON, request hash, Anthropic body and response mapping)

Status: todo
Ticket: GO-22 | Depends on: 0100, 0157 | Base commit: 0c9c758 | Branch: task/0158-go-llm-wire | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/internal/llm` with the provider-neutral request and response types, a canonical JSON encoder whose output (and SHA-256 hash) equals the TypeScript one byte for byte, the Anthropic request body builder, and the Anthropic response mapper. Every function is checked against the vectors of 0157. No HTTP yet (0159).

## 2. Context

- TypeScript source of truth: `packages/extraction/src/llm/client.ts` (types), `anthropic.ts` (`strictJsonSchema`, `anthropicRequestBody`, `anthropicResponseOf`), `packages/testkit/src/llm/cassette.ts` (`canonicalJson`, `requestHash`, `cassettePath`). Their behaviour, copied:
  - Request body: `{model, max_tokens, system: [...], messages: [{role, content: [...]}]}` plus `output_config` only when `output` or `effort` is set: `output_config.format = {type:'json_schema', schema: strictJsonSchema(output.schema)}` and `output_config.effort = effort`. No `thinking` key. A system block is `{type:'text', text}` plus `cache_control:{type:'ephemeral'}` when `cache` is true. A message content block: text -> `{type:'text', text}`; image or document -> `{type: <type>, source:{type:'base64', media_type, data: dataBase64}}`.
  - `strictJsonSchema`: deep copy; every JSON object whose `type` field is the string `"object"` gets `additionalProperties: false` (overriding any value). `type` given as an array is not touched.
  - Response mapping (`anthropicResponseOf(body, request, latencyMs)`): body must be a JSON object, else error `anthropic: unexpected response: body is not an object`; `content` must be an array, else `anthropic: unexpected response: content is not an array`. `text` = concatenation of the `text` of blocks with `type == "text"` and a string `text`. `json` = the parsed text when the request has `output` and text is not empty and parses, else null. `usage` fields `input_tokens, output_tokens, cache_read_input_tokens, cache_creation_input_tokens` default 0 (integers). `model` = body `model` if a string else the request model. `stopReason`: `max_tokens | refusal | stop_sequence | tool_use` as is; anything else (including `pause_turn`, `end_turn`, missing) -> `end_turn`.
  - Cassette key: `canonicalJson(request)` -> SHA-256 hex. `cassettePath` = `{model}/{promptVersion}/{hash}.json`; `model` and `promptVersion` must match `^[A-Za-z0-9][A-Za-z0-9._@-]*$` or the function errors (`invalid cassette path segment: <segment>`).
- JSON field names are camelCase exactly as in TypeScript, because the hash is computed over this JSON. Optional fields use `omitempty` so they vanish when unset (TypeScript drops `undefined`).
- No float anywhere (nofloat test). Decode every JSON with `UseNumber()` where a value is later re-encoded. Stdlib only.
- The canonical encoder below is exact and already compiled and tested by the brief author; copy it, do not rewrite it. The point of the hand-written string escaper is that Go's `encoding/json` escapes `<`, `>`, `&`, U+2028 and U+2029, JavaScript does not.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/llm/canonical.go | create | exact text, step 1 |
| backend/internal/llm/types.go | create | exact text, step 2 |
| backend/internal/llm/hash.go | create | `RequestHash`, `CassettePath` |
| backend/internal/llm/anthropic_body.go | create | `AnthropicBody`, `StrictJSONSchema` |
| backend/internal/llm/anthropic_response.go | create | `ResponseOf`, `ResponseShapeError` |
| backend/internal/llm/wire_test.go | create | vector replay (step 3) |

## 4. Steps

1. Create `canonical.go` with exactly:

```go
package llm

import (
	"bytes"
	"encoding/json"
	"sort"
	"unicode/utf8"
)

// CanonicalJSON mirrors canonicalJson() in packages/testkit/src/llm/cassette.ts:
// object keys sorted by UTF-16 code unit at every depth, array order kept,
// strings escaped exactly like JS JSON.stringify.
func CanonicalJSON(raw []byte) (string, error) {
	dec := json.NewDecoder(bytes.NewReader(raw))
	dec.UseNumber()
	var v any
	if err := dec.Decode(&v); err != nil {
		return "", err
	}
	var b bytes.Buffer
	write(&b, v)
	return b.String(), nil
}

func write(b *bytes.Buffer, v any) {
	switch t := v.(type) {
	case nil:
		b.WriteString("null")
	case bool:
		if t {
			b.WriteString("true")
		} else {
			b.WriteString("false")
		}
	case json.Number:
		b.WriteString(t.String())
	case string:
		writeString(b, t)
	case []any:
		b.WriteByte('[')
		for i, e := range t {
			if i > 0 {
				b.WriteByte(',')
			}
			write(b, e)
		}
		b.WriteByte(']')
	case map[string]any:
		keys := make([]string, 0, len(t))
		for k := range t {
			keys = append(keys, k)
		}
		sort.Slice(keys, func(i, j int) bool { return utf16Less(keys[i], keys[j]) })
		b.WriteByte('{')
		for i, k := range keys {
			if i > 0 {
				b.WriteByte(',')
			}
			writeString(b, k)
			b.WriteByte(':')
			write(b, t[k])
		}
		b.WriteByte('}')
	}
}

func utf16Less(a, b string) bool {
	ua, ub := toUTF16(a), toUTF16(b)
	for i := 0; i < len(ua) && i < len(ub); i++ {
		if ua[i] != ub[i] {
			return ua[i] < ub[i]
		}
	}
	return len(ua) < len(ub)
}

func toUTF16(s string) []uint16 {
	var out []uint16
	for _, r := range s {
		if r >= 0x10000 {
			r -= 0x10000
			out = append(out, uint16(0xD800+(r>>10)), uint16(0xDC00+(r&0x3FF)))
		} else {
			out = append(out, uint16(r))
		}
	}
	return out
}

const hex = "0123456789abcdef"

func writeString(b *bytes.Buffer, s string) {
	b.WriteByte('"')
	for i := 0; i < len(s); {
		r, size := utf8.DecodeRuneInString(s[i:])
		switch {
		case r == '"':
			b.WriteString(`\"`)
		case r == '\\':
			b.WriteString(`\\`)
		case r == '\b':
			b.WriteString(`\b`)
		case r == '\f':
			b.WriteString(`\f`)
		case r == '\n':
			b.WriteString(`\n`)
		case r == '\r':
			b.WriteString(`\r`)
		case r == '\t':
			b.WriteString(`\t`)
		case r < 0x20:
			b.WriteString(`\u00`)
			b.WriteByte(hex[r>>4])
			b.WriteByte(hex[r&0xF])
		case r == utf8.RuneError && size == 1:
			b.WriteString(`�`)
		default:
			b.WriteString(s[i : i+size])
		}
		i += size
	}
	b.WriteByte('"')
}
```
2. Create `types.go` (exact):

```go
package llm

import "encoding/json"

type Block struct {
	Type       string `json:"type"`
	Text       string `json:"text,omitempty"`
	Cache      bool   `json:"cache,omitempty"`
	MediaType  string `json:"mediaType,omitempty"`
	DataBase64 string `json:"dataBase64,omitempty"`
}

type Message struct {
	Role    string  `json:"role"`
	Content []Block `json:"content"`
}

type JSONOutput struct {
	Type   string          `json:"type"`
	Name   string          `json:"name"`
	Schema json.RawMessage `json:"schema"`
}

type Request struct {
	Model         string      `json:"model"`
	PromptVersion string      `json:"promptVersion"`
	MaxTokens     int         `json:"maxTokens"`
	Effort        string      `json:"effort,omitempty"`
	System        []Block     `json:"system"`
	Messages      []Message   `json:"messages"`
	Output        *JSONOutput `json:"output,omitempty"`
}

type Usage struct {
	InputTokens              int `json:"inputTokens"`
	OutputTokens             int `json:"outputTokens"`
	CacheReadInputTokens     int `json:"cacheReadInputTokens"`
	CacheCreationInputTokens int `json:"cacheCreationInputTokens"`
}

type Response struct {
	Model      string          `json:"model"`
	StopReason string          `json:"stopReason"`
	Text       string          `json:"text"`
	JSON       json.RawMessage `json:"json"`
	Usage      Usage           `json:"usage"`
	LatencyMs  int64           `json:"latencyMs"`
}

// Client is the provider-neutral gateway (ADR-011).
type Client interface {
	Complete(ctx context.Context, r Request) (Response, error)
}
```
   (add `"context"` to the imports). `Response.JSON` is `nil` for "no JSON", which marshals to `null`. A TypeScript `cache: false` is never used; `Cache bool` with `omitempty` is therefore faithful.
3. Write `wire_test.go` first, then the three implementation files. The test reads `../../../testdata/go-parity/llm-wire-vectors-v1.json` (struct per 0157 §2: `Canonical []struct{Name, Input, Output string}`, `Requests []struct{Name string; Request json.RawMessage; Hash, Path, AnthropicBody string}`, `Responses []struct{Name string; Request json.RawMessage; Body json.RawMessage; LatencyMs int64; Expected json.RawMessage}`; ignore `proto` here). Checks, each failing with the vector name:
   - canonical: `CanonicalJSON([]byte(Input)) == Output`
   - requests: decode `Request` with `json.Decoder.DisallowUnknownFields()` into `Request` (so a field Go lacks fails); `RequestHash(req) == Hash`; `CassettePath(req) == Path`; `AnthropicBody(req)` marshalled with `json.Marshal` then `CanonicalJSON` equals `AnthropicBody` string
   - responses: if `Expected` has an `error` key, `ResponseOf` must return an error whose text equals `"anthropic: unexpected response: " + <the vector's error text minus that prefix>` (compare the full message string); else marshal the `Response` and compare it to `Expected` after decoding both with `UseNumber` and `reflect.DeepEqual` (`body` of JSON `null` is passed as `nil` bytes -> treated as not an object)
   - extra unit tests: `CassettePath` rejects model `"../x"` with the exact message; `StrictJSONSchema` does not mutate its input; a request with `Effort` only (no output) produces `output_config` = `{"effort":"low"}`.
   - log `vectors: canonical=%d requests=%d responses=%d`.
   Signatures (exact): `func RequestHash(r Request) (string, error)`; `func CassettePath(r Request) (string, error)`; `func StrictJSONSchema(schema json.RawMessage) (json.RawMessage, error)`; `func AnthropicBody(r Request) (map[string]any, error)`; `type ResponseShapeError struct{ Detail string }` with `Error()` = `"anthropic: unexpected response: " + Detail`; `func ResponseOf(body []byte, r Request, latencyMs int64) (Response, error)`.
   To hash: `json.Marshal(r)` then `CanonicalJSON`, then `sha256`. Do not edit the test after it is written, except to add a missing field to its local structs.
4. Run §6.

## 5. Do not touch

`packages/`, `testdata/`, `backend/internal/registries`. No dependency. Hard rules 1, 4.

## 6. Commands

- `cd backend && go test ./internal/llm/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] 100 % of the three vector sections pass, counts logged
- [ ] The two Unicode-sensitive vectors (emoji/U+FFFF key order and ` `/`<>&` strings) pass without special-casing
- [ ] `grep -rn "float" backend/internal/llm | head` prints nothing

## 8. Stop and ask

Stop if: a vector cannot be matched after two attempts (report vector name, Go and TypeScript output); a canonical vector would need a number with a fraction; 25 tool calls.

## 9. Report

`docs/tasks/0158-report.md`, 600 tokens at most, as in 0100, plus the vector counts.

## Risk list

`backend/internal/llm/canonical.go`, `hash.go` (a wrong hash makes every recorded cassette miss and, in live mode, silently re-spends money).

## Owner steps

None.
