# 0150: Go registries package, IČO check and ARES client

Status: todo
Ticket: GO-10 | Depends on: 0100 | Base commit: 0c9c758 | Branch: task/0150-go-registries-ares | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/internal/registries` with the shared `Result` type, the IČO mod-11 check and the ARES client, behaving exactly like the TypeScript package `packages/registries`. Later briefs (0152 to 0155) add CRPDPH, VIES, ČNB and the cache to the same package.

## 2. Context

- Hard rules: never log or print a response body (rule 4); no float anywhere (nofloat test from 0100 runs on all of `backend/`); no dependency beyond the standard library (`net/http`, `encoding/json`).
- TypeScript source of truth (read-only, do not open anything else): `packages/registries/src/ares.ts`, `ico.ts`, `types.ts`, `packages/registries/test/ares.test.ts`. The behaviour, copied here:
  - `isValidIco(v)`: exactly 8 ASCII digits `0-9`; weights `[8,7,6,5,4,3,2]` on digits 0..6; `r = sum % 11`; `check = r==0 ? 1 : r==1 ? 0 : 11-r`; valid iff `check == digit[7]`. `27082440` and `12345679` are valid; `12345678`, `2708244`, `2708244O`, ` 27082440` are not.
  - `subject(ico)`: invalid IČO -> `not_found` with `fetchedAt`, **no request**. Otherwise `GET {baseUrl}/ekonomicke-subjekty/{ico}` with header `Accept: application/json`, timeout default 5000 ms. HTTP 404 -> `not_found`. Any other non-2xx -> `unavailable/http_error`. Body not JSON, or `ico` or `obchodniJmeno` not a string -> `unavailable/http_error`. Network error -> `unavailable/http_error`; the timeout firing -> `unavailable/timeout`. Success -> `ok` with mapped data and `fetchedAt`.
  - Default base URL: `https://ares.gov.cz/ekonomicke-subjekty-v-be/rest`.
  - Mapping (`mapSubject`): `obchodniJmeno` = trimmed, runs of spaces collapsed to one (`"Alza.cz  a.s."` -> `"Alza.cz a.s."`). `sidlo` string fields (`textovaAdresa, kodStatu, nazevUlice, nazevObce, nazevCastiObce`) and number fields (`cisloDomovni, cisloOrientacni, psc`): a value of the wrong JSON type, or missing, becomes null. `dic, pravniForma, datumVzniku, datumZaniku, financniUrad`: string or null. `czNace2008`: the string elements of the array, else `[]` (never null). `dphAktivni` = `seznamRegistraci.stavZdrojeDph == "AKTIVNI"`, else false.
  - `fetchedAt` format is JS `toISOString()`: `2026-10-25T10:00:00.000Z` (UTC, milliseconds).
- Result shapes (M03 4.3): `ok{data,fetchedAt}`, `not_found{fetchedAt}`, `unavailable{reason, cachedData?, cachedAt?}`. Reasons: `timeout, http_error, crpdph_outage, crpdph_unavailable, vies_unavailable`.
- Go style: a generic struct, exact names below. JSON tags are the TypeScript field names (camelCase) because later parity vectors compare JSON.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/registries/types.go | create | `Result[T]`, reasons, `AresSubject`, `AresAddress`, `Doer` |
| backend/internal/registries/ico.go | create | `IsValidIco` |
| backend/internal/registries/ares.go | create | `AresClient` |
| backend/internal/registries/testdata/ares-27082440.json | create | `cp packages/registries/test/fixtures/ares-27082440.json` |
| backend/internal/registries/ares_test.go | create | ported tests (full text in step 4) |

No other file may change.

## 4. Steps

1. `mkdir -p backend/internal/registries/testdata` and copy the fixture (exact `cp`, then `head -3` it).
2. Create `types.go` (exact):

```go
package registries

import "net/http"

type Status string

const (
	StatusOK          Status = "ok"
	StatusNotFound    Status = "not_found"
	StatusUnavailable Status = "unavailable"
)

type UnavailableReason string

const (
	ReasonTimeout            UnavailableReason = "timeout"
	ReasonHTTPError          UnavailableReason = "http_error"
	ReasonCrpdphOutage       UnavailableReason = "crpdph_outage"
	ReasonCrpdphUnavailable  UnavailableReason = "crpdph_unavailable"
	ReasonViesUnavailable    UnavailableReason = "vies_unavailable"
)

// Result mirrors RegistryResult<T>. Data is set only for StatusOK; FetchedAt for ok and not_found;
// Reason for unavailable; CachedData/CachedAt only when a stale cache entry was attached (0155).
type Result[T any] struct {
	Status     Status            `json:"status"`
	Data       *T                `json:"data,omitempty"`
	FetchedAt  string            `json:"fetchedAt,omitempty"`
	Reason     UnavailableReason `json:"reason,omitempty"`
	CachedData *T                `json:"cachedData,omitempty"`
	CachedAt   string            `json:"cachedAt,omitempty"`
}

// Doer is the part of *http.Client the clients use; tests inject a fake.
type Doer interface {
	Do(*http.Request) (*http.Response, error)
}

type AresAddress struct {
	TextovaAdresa   *string `json:"textovaAdresa"`
	KodStatu        *string `json:"kodStatu"`
	NazevUlice      *string `json:"nazevUlice"`
	CisloDomovni    *int64  `json:"cisloDomovni"`
	CisloOrientacni *int64  `json:"cisloOrientacni"`
	NazevObce       *string `json:"nazevObce"`
	NazevCastiObce  *string `json:"nazevCastiObce"`
	Psc             *int64  `json:"psc"`
}

type AresSubject struct {
	Ico           string      `json:"ico"`
	ObchodniJmeno string      `json:"obchodniJmeno"`
	Sidlo         AresAddress `json:"sidlo"`
	Dic           *string     `json:"dic"`
	PravniForma   *string     `json:"pravniForma"`
	DatumVzniku   *string     `json:"datumVzniku"`
	DatumZaniku   *string     `json:"datumZaniku"`
	FinancniUrad  *string     `json:"financniUrad"`
	CzNace2008    []string    `json:"czNace2008"`
	DphAktivni    bool        `json:"dphAktivni"`
}

// FormatInstant renders t like JS Date.toISOString().
func FormatInstant(t time.Time) string { return t.UTC().Format("2006-01-02T15:04:05.000Z") }
```
(add `"time"` to the imports). Run `cd backend && go build ./internal/registries/ 2>&1 | tail -30` -> no output.
3. Create `ico.go`: `func IsValidIco(v string) bool` as in §2 (loop over bytes; no regexp needed).
4. Create `ares_test.go` first (exact), then `ares.go`:

```go
package registries

import (
	"context"
	"errors"
	"io"
	"net/http"
	"os"
	"reflect"
	"strings"
	"testing"
	"time"
)

type fakeDoer struct {
	calls   []string
	headers []string
	respond func(*http.Request) (*http.Response, error)
}

func (f *fakeDoer) Do(r *http.Request) (*http.Response, error) {
	f.calls = append(f.calls, r.URL.String())
	f.headers = append(f.headers, r.Header.Get("Accept"))
	return f.respond(r)
}

func reply(status int, body string) func(*http.Request) (*http.Response, error) {
	return func(*http.Request) (*http.Response, error) {
		return &http.Response{StatusCode: status, Body: io.NopCloser(strings.NewReader(body)), Header: http.Header{}}, nil
	}
}

func fixedNow() time.Time { return time.Date(2026, 10, 25, 10, 0, 0, 0, time.UTC) }

func fixture(t *testing.T) string {
	t.Helper()
	b, err := os.ReadFile("testdata/ares-27082440.json")
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

func sp(s string) *string { return &s }
func ip(n int64) *int64   { return &n }

func TestIsValidIco(t *testing.T) {
	for in, want := range map[string]bool{"27082440": true, "12345679": true, "12345678": false, "2708244": false, "2708244O": false, " 27082440": false} {
		if got := IsValidIco(in); got != want {
			t.Errorf("IsValidIco(%q) = %v, want %v", in, got, want)
		}
	}
}

func TestAresMapsFoundSubject(t *testing.T) {
	d := &fakeDoer{respond: reply(200, fixture(t))}
	r := NewAresClient(AresOptions{Doer: d, Now: fixedNow}).Subject(context.Background(), "27082440")
	if want := []string{"https://ares.gov.cz/ekonomicke-subjekty-v-be/rest/ekonomicke-subjekty/27082440"}; !reflect.DeepEqual(d.calls, want) {
		t.Fatalf("calls = %v", d.calls)
	}
	if d.headers[0] != "application/json" {
		t.Fatalf("Accept = %q", d.headers[0])
	}
	if r.Status != StatusOK || r.FetchedAt != "2026-10-25T10:00:00.000Z" {
		t.Fatalf("result = %+v", r)
	}
	want := AresSubject{
		Ico: "27082440", ObchodniJmeno: "Alza.cz a.s.",
		Sidlo: AresAddress{
			TextovaAdresa: sp("Jankovcova 1522/53, Holešovice, 17000 Praha 7"), KodStatu: sp("CZ"),
			NazevUlice: sp("Jankovcova"), CisloDomovni: ip(1522), CisloOrientacni: ip(53),
			NazevObce: sp("Praha"), NazevCastiObce: sp("Holešovice"), Psc: ip(17000),
		},
		Dic: sp("CZ27082440"), PravniForma: sp("121"), DatumVzniku: sp("2003-08-26"),
		FinancniUrad: sp("013"), CzNace2008: []string{"532", "26110", "26300"}, DphAktivni: true,
	}
	if !reflect.DeepEqual(*r.Data, want) {
		t.Fatalf("data = %+v", *r.Data)
	}
}

func TestAres404IsNotFound(t *testing.T) {
	d := &fakeDoer{respond: reply(404, `{"kod":"NENALEZENO"}`)}
	r := NewAresClient(AresOptions{Doer: d, Now: fixedNow}).Subject(context.Background(), "12345679")
	if r.Status != StatusNotFound || r.FetchedAt != "2026-10-25T10:00:00.000Z" {
		t.Fatalf("result = %+v", r)
	}
}

func TestAresInvalidIcoMakesNoRequest(t *testing.T) {
	d := &fakeDoer{respond: reply(200, fixture(t))}
	r := NewAresClient(AresOptions{Doer: d, Now: fixedNow}).Subject(context.Background(), "12345678")
	if r.Status != StatusNotFound || len(d.calls) != 0 {
		t.Fatalf("result = %+v calls = %v", r, d.calls)
	}
}

func TestAresFailuresAreHTTPError(t *testing.T) {
	cases := map[string]func(*http.Request) (*http.Response, error){
		"503":      reply(503, "oops"),
		"network":  func(*http.Request) (*http.Response, error) { return nil, errors.New("fetch failed") },
		"bad body": reply(200, `{"foo":1}`),
		"not json": reply(200, "not json"),
	}
	for name, respond := range cases {
		r := NewAresClient(AresOptions{Doer: &fakeDoer{respond: respond}, Now: fixedNow}).Subject(context.Background(), "27082440")
		if r.Status != StatusUnavailable || r.Reason != ReasonHTTPError {
			t.Errorf("%s: result = %+v", name, r)
		}
	}
}

func TestAresSlowAnswerIsTimeout(t *testing.T) {
	slow := func(r *http.Request) (*http.Response, error) { <-r.Context().Done(); return nil, r.Context().Err() }
	c := NewAresClient(AresOptions{Doer: &fakeDoer{respond: slow}, Now: fixedNow, Timeout: 20 * time.Millisecond})
	r := c.Subject(context.Background(), "27082440")
	if r.Status != StatusUnavailable || r.Reason != ReasonTimeout {
		t.Fatalf("result = %+v", r)
	}
}

func TestAresMissingOptionalFields(t *testing.T) {
	d := &fakeDoer{respond: reply(200, `{"ico":"27082440","obchodniJmeno":"X","sidlo":{}}`)}
	r := NewAresClient(AresOptions{Doer: d, Now: fixedNow}).Subject(context.Background(), "27082440")
	if r.Status != StatusOK {
		t.Fatalf("result = %+v", r)
	}
	s := r.Data
	if s.Dic != nil || s.Sidlo.Psc != nil || s.CzNace2008 == nil || len(s.CzNace2008) != 0 || s.DphAktivni {
		t.Fatalf("data = %+v", *s)
	}
}
```

   `ares.go` API (exact): `const AresBaseURL = "https://ares.gov.cz/ekonomicke-subjekty-v-be/rest"`; `type AresOptions struct { Doer Doer; BaseURL string; Timeout time.Duration; Now func() time.Time }` (zero values = defaults: `http.DefaultClient`, `AresBaseURL`, 5 s, `time.Now`); `type AresClient struct{...}`; `func NewAresClient(o AresOptions) *AresClient`; `func (c *AresClient) Subject(ctx context.Context, ico string) Result[AresSubject]`. Decode the body into `map[string]any` using `json.NewDecoder` with `UseNumber()` (so no float is ever created), then map by hand as in §2; read a number with `json.Number.Int64()` and treat a non-integer as null. The function never returns an error and never logs. Close the response body. Distinguish timeout from other errors with `errors.Is(ctx.Err(), context.DeadlineExceeded)` on the derived timeout context. Implement until the tests pass; do not edit the test file.
5. Run §6.

## 5. Do not touch

`packages/`, `apps/`, the nofloat test, `go.mod` (no new dependency). Hard rules 1, 4.

## 6. Commands

- `cd backend && go test ./internal/registries/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> all ok (nofloat included)

## 7. Acceptance

- [ ] All 7 test functions pass, no skips
- [ ] `grep -rn "float" backend/internal/registries | head` prints nothing
- [ ] `go.mod` unchanged

## 8. Stop and ask

Stop, and write the report, if: an excerpt in §2 contradicts the TypeScript file; a test fails twice; `go.mod` would change; you reach 25 tool calls or about 50k tokens.

## 9. Report

`docs/tasks/0150-report.md`, 600 tokens at most, as in 0100. List any behaviour where Go could not match TypeScript exactly (for example a fractional `psc`).

## Risk list

`backend/internal/registries/ares.go` (registry data feeds the partner record and the tax-document status).

## Owner steps

None.
