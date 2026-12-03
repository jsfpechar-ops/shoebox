# 0185: Go observability hooks (error reporter, tracer, metrics) and content scrubber

Status: todo
Ticket: GO-25 | Depends on: 0184 | Base commit: 0374ca9 | Branch: task/0185-go-obs-hooks | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Define the vendor-neutral interfaces the Go backend uses for error reporting, tracing and metrics, with no-op defaults, the W3C `traceparent` helpers and the scrubber that removes e-mail, IBAN, Czech account number and birth-number patterns. The Sentry and OpenTelemetry SDK adapters are NOT in this brief: each needs an owner decision line first (hard rule 7).

## 2. Context

- M12 §4.7: errors go to Sentry (EU), `sendDefaultPii: false`, a `beforeSend` scrubber removes request bodies, cookies, query strings and redacts patterns: e-mail, IBAN, Czech account numbers, RČ, amounts paired with names. Tracing: OpenTelemetry, trace context travels as `traceparent` (never in the job payload). Metrics names (OTel to Cloud Monitoring): `pipeline_stage_duration_seconds{stage,method}`, `upload_to_ready_seconds`, `documents_total{status}`, `jobs_failed_total{name}`, `job_queue_depth{name}`, `dlq_size{name}`, `llm_calls_total{model,stage}`, `llm_cost_usd_total{model}`, `registry_requests_total{source,outcome}`, `inbound_emails_total{outcome}`.
- No float: nofloat test bans `float64` outside `internal/ratio`. Sampling, histograms and cost values are adapter concerns; the interface passes durations as `time.Duration` and counts as `int64`. The cost metric is therefore NOT in the interface (a later adapter brief adds it with a decimal type).
- Interfaces (stdlib only), package `obs` at `backend/internal/platform/obs`:
  - `type ErrorReporter interface{ Capture(ctx context.Context, err error, fields map[string]string) }`: implementations must run `Scrub` on every string they send and never send `err.Error()` unscrubbed.
  - `type Span interface{ End(); SetError(code string) }`; `type Tracer interface{ Start(ctx context.Context, name string) (context.Context, Span) }`.
  - `type Metrics interface{ Count(name string, delta int64, labels map[string]string); Observe(name string, d time.Duration, labels map[string]string) }`.
  - `Noop` implementing all three; `const` for the metric names above (string constants, snake_case, identical to M12).
  - `Scrub(s string) string`: replaces matches with `[redacted]`. Patterns: e-mail `[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}`; IBAN `\b[A-Z]{2}\d{2}(?: ?[A-Z0-9]{2,4}){3,8}\b`; Czech account `\b(?:\d{1,6}-)?\d{2,10}/\d{4}\b`; RČ `\b\d{6}/?\d{3,4}\b`. Adjust a regexp only if a test below fails, never loosen it silently.
  - `type TraceContext struct{ TraceID, SpanID string; Sampled bool }`, `ParseTraceparent(s string) (TraceContext, bool)` (format `00-<32 hex>-<16 hex>-<2 hex>`, lowercase, all-zero ids invalid, version `ff` invalid, flags bit 0 = sampled), `FormatTraceparent(TraceContext) string`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/platform/obs/obs.go | create | interfaces, Noop, metric names |
| backend/internal/platform/obs/scrub.go | create | `Scrub` |
| backend/internal/platform/obs/traceparent.go | create | parse/format |
| backend/internal/platform/obs/obs_test.go | create | tests below |

No other file may change.

## 4. Steps

1. Create `obs_test.go` (package `obs`): (a) `Scrub("mail jan.novak@example.cz now")` has no `@`; (b) `Scrub("CZ6508000000192000145399")` and `Scrub("CZ65 0800 0000 1920 0014 5399")` are `[redacted]`; (c) `Scrub("19-2000145399/0800")` and `Scrub("123456/0800")` contain no digit run of 6 or more; (d) RČ `Scrub("rc 810101/1234 ok")` is `rc [redacted] ok`; (e) `Scrub("Invoice 2026-001 total 1210.50 CZK")` is unchanged; (f) `Scrub("")` is empty; (g) traceparent round trip: parse `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01` gives Sampled true and `FormatTraceparent` returns the same string; invalid cases return false: wrong length, uppercase hex, all-zero trace id, all-zero span id, version `ff`, extra field; (h) `Noop` satisfies the three interfaces (compile-time assertions) and `Capture`, `Start`+`End`, `Count`, `Observe` do not panic.
2. Create the three source files; implement until the tests pass; do not edit the test.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, go.mod. No Sentry or OpenTelemetry import (no dependency; hard rule 7).

## 6. Commands

- `cd backend && go test ./internal/platform/obs/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass
- [ ] go.mod unchanged
- [ ] No `float32`/`float64` in the package (nofloat passes)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0185-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/platform/obs/scrub.go` (privacy scrubber).

## Owner steps

Not blocking this brief: before an adapter brief can be written the owner must add a decision line allowing `github.com/getsentry/sentry-go` and `go.opentelemetry.io/otel` (+ OTLP trace exporter), pinned versions chosen by the orchestrator.
