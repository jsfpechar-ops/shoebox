# 0184: Go logger with field allowlist (no document content in logs)

Status: todo
Ticket: GO-24 | Depends on: 0100 | Base commit: 0374ca9 | Branch: task/0184-go-logging | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Build the Go logger on `log/slog` so a log line can only carry the allowlisted keys, errors are reduced to a code, and nothing nested leaks. This ports the guarantee of `packages/platform/src/logger` (M12 §4.7: never log file names, document text, extracted values, partner names, e-mail subjects or addresses, IBANs, amounts, prompts or LLM outputs).

## 2. Context

- Allowlist, from `packages/platform/src/logger/allowlist.ts`: `service, env, release, requestId, traceId, orgId, userId, jobName, jobId, documentId, stage, durationMs, errorCode` plus `ts`, `level`, `msg`. Any other key is dropped; values must be string, bool, finite number or null; nested objects and groups are dropped.
- TypeScript behaviour in `logger.ts`: an `Error` argument becomes `{ errorCode }` where code = `err.code` if a string else `err.name`; the error message and stack are never printed; output keys `ts` (ISO-8601 UTC, milliseconds, `Z`), `level` (`info|warn|error|debug`), `msg`. Mandatory per-request/job context: `requestId` and `traceId` (`WithContext`).
- Go design: `slog.NewJSONHandler(w, &slog.HandlerOptions{Level, ReplaceAttr})`. `ReplaceAttr` runs for built-in keys and for every attr: (1) groups non-empty means drop; (2) built-ins: `time` renamed `ts` and formatted `2006-01-02T15:04:05.000Z07:00` in UTC, `level` lowercased, `msg` kept; remove `source`; (3) key not in allowlist means drop; (4) value kind other than String/Bool/Int64/Uint64/Float64(finite)/Duration-converted-to-ms-for-`durationMs`/Any(nil) means drop; (5) a value implementing `error` under any key... is a different key so it is dropped; but the key `errorCode` may be given an `error`, then store its code: `interface{ Code() string }` if implemented, else the Go type name from `fmt.Sprintf("%T", err)`.
- Provide `New(opts Options) *slog.Logger` (`Options{Service, Env, Release string; Level slog.Level; Out io.Writer}`) and `WithContext(l *slog.Logger, c LogContext) *slog.Logger` where `LogContext{RequestID, TraceID, OrgID, UserID, JobName, JobID, DocumentID, Stage string}` (empty optional fields omitted; empty RequestID or TraceID: returns an error).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/platform/logging/logging.go | create | `Options`, `New`, `LogContext`, `WithContext`, allowlist |
| backend/internal/platform/logging/logging_test.go | create | tests below |

No other file may change.

## 4. Steps

1. Create the tests (package `logging`), writing to a `bytes.Buffer` and decoding each line as `map[string]any`: (a) a call with attrs `partnerName`, `iban`, `text`, `amount`, `fileName`, `err` outputs none of those keys (assert the raw output does not contain the values `ACME s.r.o.`, `CZ6508000000192000145399`); (b) allowlisted keys pass: `orgId`, `jobName`, `documentId`, `durationMs` (int 12); (c) a nested `slog.Group("doc", "text", "secret")` produces nothing and the raw output has no `secret`; (d) `errorCode` given `errors.New("leak: Novak 123")` outputs `*errors.errorString` and not `leak`; given an error with `Code() string` returning `E42` outputs `E42`; (e) `ts` matches `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z$`, `level` is `info`, base keys `service`, `env`, `release` appear on every line; (f) `WithContext` with empty TraceID returns an error; with full context lines carry `requestId`, `traceId`; (g) `slog.Duration("durationMs", 1500*time.Millisecond)` prints 1500; (h) a float NaN value for `durationMs` is dropped.
2. Create logging.go. Implement until the tests pass; do not edit the test.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/platform` (read only). Hard rule 4. No dependency (stdlib `log/slog`).

## 6. Commands

- `cd backend && go test ./internal/platform/logging/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All 8 tests pass
- [ ] The raw-output assertions prove none of the forbidden values appear

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0184-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/platform/logging/logging.go` (privacy boundary: a leak here is a GDPR incident).

## Owner steps

None.
