# 0219: Verify Supabase access tokens in Go

Status: todo
Ticket: GO-API-04 | Depends on: 0201 | Base commit: 0c9c758 | Branch: task/0219-api-jwt-verifier | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation: JWT verification) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

A Go verifier that accepts a Supabase access token only when its signature, algorithm, issuer, audience, lifetime, subject and role are right, and returns the user id that `WithUser` then trusts. Everything the API does for a user starts here.

## 2. Context

- **Precondition (rule 7, new dependency):** `grep -n "golang-jwt" docs/context/decisions.md` must print an owner line. If not, STOP (owner step 1).
- Dependency: `github.com/golang-jwt/jwt/v5` (`go get github.com/golang-jwt/jwt/v5@latest`, pin, report the version). Use only `jwt.NewParser` with `jwt.WithValidMethods`, `jwt.WithIssuer`, `jwt.WithAudience`, `jwt.WithExpirationRequired`, `jwt.WithIssuedAt`, `jwt.WithLeeway`, `jwt.WithTimeFunc`. `[verify]` these option names in the v5 docs on pkg.go.dev and record the URL.
- Supabase access tokens `[verify]` on supabase.com/docs (Auth → JWTs and JWT signing keys; record URLs): issuer `<SUPABASE_URL>/auth/v1`; `aud` `"authenticated"`; claims `sub` (user UUID), `role` (`authenticated` for a signed-in user), `aal`, `session_id`, `is_anonymous`; new projects sign with asymmetric keys (ES256 default, RS256 possible) published as JWKS at `<SUPABASE_URL>/auth/v1/.well-known/jwks.json` (0220); legacy projects and the local CLI sign HS256 with the JWT secret.
- Shoebox signs users in by passkey or e-mail only (ADR-012): an anonymous Supabase user (`is_anonymous: true`) is rejected.
- Alg confusion: the method decides the key type. ES256 → `*ecdsa.PublicKey` on P-256 from the key source by `kid`; RS256 → `*rsa.PublicKey` of ≥ 2048 bits by `kid`; HS256 → the configured secret, and only when one is configured. Anything else (`none`, `HS384`, `PS256`, …) is rejected by `WithValidMethods`.
- Errors carry a fixed reason code, never the token or a claim value (rule 4).
- `db.IsUUID` (0201) is the one UUID check.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/go.mod, backend/go.sum | edit | golang-jwt/jwt/v5 |
| backend/internal/auth/verify.go | create | Principal, KeySource, Config, Verifier |
| backend/internal/auth/verify_test.go | create | full text below |

No other file may change.

## 4. Steps

1. Precondition grep; `go get`.
2. `verify.go`, exactly these names:
   ```go
   package auth

   type Principal struct {
   	UserID    string // verified sub, a UUID
   	SessionID string
   	AAL       string // "aal1" or "aal2"; MFA rules come later (ADR-012)
   }
   // KeySource returns the public key for kid; alg is "ES256" or "RS256".
   type KeySource interface {
   	PublicKey(ctx context.Context, kid, alg string) (crypto.PublicKey, error)
   }
   type Config struct {
   	Issuer      string        // required, e.g. https://<ref>.supabase.co/auth/v1
   	Audience    string        // required, "authenticated"
   	Keys        KeySource     // ES256/RS256; may be nil when HS256Secret is set
   	HS256Secret []byte        // optional legacy/local secret; at least 32 bytes when set
   	Leeway      time.Duration // 0 means 30s
   	Now         func() time.Time
   }
   var ErrInvalidToken = errors.New("auth: invalid token")
   var ErrConfig = errors.New("auth: invalid verifier config")
   const MaxTokenBytes = 8192

   func NewVerifier(cfg Config) (*Verifier, error)
   // Verify returns the principal, or an error wrapping ErrInvalidToken with a reason code.
   func (v *Verifier) Verify(ctx context.Context, raw string) (Principal, error)
   ```
   Reason codes (`fmt.Errorf("%w: %s", ErrInvalidToken, code)`): `too_long`, `malformed`, `alg`, `kid`, `key`, `signature`, `expired`, `not_yet_valid`, `issuer`, `audience`, `sub`, `role`, `anonymous`. Order: length check; then read the header only to classify (`jwt.NewParser().ParseUnverified`, decode failure → `malformed`; `alg` not in the allowed set → `alg`), because golang-jwt reports a disallowed method as a signature error; then the verifying parse. The keyfunc returns unexported sentinels `errKid` (missing/unknown kid) and `errKey` (wrong key type, curve or RSA size); golang-jwt v5 joins keyfunc errors, so map them first with `errors.Is`. Then map golang-jwt errors with `errors.Is` (`jwt.ErrTokenExpired` → expired, `jwt.ErrTokenNotValidYet`/`jwt.ErrTokenUsedBeforeIssued` → not_yet_valid, `jwt.ErrTokenInvalidIssuer` → issuer, `jwt.ErrTokenInvalidAudience` → audience, `jwt.ErrTokenRequiredClaimMissing` → expired when exp is missing, `jwt.ErrTokenSignatureInvalid` → signature, else malformed).
3. Create `verify_test.go`, implement until it passes, do not edit it:
   ```go
   package auth_test

   import (
   	"context"
   	"crypto"
   	"crypto/ecdsa"
   	"crypto/elliptic"
   	"crypto/rand"
   	"crypto/rsa"
   	"crypto/x509"
   	"encoding/pem"
   	"errors"
   	"strings"
   	"testing"
   	"time"

   	"github.com/golang-jwt/jwt/v5"
   	"github.com/jsfpechar-ops/shoebox/backend/internal/auth"
   )

   const (
   	iss  = "https://example.supabase.co/auth/v1"
   	sub  = "aaaaaaaa-0000-4000-8000-0000000a0001"
   	sess = "11111111-0000-4000-8000-000000000001"
   )

   var now = time.Date(2026, 12, 3, 12, 0, 0, 0, time.UTC)

   type staticKeys map[string]crypto.PublicKey

   func (s staticKeys) PublicKey(_ context.Context, kid, _ string) (crypto.PublicKey, error) {
   	k, ok := s[kid]
   	if !ok {
   		return nil, errors.New("unknown kid")
   	}
   	return k, nil
   }

   type fixture struct {
   	ec     *ecdsa.PrivateKey
   	ec384  *ecdsa.PrivateKey
   	rsa    *rsa.PrivateKey
   	secret []byte
   	v      *auth.Verifier
   }

   func newFixture(t *testing.T, withSecret bool) *fixture {
   	t.Helper()
   	ec, _ := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
   	ec384, _ := ecdsa.GenerateKey(elliptic.P384(), rand.Reader)
   	rk, _ := rsa.GenerateKey(rand.Reader, 2048)
   	f := &fixture{ec: ec, ec384: ec384, rsa: rk, secret: []byte(strings.Repeat("s", 32))}
   	cfg := auth.Config{
   		Issuer:   iss,
   		Audience: "authenticated",
   		Keys:     staticKeys{"ec1": &ec.PublicKey, "rsa1": &rk.PublicKey, "ec384": &ec384.PublicKey},
   		Now:      func() time.Time { return now },
   	}
   	if withSecret {
   		cfg.HS256Secret = f.secret
   	}
   	v, err := auth.NewVerifier(cfg)
   	if err != nil {
   		t.Fatal(err)
   	}
   	f.v = v
   	return f
   }

   func claims(mut func(jwt.MapClaims)) jwt.MapClaims {
   	c := jwt.MapClaims{
   		"iss": iss, "aud": "authenticated", "sub": sub, "role": "authenticated",
   		"aal": "aal1", "session_id": sess, "is_anonymous": false,
   		"iat": now.Add(-time.Minute).Unix(), "exp": now.Add(time.Hour).Unix(),
   	}
   	if mut != nil {
   		mut(c)
   	}
   	return c
   }

   func sign(t *testing.T, m jwt.SigningMethod, kid string, key any, c jwt.MapClaims) string {
   	t.Helper()
   	tok := jwt.NewWithClaims(m, c)
   	if kid != "" {
   		tok.Header["kid"] = kid
   	}
   	s, err := tok.SignedString(key)
   	if err != nil {
   		t.Fatal(err)
   	}
   	return s
   }

   func wantInvalid(t *testing.T, v *auth.Verifier, raw, reason string) {
   	t.Helper()
   	_, err := v.Verify(context.Background(), raw)
   	if !errors.Is(err, auth.ErrInvalidToken) {
   		t.Fatalf("want ErrInvalidToken (%s), got %v", reason, err)
   	}
   	if !strings.HasSuffix(err.Error(), ": "+reason) {
   		t.Fatalf("want reason %q, got %q", reason, err.Error())
   	}
   	if strings.Contains(err.Error(), raw) || strings.Contains(err.Error(), sub) {
   		t.Fatal("error leaks the token or the subject")
   	}
   }

   func TestValidTokens(t *testing.T) {
   	f := newFixture(t, true)
   	for name, raw := range map[string]string{
   		"ES256": sign(t, jwt.SigningMethodES256, "ec1", f.ec, claims(nil)),
   		"RS256": sign(t, jwt.SigningMethodRS256, "rsa1", f.rsa, claims(nil)),
   		"HS256": sign(t, jwt.SigningMethodHS256, "", f.secret, claims(nil)),
   		"aud array": sign(t, jwt.SigningMethodES256, "ec1", f.ec, claims(func(c jwt.MapClaims) {
   			c["aud"] = []string{"other", "authenticated"}
   		})),
   		"inside leeway": sign(t, jwt.SigningMethodES256, "ec1", f.ec, claims(func(c jwt.MapClaims) {
   			c["exp"] = now.Add(-10 * time.Second).Unix()
   		})),
   	} {
   		p, err := f.v.Verify(context.Background(), raw)
   		if err != nil {
   			t.Fatalf("%s: %v", name, err)
   		}
   		if p != (auth.Principal{UserID: sub, SessionID: sess, AAL: "aal1"}) {
   			t.Fatalf("%s: principal %+v", name, p)
   		}
   	}
   }

   func TestRejectedTokens(t *testing.T) {
   	f := newFixture(t, true)
   	es := func(mut func(jwt.MapClaims)) string { return sign(t, jwt.SigningMethodES256, "ec1", f.ec, claims(mut)) }
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["exp"] = now.Add(-31 * time.Second).Unix() }), "expired")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { delete(c, "exp") }), "expired")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["iat"] = now.Add(time.Hour).Unix() }), "not_yet_valid")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["iss"] = "https://evil.example/auth/v1" }), "issuer")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["aud"] = "anon" }), "audience")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["sub"] = "not-a-uuid" }), "sub")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["role"] = "anon" }), "role")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["role"] = "service_role" }), "role")
   	wantInvalid(t, f.v, es(func(c jwt.MapClaims) { c["is_anonymous"] = true }), "anonymous")
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodES256, "nope", f.ec, claims(nil)), "kid")
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodES256, "", f.ec, claims(nil)), "kid")
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodES384, "ec384", f.ec384, claims(nil)), "alg")
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodES256, "ec384", f.ec, claims(nil)), "key")
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodRS256, "ec1", f.rsa, claims(nil)), "key")
   	other, _ := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodES256, "ec1", other, claims(nil)), "signature")

   	none := sign(t, jwt.SigningMethodNone, "", jwt.UnsafeAllowNoneSignatureType, claims(nil))
   	wantInvalid(t, f.v, none, "alg")

   	good := es(nil)
   	parts := strings.Split(good, ".")
   	tampered := parts[0] + "." + parts[1] + "x." + parts[2]
   	wantInvalid(t, f.v, tampered, "malformed")
   	wantInvalid(t, f.v, "abc", "malformed")
   	wantInvalid(t, f.v, strings.Repeat("a", auth.MaxTokenBytes+1), "too_long")
   }

   func TestHS256OnlyWithASecret(t *testing.T) {
   	f := newFixture(t, false)
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodHS256, "", f.secret, claims(nil)), "alg")
   }

   func TestAlgConfusionWithThePublicKeyAsSecret(t *testing.T) {
   	f := newFixture(t, true)
   	der, _ := x509.MarshalPKIXPublicKey(&f.rsa.PublicKey)
   	pemKey := pem.EncodeToMemory(&pem.Block{Type: "PUBLIC KEY", Bytes: der})
   	wantInvalid(t, f.v, sign(t, jwt.SigningMethodHS256, "rsa1", pemKey, claims(nil)), "signature")
   }

   func TestNewVerifierConfig(t *testing.T) {
   	for name, cfg := range map[string]auth.Config{
   		"no issuer":    {Audience: "authenticated", HS256Secret: []byte(strings.Repeat("s", 32))},
   		"no audience":  {Issuer: iss, HS256Secret: []byte(strings.Repeat("s", 32))},
   		"no keys":      {Issuer: iss, Audience: "authenticated"},
   		"short secret": {Issuer: iss, Audience: "authenticated", HS256Secret: []byte("short")},
   	} {
   		if _, err := auth.NewVerifier(cfg); !errors.Is(err, auth.ErrConfig) {
   			t.Fatalf("%s: want ErrConfig, got %v", name, err)
   		}
   	}
   }
   ```
   Note: the tampered token has a payload of invalid base64 length, so it must be `malformed`. If golang-jwt classifies it otherwise, do not change the test: STOP and report the error it returns.
4. Run §6.

## 5. Do not touch

Everything outside §3. Rules 4 and 7 (exactly one new module).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30` → no output
2. `cd backend && go test ./internal/auth/ ./internal/dbimports/ ./internal/nofloat/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All tests pass; go.mod gains only golang-jwt/jwt/v5 (version in the report)
- [ ] `[verify]` findings: Supabase claims and signing algorithms, golang-jwt option names, with URLs

## 8. Stop and ask

Stop if: the precondition grep is empty; Supabase docs contradict §2 (issuer, aud, role or algorithms); a test seems wrong; 25 tool calls.

## 9. Report

`docs/tasks/0219-report.md` (600 tokens max), as in 0200, plus the `[verify]` findings. Set `Status: review`.

## Risk list

`backend/internal/auth/verify.go` (authentication).

## Owner steps

1. Before the brief starts: tell the orchestrator "approve golang-jwt" so it adds to `docs/context/decisions.md`: `- 2026-12-xx [deps] Go: github.com/golang-jwt/jwt/v5 for Supabase access-token verification (brief 0219); JWKS fetching stays stdlib (0220). (owner)`.
