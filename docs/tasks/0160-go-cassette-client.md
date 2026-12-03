# 0160: Go cassette client (replay, record, live) sharing the TypeScript cassette files

Status: todo
Ticket: GO-24 | Depends on: 0158 | Base commit: 0c9c758 | Branch: task/0160-go-cassette-client | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a Go cassette client with the same replay/record/live modes, file layout and JSON format as `packages/testkit/src/llm/cassette.ts`, so the golden-set cassettes recorded once (by TypeScript or Go) serve both languages. Proof: three cassette files written by TypeScript are replayed by Go, and Go's recording of the same responses is byte-identical.

## 2. Context

- TypeScript source (read-only): `packages/testkit/src/llm/cassette.ts` (155 lines). Behaviour, copied:
  - Path: `{model}/{promptVersion}/{sha256(canonicalJson(request))}.json` under a root directory (for the golden set: `testdata/golden-v1/cassettes`). Go already has `llm.CassettePath` and `llm.RequestHash` (0158).
  - File body (`JSON.stringify(file, null, 2) + "\n"`): `{"version":1,"model","prompt_version","request_sha256","response":<LlmResponse>}`. It never contains the request (rule 4), only its hash.
  - `replay`: file missing -> error `MissingCassetteError`, text `missing cassette, run \`pnpm eval --record\` (<path>)`; present -> must parse, `version == 1` and `response` an object, else `invalid cassette file: <path>`; return `response`.
  - `record` and `live` need a live client, else the constructor fails with `cassette client in <mode> mode needs a live LlmClient`. `record`: call live, write the file, return the response. `live`: call live, write nothing.
  - Store: `read(path)` returns the body or "missing"; `write(path, body)` creates directories. In-memory store for tests, file store for disk.
- `llm.Response` field order (`model, stopReason, text, json, usage, latencyMs`) already equals the TypeScript object order, so `json.MarshalIndent`-style output can be byte-identical when strings contain no `<`, `>`, `&`, U+2028, U+2029. Use `json.NewEncoder` with `SetEscapeHTML(false)` and `SetIndent("", "  ")`; it appends a newline like the TypeScript writer. (Go still escapes U+2028 and U+2029; this is accepted, files stay equivalent JSON; note it in the report.)
- No float, stdlib only.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/testkit/test/go-cassette-fixtures.test.ts | create | records 3 cassettes with the TypeScript client into `testdata/go-parity/cassettes/`, keeps them in sync |
| testdata/go-parity/cassettes/** | create | generated, committed (3 files) |
| backend/internal/llm/cassette.go | create | store interface, `FSStore`, `MemoryStore`, `CassetteClient`, errors |
| backend/internal/llm/cassette_test.go | create | tests (step 3) |

## 4. Steps

1. Create the TypeScript test. It builds three requests (synthetic: a text-only request with model `claude-haiku-5-5`, promptVersion `m02-proto-v3`; one with a system block `cache: true` and an `output` schema; one with `claude-sonnet-5-5` and `effort: 'medium'`), three fixed `LlmResponse` objects (model, stopReason `end_turn`, text, `json` object or null, usage with 4 integers, `latencyMs` 12/34/56), records them via `createCassetteClient({ mode: 'record', store: memoryCassetteStore(), live })` where `live.complete` returns the fixed response for the request in turn, and then compares `store.files` (path -> body) with the files under `testdata/go-parity/cassettes/` (read with `fsCassetteStore` semantics: the relative path is the key). `GO_VECTORS_UPDATE=1` writes the files (create directories). Assert exactly 3 files. Import from `../src/llm/cassette` and `@shoebox/extraction` as `packages/testkit/test/llm-cassette.test.ts` does (read its imports, 20 lines, first).
2. Generate and re-run: `GO_VECTORS_UPDATE=1 pnpm --filter @shoebox/testkit test -- go-cassette-fixtures 2>&1 | tail -30`, then without the variable; `find testdata/go-parity/cassettes -type f | head`.
3. Write `cassette_test.go` first (package `llm`), then `cassette.go`. Tests (the Go test builds the same three requests and responses as the TypeScript test; copy them from that test file into Go struct literals):
   - `TestReplaysTypeScriptCassettes`: for each request, a `CassetteClient` in replay mode over `FSStore("../../../testdata/go-parity/cassettes")` returns a `Response` equal to the expected one (compare JSON-decoded).
   - `TestRecordIsByteIdenticalToTypeScript`: record mode over a `MemoryStore` with a live fake returning the same responses; each stored body equals (`bytes.Equal`) the committed file at the same path; stored paths equal the committed file paths.
   - `TestReplayMissingCassette`: error is `*MissingCassetteError`, message `missing cassette, run \`pnpm eval --record\` (<path>)`; the live fake is never called.
   - `TestLiveModeWritesNothing`: live mode calls the fake and the store stays empty.
   - `TestRecordAndLiveNeedLiveClient`: `NewCassetteClient(ModeRecord, store, nil)` and `ModeLive` fail with `cassette client in record mode needs a live LlmClient` (and `live`).
   - `TestInvalidCassetteFile`: a body `{"version":2,"response":{}}` -> `invalid cassette file: <path>`; a body `not json` -> an error (any text).
   - `TestFSStoreCreatesDirectories` with `t.TempDir()` and a path of three segments.
   API (exact): `type Mode string` with `ModeReplay`, `ModeRecord`, `ModeLive`; `type Store interface { Read(path string) (body []byte, found bool, err error); Write(path string, body []byte) error }`; `func FSStore(root string) Store`; `func NewMemoryStore() *MemoryStore` (exported field `Files map[string][]byte`); `type MissingCassetteError struct{ Path string }`; `func NewCassetteClient(mode Mode, store Store, live Client) (*CassetteClient, error)` implementing `Client`. Never print a request.
4. Run §6.

## 5. Do not touch

`packages/testkit/src/`, `canonical.go`, `hash.go`, other `llm` files. No dependency. Hard rule 4.

## 6. Commands

- `pnpm --filter @shoebox/testkit test -- go-cassette-fixtures 2>&1 | tail -30` -> pass
- `cd backend && go test ./internal/llm/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean

## 7. Acceptance

- [ ] 3 TypeScript-written cassettes replay in Go and Go's recording is byte-identical (`bytes.Equal` in the test)
- [ ] The missing-cassette message equals the TypeScript constant `MISSING_CASSETTE_MESSAGE` plus ` (<path>)` (compare with `grep -n "missing cassette" packages/testkit/src/llm/cassette.ts`)
- [ ] No file outside §3 changed

## 8. Stop and ask

Stop if: byte equality fails for a reason other than formatting you can fix in the encoder settings (report the first differing line); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0160-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/llm/cassette.go` (live mode and record mode spend money; replay must never reach the network).

## Owner steps

None.
