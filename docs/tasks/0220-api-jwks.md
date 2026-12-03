# 0220: Supabase JWKS key source (stdlib, cached, rotation-safe)

Status: todo
Ticket: GO-API-05 | Depends on: 0219 | Base commit: 0c9c758 | Branch: task/0220-api-jwks | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation: signing keys) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement `auth.KeySource` over the Supabase JWKS endpoint with the standard library: keys cached by `kid`, a refresh when an unknown `kid` appears (key rotation) that cannot be used to hammer Supabase, and strict key validation. Together with 0219 the API can verify asymmetric Supabase tokens.

## 2. Context

- `auth.KeySource` (0219): `PublicKey(ctx context.Context, kid, alg string) (crypto.PublicKey, error)`; alg is `"ES256"` or `"RS256"`.
- JWKS URL `<SUPABASE_URL>/auth/v1/.well-known/jwks.json`, issuer `<SUPABASE_URL>/auth/v1` (`[verify]` both on supabase.com/docs, JWT signing keys; record the URL). JWK fields (RFC 7517/7518): `kty` (`EC`|`RSA`), `kid`, `alg`, `use`, EC `crv` `x` `y` (base64url, 32 bytes each for P-256), RSA `n` `e` (base64url big-endian).
- No new dependency (rule 7): `net/http`, `encoding/json`, `encoding/base64`, `crypto/ecdh` (point validation: `ecdh.P256().NewPublicKey(0x04||x||y)`), `crypto/ecdsa`, `crypto/rsa`, `math/big`, `sync`.
- Outbound request (rules.md Privacy and security: "New outbound request or processor: give the reason in the PR and add a decisions line"): Supabase is an existing processor (EU); the PR body names the reason "verify access tokens"; no new decisions line is needed for the same vendor. If the reviewer disagrees, that is a question, not a stop.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/auth/jwks.go | create | JWKS, config, URL helpers |
| backend/internal/auth/jwks_test.go | create | httptest server cases |

No other file may change.

## 4. Steps

1. `jwks.go`:
   ```go
   type JWKSConfig struct {
   	URL        string        // https only, except http://127.0.0.1 and http://localhost (tests, local dev)
   	Client     *http.Client  // nil means a client with a 5s timeout
   	TTL        time.Duration // 0 means 10m: a fresh cache answers without a request
   	MinRefresh time.Duration // 0 means 1m: at most one fetch per MinRefresh for unknown kids
   	Now        func() time.Time
   }
   var ErrUnknownKey = errors.New("auth: no usable key for kid")
   var ErrJWKSFetch = errors.New("auth: jwks fetch failed")

   func NewJWKS(cfg JWKSConfig) (*JWKS, error)                  // ErrConfig for an empty or non-https URL
   func (j *JWKS) PublicKey(ctx context.Context, kid, alg string) (crypto.PublicKey, error)
   func SupabaseIssuer(supabaseURL string) (string, error)      // trims one trailing "/", adds "/auth/v1"; https or local http
   func SupabaseJWKSURL(supabaseURL string) (string, error)     // issuer + "/.well-known/jwks.json"
   ```
   Rules: (a) cache hit and cache younger than TTL → return; (b) else fetch if the last fetch attempt is older than MinRefresh (one fetch at a time, mutex; concurrent callers wait and reuse the result); (c) after a failed fetch keep the old keys and return a cached key if present, else `ErrJWKSFetch`; (d) response must be 200, body read through `io.LimitReader` 64 KiB (larger → `ErrJWKSFetch`), JSON `{"keys":[...]}`; (e) a key is kept only if `use` is empty or `"sig"`, and: EC with `crv` P-256, 32-byte x and y, valid point, `alg` empty or `ES256`; RSA with n ≥ 2048 bits, e odd and ≥ 3 and < 2^31, `alg` empty or `RS256`; others are skipped silently; (f) the requested alg must match the key type (ES256→EC, RS256→RSA) else `ErrUnknownKey`; (g) errors never contain the response body.
2. `jwks_test.go` (package `auth_test`, no tag), an `httptest.Server` whose handler counts requests and serves a JWKS you build in the test from generated keys (helper `ecJWK(kid, *ecdsa.PublicKey)`, `rsaJWK(kid, *rsa.PublicKey)` using `base64.RawURLEncoding`). Cases:
   - EC kid → `*ecdsa.PublicKey` equal to the generated one; RSA kid → `*rsa.PublicKey`; one request for both (cache).
   - Unknown kid → one refresh request, then `ErrUnknownKey`; a second unknown kid within MinRefresh → no new request.
   - Rotation: the server swaps to a new key set; after `Now` moves past MinRefresh, the new kid resolves with one more request.
   - TTL: `Now` past TTL → a known kid triggers a refetch.
   - Server 500 with a warm cache → cached key returned; 500 with a cold cache → `ErrJWKSFetch`.
   - 70 KiB body → `ErrJWKSFetch`. Invalid JSON → `ErrJWKSFetch`.
   - Skipped keys: RSA 1024 bits; EC with a point not on the curve (flip one byte of x); `use: "enc"`; `kty: "oct"` → each `ErrUnknownKey`.
   - alg mismatch: `PublicKey(ctx, "ec1", "RS256")` → `ErrUnknownKey`.
   - Wiring: `auth.NewVerifier(auth.Config{Issuer, Audience: "authenticated", Keys: jwks})` verifies an ES256 token signed by the served key (golang-jwt in the test).
   - `NewJWKS` rejects `http://example.com/jwks.json` and `""`; `SupabaseJWKSURL("https://abc.supabase.co/")` → `https://abc.supabase.co/auth/v1/.well-known/jwks.json`; `SupabaseIssuer("http://127.0.0.1:54321")` → `http://127.0.0.1:54321/auth/v1`.
3. Run §6.

## 5. Do not touch

`verify.go` (0219), everything outside §3. Rules 4 and 7.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. `cd backend && go test -race ./internal/auth/ 2>&1 | tail -30` → ok (race detector on: the cache is shared)

## 7. Acceptance

- [ ] All cases pass under `-race`; request counts asserted exactly; no new module in go.mod
- [ ] `[verify]` Supabase JWKS path and issuer recorded with the URL

## 8. Stop and ask

Stop if: Supabase documents a different JWKS path or key types than §2; `-race` is unavailable (report, run without); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0220-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/auth/jwks.go` (which keys are trusted).

## Owner steps

None.
