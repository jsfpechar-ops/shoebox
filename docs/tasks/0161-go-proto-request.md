# 0161: Go proto extraction request builder (prompt diff-check against TypeScript)

Status: todo
Ticket: GO-25 | Depends on: 0156, 0157, 0158 | Base commit: 0c9c758 | Branch: task/0161-go-proto-request | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/internal/extraction/proto` with the media-type helpers, kind and class tables and `BuildRequest`, which must produce the same `llm.Request` as TypeScript `buildProtoRequest`, proven by the request hashes of the `proto` vectors (0157) and the prompt hashes (0156). A hash match means the cassettes recorded by TypeScript are found by Go.

## 2. Context

- TypeScript source (read-only; open only `packages/extraction/src/proto/schema.ts` lines 1 to 80 and 243 to 257, and `packages/extraction/test/proto-schema.test.ts` for the media-type tests):
  - `protoMediaTypeOf(fileName)`: take the text after the last `.`; no dot -> none; lower-case it; map `pdf -> application/pdf`, `png -> image/png`, `jpg` and `jpeg -> image/jpeg`, `webp -> image/webp`; anything else none. `isProtoMediaType(v)`: v is one of the four values.
  - `buildProtoRequest({model, file:{bytes, mediaType}, maxTokens?})` returns: `model`; `promptVersion` = `m02-proto-v3`; `maxTokens` = given or 4096; `system: [{type:'text', text: PROTO_SYSTEM_PROMPT}]`; `messages: [{role:'user', content:[fileBlock, {type:'text', text: PROTO_USER_PROMPT}]}]` where `fileBlock` is `{type:'document', mediaType, dataBase64}` for a PDF and `{type:'image', mediaType, dataBase64}` otherwise (standard base64, no `data:` prefix); `output: {type:'json_schema', name: 'm02-proto-v3', schema: PROTO_RESPONSE_SCHEMA}`. No `effort`, no `cache`.
  - Kind hints (13) and the class map are in `backend/internal/extraction/proto/prompt/meta.json` (0156; `kindHints`, `kindToClass`). **Do not retype them**: load them with `//go:embed`-free access through the `prompt` package: add a function to the `prompt` package `func Meta() (Metadata, error)` that parses `metaJSON`, with `type Metadata struct{ PromptVersion string; MaxTokens int; KindHints []string; PaymentMethods []string; KindToClass map[string]string }` (JSON tags as in `meta.json`, keep the hash fields too). This is the only edit to the `prompt` package and needs a test line in `prompt_test.go`: `Meta()` returns 13 kind hints.
- The vectors: `testdata/go-parity/llm-wire-vectors-v1.json` (from `backend/internal/extraction/proto` the repo root is four levels up: `../../../../testdata/...`), section `proto` (4 entries: `name, model, maxTokens (number or null), mediaType, fileBase64, request, hash, anthropicBody`).
- Rule 4: tests use only the synthetic bytes inside the vectors.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/proto/prompt/prompt.go | edit | add `Metadata`, `Meta()` |
| backend/internal/extraction/proto/prompt/prompt_test.go | edit | one test line for `Meta()` |
| backend/internal/extraction/proto/request.go | create | media types, tables, `BuildRequest` |
| backend/internal/extraction/proto/request_test.go | create | vectors and table tests |

## 4. Steps

1. Anchor in `prompt.go`: `grep -nF "func SchemaJSON() []byte" backend/internal/extraction/proto/prompt/prompt.go`; not found -> STOP. Add after that function the `Metadata` type and `Meta()` as described (use `json.Unmarshal` on `metaJSON`; import `encoding/json`). Add to `prompt_test.go` a function `TestMetaLoads` asserting `len(m.KindHints) == 13`, `m.KindToClass["tax_invoice"] == "received_invoice"`, `m.KindToClass["other"] == "unknown"`.
2. Write `request_test.go` first (package `proto`):
   - `TestMediaTypeOf` table: `a.PDF -> application/pdf`, `x.Png -> image/png`, `p.jpg`, `p.jpeg -> image/jpeg`, `w.webp`, `noext -> none`, `a.tar.gz -> none`, `.pdf -> application/pdf` (text after last dot, even with an empty stem; confirm against the TypeScript test and follow it if it differs, noting that in the report), `file. -> none`.
   - `TestIsMediaType`: the four values true, `text/plain` false.
   - `TestDocumentClassOf`: all 13 hints map as in `Meta().KindToClass`; additionally a hard-coded check of 4 pairs from the TypeScript test (`invoice`, `tax_invoice -> received_invoice`; `statement -> settlement_statement`; `card_slip -> received_receipt`; `unreadable -> unreadable`).
   - `TestBuildRequestMatchesTypeScript`: for each `proto` vector: decode `fileBase64`, call `BuildRequest(model, File{Bytes, MediaType}, maxTokens)` (0 means default), check `llm.RequestHash(req) == hash`; the request decoded from `request` (DisallowUnknownFields into `llm.Request`) equals `req` after both are canonicalised with `llm.CanonicalJSON(json.Marshal(...))`; and `AnthropicBody` canonical text equals `anthropicBody`. Log `proto vectors: %d` (expect 4).
   - `TestPromptIsTheTypeScriptPrompt`: `req.System[0].Text == prompt.System()`; last content block text `== prompt.User()`; `Output.Name == "m02-proto-v3"`; the SHA-256 of `prompt.System()` equals `Meta().SystemSha256` (the prompt package also tests this; the repeat here guards the wiring).
3. Write `request.go`. API (exact): `const PromptVersion = prompt.Version`; `const DefaultMaxTokens = prompt.MaxTokens`; `type File struct{ Bytes []byte; MediaType string }`; `func MediaTypeOf(fileName string) (string, bool)`; `func IsMediaType(v string) bool`; `func KindHints() []string` (copy); `type DocumentClass string` and `func DocumentClassOf(kind string) (DocumentClass, bool)`; `func BuildRequest(model string, f File, maxTokens int) llm.Request` (`maxTokens <= 0` -> default). Constants for classes are NOT needed here (0163 adds the typed output). Implement until the tests pass; do not edit the test file.
4. Run §6.

## 5. Do not touch

`system.txt`, `user.txt`, `schema.json`, `meta.json` (any change goes through TypeScript and a regeneration), `packages/`. Hard rule 4.

## 6. Commands

- `cd backend && go test ./internal/extraction/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] 4 proto vectors: identical request hash and Anthropic body (count in the log)
- [ ] No Czech or any prompt text is typed in a `.go` file: `grep -rn "Jsi p\|Vyt" backend/internal/extraction --include=*.go | head` prints nothing
- [ ] Only the files of §3 changed

## 8. Stop and ask

Stop if: a hash differs and you cannot see why after two attempts (report vector name, both request JSONs trimmed to the first 400 characters, no more); the `prompt` package anchor is missing; 25 tool calls.

## 9. Report

`docs/tasks/0161-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/extraction/proto/request.go` (the request defines what leaves the system to the LLM vendor).

## Owner steps

None.
