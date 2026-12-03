# 0199: Go HTTP middleware for signed internal webhooks (inbound e-mail routes)

Status: todo
Ticket: GO-39 | Depends on: 0188, 0184 | Base commit: 0374ca9 | Branch: task/0199-go-internal-hmac-middleware | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a reusable `net/http` middleware that verifies `X-Shoebox-Signature` and the 1 MiB body cap, so the Go API can host the three routes the Cloudflare Email Worker calls. The Email Worker itself stays TypeScript at the Cloudflare edge (see §2); this brief does not build the routes, only the guard.

## 2. Context

- Decision recorded in this brief (orchestrator pastes into decisions.md if the owner agrees): `apps/email-worker` is a Cloudflare Worker (ADR-005, ~150 lines, `postal-mime`, runs on the Workers JS runtime). It is NOT ported to Go. Today it is a stub (`apps/email-worker/src/index.ts` is one line) and the web routes `POST /api/internal/inbound-email/prepare`, `/api/internal/inbound-email`, `/api/internal/inbound-email/rejected` (M01 §6.5, HMAC) do not exist yet. When the ingestion brief builds them, they are built natively in Go behind this middleware, and the worker signs with `signWebhook` (TypeScript, 0188 vectors keep both sides equal).
- M12 §4.5: header `X-Shoebox-Signature: t=<unix>,v1=<hex>`; reject `|now - t| > 300 s`, mismatch, body over 1 MB; both keys accepted during rotation (7 days); replay is handled by the route through the unique `(org_id, message_id)` of `inbound_emails` (05 §4): a replayed call is a no-op returning 200 (not this brief).
- Go: package `internalauth` (`backend/internal/httpapi/internalauth`): `func Require(secrets func() []string, now func() time.Time, log *slog.Logger) func(http.Handler) http.Handler`. Steps inside: read at most `webhook.MaxBodyBytes+1` bytes with `http.MaxBytesReader`; over the limit: 413; read the body fully, `webhook.Verify(secrets(), header, body, now().Unix())` using 0188; reasons map to 401 with JSON `{"error":"unauthorized"}` for all four reasons (the response never says which); an empty or missing secrets list: 500 `{"error":"misconfigured"}` and an `errorCode` log; on success restore the body (`io.NopCloser(bytes.NewReader(body))`) and call next. The log line has `errorCode` = the reason (`missing|malformed|expired|mismatch|body_too_large|no_secret`) and never the header or body.
- `secrets` is a func so a rotation takes effect without restart.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/httpapi/internalauth/internalauth.go | create | middleware |
| backend/internal/httpapi/internalauth/internalauth_test.go | create | tests |

No other file may change.

## 4. Steps

1. Test first with `httptest`: signed request passes and the handler can read the full body; each of the four reasons gives 401 with the identical body; body of 1 048 577 bytes gives 413 before verification; two secrets, signature by the second passes; `secrets()` returning nil gives 500; log output never contains the secret, the signature or the body (asserted with distinctive strings); `now` injected, no wall clock.
2. Implement until it passes; do not edit the test. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `internal/platform/webhook` (use only). No dependency.

## 6. Commands

- `cd backend && go test ./internal/httpapi/internalauth/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass
- [ ] All four failure reasons are indistinguishable on the wire (asserted)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0199-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/httpapi/internalauth/internalauth.go` (authentication).

## Owner steps

Decide the Email Worker question in chat: confirm "Email Worker stays TypeScript at Cloudflare" (default) or ask for a different plan.
