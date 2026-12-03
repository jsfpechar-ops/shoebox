# 0188: Go signed-webhook sign and verify (platform, used by the inbound-email route)

Status: todo
Ticket: GO-28 | Depends on: 0100 | Base commit: 0374ca9 | Branch: task/0188-go-webhook-hmac | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `signWebhook` and `verifyWebhook` to Go with vectors generated from TypeScript, so the Cloudflare Email Worker (staying TypeScript at the edge) can sign and the Go API can verify identically.

## 2. Context

- Spec, M12 §4.5 and `packages/platform/src/webhooks/webhook.ts` (read it, 111 lines). Header `X-Shoebox-Signature: t=<unix>,v1=<hex HMAC-SHA256(secret, "<t>.<rawBody>")>`; a second `v1` is allowed (rotation, both keys accepted). Reject: header missing or blank: `missing`; length over 1024 or any parse failure (unknown key, duplicate `t`, `t` not `^\d{1,12}$`, `v1` not 64 lowercase hex, more than 2 `v1`, no `t`, no `v1`, part without `=`): `malformed`; `|now - t| > 300`: `expired`; no (secret, signature) pair equal: `mismatch`. Check order missing, malformed, expired, mismatch. Comparison constant time and evaluates every pair. Empty secrets list or an empty secret: error (TypeScript throws). `sign` with empty secret: error; `now` must be a non-negative integer.
- Constants: `WEBHOOK_SIGNATURE_HEADER`, tolerance 300, max body 1 048 576 (checked by the route, not here), max header 1024.
- Vector file `testdata/webhook-vectors-v1.json`: `{ "version": 1, "sign": [ {"secret","body","now","header"} ], "verify": [ {"secrets":[...], "header": <string|null>, "body", "now", "result": "ok"|"missing"|"malformed"|"expired"|"mismatch"|"throws"} ] }`. At least 6 sign probes (empty body, unicode body with Czech letters, 1 MB body is NOT included, secret with spaces) and 24 verify probes covering every reason, ok at `t = now - 300` and `now + 300`, expired at 301, rotation (two secrets, signature made with the second), two `v1` where only the second matches, header with whitespace around it (trim), empty secrets (`throws`).
- Go (package `webhook`, `backend/internal/platform/webhook`): constants `Header = "X-Shoebox-Signature"`, `ToleranceSeconds = 300`, `MaxBodyBytes = 1048576`, `MaxHeaderChars = 1024`; `Sign(secret, body string, now int64) (string, error)`, `type Result string` (`OK`, `Missing`, `Malformed`, `Expired`, `Mismatch`), `Verify(secrets []string, header *string, rawBody string, now int64) (Result, error)`; `crypto/hmac`, `crypto/sha256`, `hmac.Equal`.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/platform/test/webhook-snapshot.test.ts | create | GEN_SNAPSHOT pattern of 0180 |
| testdata/webhook-vectors-v1.json | create | generated |
| backend/internal/platform/webhook/webhook.go | create | sign and verify |
| backend/internal/platform/webhook/webhook_test.go | create | replays vectors |

No other file may change.

## 4. Steps

1. TS snapshot test as in 0180 step 1 (`now` is passed explicitly; never the wall clock).
2. Go test first: replay both lists, print `probes: N`; add one test that `Verify` evaluates all pairs (no early return: assert by a code comment and a benchmark-free test that a wrong first secret and right second secret gives `OK`).
3. Implement until it passes; do not edit the test. Run §6.

## 5. Do not touch

`apps/`, `packages/platform/src` (read only). No dependency.

## 6. Commands

- `pnpm --filter @shoebox/platform test -- webhook-snapshot 2>&1 | tail -30`
- `cd backend && go test ./internal/platform/webhook/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] Go replays 100 % of the vectors
- [ ] Constant-time comparison used (grep shows `hmac.Equal`, no `==` on signatures)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0188-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/platform/webhook/webhook.go` (authentication of internal webhooks).

## Owner steps

None.
