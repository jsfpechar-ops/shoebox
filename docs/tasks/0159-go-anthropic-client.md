# 0159: Go Anthropic HTTP client, env resolution and dotenv

Status: todo
Ticket: GO-23 | Depends on: 0158 | Base commit: 0c9c758 | Branch: task/0159-go-anthropic-client | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add the Anthropic Messages client (plain `net/http`, no SDK: no new dependency, hard rule 7) to `backend/internal/llm`, with the same retry and error behaviour as `packages/extraction/src/llm/anthropic.ts`, plus env/provider resolution and the `.env.local` reader of `provider.ts`. Tests use a local `httptest` server and recorded bodies only; never the live API.

## 2. Context

- TypeScript source of truth (read-only): `packages/extraction/src/llm/anthropic.ts` (`createAnthropicClient`, `AnthropicHttpError`, `errorDetail`, `retryable`) and `packages/extraction/src/llm/provider.ts` (`resolveLlmEnv`, `createLlmClientFromEnv`, `parseDotEnv`, `loadDotEnvFile`), and its tests `packages/extraction/test/anthropic.test.ts`, `provider.test.ts`. Behaviour:
  - One call = one `POST` of the body from `AnthropicBody` (0158) to `https://api.anthropic.com/v1/messages` (replaceable), headers `content-type: application/json`, `x-api-key: <key>`, `anthropic-version: 2023-06-01`. Per-attempt timeout 180 s.
  - Up to 4 attempts. Retry (after sleeping `retryDelay * attempt`, default retryDelay 5 s, none after the last attempt) on a transport error, HTTP 429 and every HTTP >= 500 (529 included). Any other non-2xx -> return the error at once. 2xx -> `ResponseOf(body, request, elapsed ms)`.
  - Error: `HTTPError{Status, Detail}`; text `anthropic: HTTP <status>` plus `: <detail>` when detail is not empty; `Status` 0 for a transport error with detail = the error's **type name only** (never its text: it can contain the URL or request pieces). `Detail` for an HTTP error = `error.message` of the JSON body cut to 200 characters (runes), or empty when absent or unparsable. The request body and the API key never appear in any error or log (rule 4).
  - Default model `claude-sonnet-5-5`. Prices/cost are not this brief's job.
- Env (decision for Go): TypeScript's default provider is `gemini` (prototype, golden set only). **Go supports `anthropic` only**: `SHOEBOX_LLM_PROVIDER` unset or empty means `anthropic`; any other value (including `gemini`) -> `ErrProviderUnsupported` whose text is `SHOEBOX_LLM_PROVIDER=<value> is not supported (anthropic only)`. Key variable `ANTHROPIC_API_KEY`; model variable `SHOEBOX_LLM_MODEL` (empty -> default). Missing or blank key -> `*KeyMissingError{KeyEnv:"ANTHROPIC_API_KEY"}` with text `ANTHROPIC_API_KEY is not set`. `hasKey` is true for a non-blank trimmed key. Open owner question: whether the Gemini adapter is ported at all (default: no).
- `.env` format (`parseDotEnv`): lines `KEY=value`; blank lines and `#` lines ignored; optional `export ` prefix; key `[A-Za-z_][A-Za-z0-9_]*`; whitespace around `=` allowed; the value is trimmed; a value wrapped in the same quote character (`'` or `"`, at least 2 characters) is unwrapped, otherwise text from the first ` #` (space then hash) on is cut and the value trimmed. `loadDotEnvFile(path, env)` sets only keys not already present in `env`, returns the keys it set, and a missing file returns none (any other read error is returned).
- No float: token counts are `int`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/llm/anthropic.go | create | client, `HTTPError` |
| backend/internal/llm/env.go | create | `ResolveEnv`, `NewClientFromEnv`, errors, dotenv |
| backend/internal/llm/anthropic_test.go | create | step 1 tests |
| backend/internal/llm/env_test.go | create | step 3 tests |

## 4. Steps

1. Write `anthropic_test.go` (package `llm`) with these tests, then `anthropic.go`. Helper: an `httptest.NewServer` whose handler pops the next `{status, body}` from a slice, records `*http.Request` headers and the body, and writes the answer; the client gets `BaseURL: srv.URL`, `APIKey: "k"`, `Sleep: func(time.Duration){}` (records the delays). A `okBody` constant is the TypeScript test body: `{"type":"message","model":"claude-sonnet-5-5","stop_reason":"end_turn","content":[{"type":"thinking","thinking":""},{"type":"text","text":"{\"a\":\"1\",\"b\":[]}"}],"usage":{"input_tokens":100,"output_tokens":20,"cache_read_input_tokens":5,"cache_creation_input_tokens":0}}`; the request has an `Output` with a small object schema.
   - `TestPostsWithHeaders`: response `JSON` equals `{"a":"1","b":[]}` (after decode), server saw `x-api-key: k`, `anthropic-version: 2023-06-01`, `content-type: application/json`, and a body whose `model` equals the request model and that contains `output_config`.
   - `TestRetries429And529ThenSucceeds`: answers 429 (body `{"type":"error","error":{"type":"rate_limit_error","message":"slow"}}`), 529, 200 -> 3 server hits; recorded sleeps are `[5s, 10s]`.
   - `TestDoesNotRetry400`: one hit; error is `*HTTPError` with `Status 400`; `err.Error() == "anthropic: HTTP 400: bad schema"` (body `{"type":"error","error":{"type":"x","message":"bad schema"}}`).
   - `TestGivesUpAfterFourAttempts`: four 503 answers -> 4 hits, error `anthropic: HTTP 503`, sleeps `[5s,10s,15s]`.
   - `TestTransportErrorIsRetriedAndNamesOnlyTheType`: the server closes the connection (hijack and close) twice, then answers 200 -> success; and a second client pointed at a closed port with `MaxAttempts: 1` returns an `*HTTPError` with `Status 0` whose text does **not** contain `127.0.0.1` nor the API key.
   - `TestDetailIsCutTo200Runes`: an error message of 300 `é` characters -> detail has 200 runes.
   - `TestContextCancelStopsRetries`: a cancelled context returns an error without further hits.
   API (exact): `const AnthropicURL = "https://api.anthropic.com/v1/messages"`, `AnthropicVersion = "2023-06-01"`, `DefaultModel = "claude-sonnet-5-5"`, `DefaultMaxAttempts = 4`, `DefaultRetryDelay = 5 * time.Second`, `DefaultTimeout = 180 * time.Second`; `type HTTPError struct{ Status int; Detail string }`; `type AnthropicOptions struct { APIKey string; BaseURL string; Doer interface{ Do(*http.Request) (*http.Response, error) }; Timeout time.Duration; MaxAttempts int; RetryDelay time.Duration; Sleep func(time.Duration) }`; `func NewAnthropic(o AnthropicOptions) *AnthropicClient` implementing `Client` (0158). Read the body with `io.ReadAll` and cap it at 32 MiB.
2. Run `cd backend && go test ./internal/llm/... 2>&1 | tail -30` -> ok.
3. Write `env_test.go`, then `env.go`. Tests (port of `provider.test.ts`, anthropic branch only): `ResolveEnv` defaults (provider anthropic, model `claude-sonnet-5-5`, `HasKey` false); `SHOEBOX_LLM_MODEL=claude-haiku-5-5` is used; blank key `"  "` -> `HasKey` false; `SHOEBOX_LLM_PROVIDER=gemini` -> `errors.Is(err, ErrProviderUnsupported)` and the exact message; `NewClientFromEnv` without key -> `*KeyMissingError`; with key and `Doer` injected -> a client whose `Complete` works against a fake `Doer` returning the TypeScript test body `{"model":"claude-sonnet-5-5","stop_reason":"end_turn","content":[{"type":"text","text":"hi"}],"usage":{"input_tokens":1,"output_tokens":1}}` (text `hi`); `ParseDotEnv` table (comments, `export`, single and double quotes, ` #` cut, `A=b#c` keeps `b#c`, spaces around `=`, invalid key line ignored); `LoadDotEnvFile` sets only unset keys, returns them sorted, missing file returns none (use `t.TempDir()`). API (exact): `type EnvConfig struct{ Provider, Model, KeyEnv string; HasKey bool }`; `ResolveEnv(env map[string]string) (EnvConfig, error)`; `NewClientFromEnv(env map[string]string, o AnthropicOptions) (Client, EnvConfig, error)`; `ParseDotEnv(text string) map[string]string`; `LoadDotEnvFile(path string, env map[string]string) ([]string, error)`.
4. Run §6.

## 5. Do not touch

`canonical.go`, `types.go`, `hash.go`, `anthropic_body.go`, `anthropic_response.go` (from 0158), `packages/`. No dependency. Hard rule 4: no test may print the key or a body.

## 6. Commands

- `cd backend && go test ./internal/llm/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] All tests above pass, none skipped; no test reaches the internet (`grep -rn "anthropic.com" backend/internal/llm/*_test.go | head` shows only constant checks)
- [ ] `grep -rn "log\.\|fmt.Print" backend/internal/llm | grep -v _test | head` prints nothing
- [ ] go.mod unchanged

## 8. Stop and ask

Stop if: the TypeScript retry or error rule in §2 differs from `anthropic.ts` (report the difference); a test fails twice; a dependency seems needed; 25 tool calls.

## 9. Report

`docs/tasks/0159-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/llm/anthropic.go` (sends document content to a third party and spends money: retries, key handling, error text).

## Owner steps

1. Answer the open question: port the Gemini adapter (golden-set prototype only) or drop it? Default: drop.
