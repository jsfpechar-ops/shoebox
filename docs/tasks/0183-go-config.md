# 0183: Go platform config loader (worker env)

Status: todo
Ticket: GO-23 | Depends on: 0100 | Base commit: 0374ca9 | Branch: task/0183-go-config | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port the worker environment parsing to `backend/internal/platform/config`: required and optional variables, defaults and validation, with error messages that name variables and never print values (they can be database URLs with passwords).

## 2. Context

- TypeScript source `apps/worker/src/worker.ts`:

```ts
const envSchema = z.object({
  DATABASE_URL: z.string().min(1),
  WORKER_DATABASE_URL: z.string().min(1),
  PORT: z.coerce.number().int().min(0).max(65535).default(8080),
  PGBOSS_SCHEMA: z.string().regex(/^[a-z_][a-z0-9_]*$/).default('pgboss'),
});
```
- `apps/worker/src/doc-extract/register.ts`: the doc.extract handler registers only when `ANTHROPIC_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` are all non-empty; model = `SHOEBOX_LLM_MODEL` or `claude-haiku-5-5`; otherwise a warning names the missing variables.
- Design: `Load(getenv func(string) string) (WorkerConfig, error)` so tests pass a map; never `os.Getenv` inside the package except in `LoadFromOS()`. All problems are collected and returned in one error listing variable names, sorted. Values never appear in errors.
- Do not add Go-only variables except these three (they are used by later briefs): `SHOEBOX_RULES_PATH` (path of the rules snapshot of 0103, default `/app/rules-snapshot-v1.json`, field `RulesPath`), `SHOEBOX_MODE` (`live` default, or `shadow`, any other value is an error; shadow semantics are 0240) and `SHOEBOX_LOG_LEVEL` (`info` default; `debug|info|warn|error`).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/platform/config/config.go | create | `WorkerConfig`, `Load`, `LoadFromOS`, `DocExtract` |
| backend/internal/platform/config/config_test.go | create | tests below |

No other file may change.

## 4. Steps

1. Create the test (package `config`): table tests with a map-backed getenv: (a) minimal valid env gives Port 8080, RulesPath `/app/rules-snapshot-v1.json`, Schema `pgboss`, Mode `live`, Level `info`; (b) both URLs missing returns one error whose text contains `DATABASE_URL` and `WORKER_DATABASE_URL` and not `postgres://`; (c) `PORT=70000`, `PORT=abc`, `PORT=-1` each error naming `PORT`; `PORT=0` is valid; (d) `PGBOSS_SCHEMA=Bad-Name` errors, `my_schema` valid; (e) `SHOEBOX_MODE=shadow` valid, `x` errors; (f) the value of a bad variable never appears in the error (use `PORT=secret123`); (g) `DocExtract()` returns `(cfg, true)` only when all three variables are set, model default `claude-haiku-5-5`, and the missing names otherwise via `DocExtractMissing()`.
2. Create config.go: struct `WorkerConfig{ServiceURL, WorkerURL string; Port int; BossSchema string; Mode string; LogLevel string; env map...}` (keep the optional doc-extract values in unexported fields; expose `DocExtract() (DocExtractConfig, bool)` and `DocExtractMissing() []string`). `DocExtractConfig{AnthropicKey, SupabaseURL, SupabaseServiceKey, Model string}`; give it a `String()` and `GoString()` that print `DocExtractConfig{redacted}` so a stray log cannot leak keys. Same for `WorkerConfig` (print `WorkerConfig{redacted}`).
3. Implement until the tests pass; do not edit the test. Run §6.

## 5. Do not touch

`apps/`, `packages/`. No dependency. Hard rule 4: no secrets in errors.

## 6. Commands

- `cd backend && go test ./internal/platform/config/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass, including the no-value-in-error test
- [ ] `fmt.Sprintf("%v %+v %#v", cfg, cfg, cfg)` shows no URL or key (asserted in a test)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0183-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/platform/config/config.go` (secrets handling).

## Owner steps

None.
