# 0221: Bearer-token middleware and auth wiring of the API

Status: todo
Ticket: GO-API-06 | Depends on: 0218, 0220 | Base commit: 0c9c758 | Branch: task/0221-api-auth-middleware | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation: authentication gate) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Put an authentication gate in front of every API route except health: a request without a valid Supabase bearer token gets `401 unauthenticated`, a valid one carries its `Principal` in the context. `cmd/api` builds the verifier from env.

## 2. Context

- `auth.Verifier.Verify(ctx, raw) (Principal, error)` (0219), `auth.NewJWKS`, `auth.SupabaseIssuer`, `auth.SupabaseJWKSURL` (0220), `problem.Write` (0217), `api.NewHandler(Deps)` and `RequestIDFrom` (0218).
- Public routes: exactly `GET /v1/health` (the spec sets `security: []` only there). Everything else, including unknown paths, goes through the gate (an unknown path answers 401 before 404, so the route list is not probeable without a token).
- The web calls the API from its Next.js server with the user's access token (server to server). No CORS headers, no cookies read, no `access_token` query parameter accepted.
- 401 responses add `WWW-Authenticate: Bearer` (RFC 6750). The token, its claims and the Authorization header are never logged (rule 4).
- Env for `cmd/api`: `SUPABASE_URL` (required), `SUPABASE_JWT_SECRET` (optional, legacy/local HS256; at least 32 bytes). Never print either.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/auth/middleware.go | create | TokenVerifier, Require, context helpers |
| backend/internal/auth/middleware_test.go | create | no tag |
| backend/internal/api/server.go | edit | `Deps.Auth`, gate in NewHandler |
| backend/internal/api/server_test.go | edit | add the gate cases |
| backend/cmd/api/main.go | edit | build JWKS + verifier from env |

No other file may change.

## 4. Steps

1. `middleware.go`:
   ```go
   type TokenVerifier interface {
   	Verify(ctx context.Context, raw string) (Principal, error)
   }
   func WithPrincipal(ctx context.Context, p Principal) context.Context
   func PrincipalFrom(ctx context.Context) (Principal, bool)
   // Require verifies the bearer token and calls next with the principal in the context; on any
   // failure it calls deny (which writes 401) and never calls next.
   func Require(v TokenVerifier, deny http.HandlerFunc, next http.Handler) http.Handler
   ```
   Header parsing: exactly one `Authorization` header value; scheme `Bearer` case-insensitive, one space, a non-empty token without spaces; anything else → deny. `PrincipalFrom` on a context without one → `ok=false`.
2. `middleware_test.go`: fake verifier (accepts `"good"` → `Principal{UserID: "aaaaaaaa-0000-4000-8000-0000000a0001"}`, else `auth.ErrInvalidToken`). Cases → deny called, next not: no header; `Basic good`; `Bearer` alone; `Bearer  good` (two spaces); `Bearer good extra`; two Authorization headers; `?access_token=good` only; cookie `sb-access-token=good` only; `Bearer bad`. → next called with the principal: `Bearer good`, `bearer good`.
3. `server.go`: add `Auth auth.TokenVerifier` to `Deps` (nil → every protected route is 401: fail closed). In `NewHandler`, inside the existing chain and before the mux: if `r.Method == GET && r.URL.Path == "/v1/health"` serve the mux directly, else `auth.Require(deps.Auth, deny, mux)` where `deny` sets `WWW-Authenticate: Bearer` and writes `problem.Unauthenticated` with the request id.
4. `server_test.go`: add, with the fake verifier: `GET /v1/me` without a token → 401 `unauthenticated` + `WWW-Authenticate: Bearer`; `GET /v1/nope` without a token → 401; `GET /v1/me` with `Bearer good` → not 401 (503 `unavailable` until 0223); `GET /v1/health` without a token → not 401; `Deps{Auth: nil}` + `Bearer good` → 401. The access log of the authenticated request contains neither `good` nor the user id.
5. `cmd/api/main.go`: read `SUPABASE_URL` (exit 1 "SUPABASE_URL must be set"), build `issuer`, `jwksURL`, `auth.NewJWKS(...)`, `auth.NewVerifier(auth.Config{Issuer: issuer, Audience: "authenticated", Keys: jwks, HS256Secret: secret-or-nil})`; a config error exits 1 with the error code only.
6. Run §6.

## 5. Do not touch

`verify.go`, `jwks.go`, `backend/internal/api/gen`, the db tree. Rules 3 and 4.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. `cd backend && go test ./internal/auth/ ./internal/api/... 2>&1 | tail -30` → ok
3. `cd backend && SUPABASE_URL= API_DATABASE_URL=x go run ./cmd/api 2>&1 | tail -3` → `SUPABASE_URL must be set`, exit 1

## 7. Acceptance

- [ ] All cases pass; only `GET /v1/health` is reachable without a token; nil verifier fails closed
- [ ] `grep -rn "Authorization\|token" backend/internal/api/middleware.go` shows no logging of either

## 8. Stop and ask

Stop if: the generated mux cannot be wrapped as above without editing `gen`; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0221-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/auth/middleware.go`, `backend/internal/api/server.go` (the authentication gate).

## Owner steps

None (env values are set in the deploy brief, later).
