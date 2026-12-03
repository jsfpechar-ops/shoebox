# 0187: Go Supabase Storage client behind BlobStore (platform storage, part 2)

Status: todo
Ticket: GO-27 | Depends on: 0186 | Base commit: 0374ca9 | Branch: task/0187-go-blobstore-supabase | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `BlobStore` for the Supabase Storage HTTP API with `net/http` only, matching the calls of the TypeScript client byte for byte, tested with `httptest`. No network call to a real project in this brief.

## 2. Context

- TypeScript source: `packages/platform/src/blob-store/supabase-blob-store.ts` (read it; 137 lines). Behaviour to mirror:
  - base = `<url without trailing slashes>/storage/v1`; bucket default `org-files`; headers on every call: `apikey: <ApiKey>`, `authorization: Bearer <AccessToken or ApiKey>`.
  - `Put`: `POST /object/<bucket>/<path>`, headers `content-type`, `x-upsert: false`, raw body.
  - `Get`: `GET /object/<bucket>/<path>`, returns the body bytes.
  - `PresignPut`: `POST /object/upload/sign/<bucket>/<path>`, body `{}`, `content-type: application/json`; response JSON `{url, token}` (both strings, else `upstream`); result `URL = base + url`.
  - `SignedURL`: `POST /object/sign/<bucket>/<path>`, body `{"expiresIn": <ttl>}`; response `{signedURL}` (string else `upstream`); result `base + signedURL`; ttl 0 means 300; validate with `AssertTTL`.
  - `Delete`: validate all paths, empty list makes no call; `DELETE /object/<bucket>`, body `{"prefixes":[...]}`.
  - Every path goes through `AssertBlobPath` before any request. Status mapping: transport error: `upstream` status 0; 404 `not_found`; 401 or 403 `forbidden`; any other non-2xx `upstream` with the status. Errors never carry the path, the URL or the body.
- Config (`SupabaseConfig{URL, APIKey, AccessToken, Bucket string; HTTP *http.Client}`; nil HTTP means a client with a 30 s timeout). Constructor `NewSupabase(cfg SupabaseConfig) BlobStore`. The response body of `Get` is read fully with a 64 MiB cap (error `upstream` when exceeded).
- Nothing here logs.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/platform/blobstore/supabase.go | create | client |
| backend/internal/platform/blobstore/supabase_test.go | create | httptest tests |

No other file may change.

## 4. Steps

1. Write `supabase_test.go` first, with an `httptest.Server` recording method, path, headers and body: one test per method asserting the exact request of §2 (including `x-upsert: false`, both auth headers, trailing slash on URL trimmed); status table: 404, 401, 403, 500, 200-with-bad-JSON for `PresignPut`/`SignedURL`; transport error (closed server) is `upstream` with status 0; invalid path (`org/x/files/y`) makes no request (server counter stays 0); `Delete(nil)` makes no request; `Get` of a 65 MiB body fails with `upstream`; error strings contain neither the path nor the server URL.
2. Implement `supabase.go` until it passes; do not edit the test.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `paths.go` (0186). No dependency, no real network.

## 6. Commands

- `cd backend && go test ./internal/platform/blobstore/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All tests pass
- [ ] go.mod unchanged
- [ ] grep shows no `log` or `slog` import in supabase.go

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0187-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/platform/blobstore/supabase.go` (service-role key is the bearer; a leak is critical).

## Owner steps

None.
