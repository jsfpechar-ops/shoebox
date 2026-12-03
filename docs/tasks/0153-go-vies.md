# 0153: Go VIES client (EU VAT number check, REST)

Status: todo
Ticket: GO-13 | Depends on: 0150 | Base commit: 0c9c758 | Branch: task/0153-go-vies | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add the VIES client to `backend/internal/registries`: POST `check-vat-number` with our own VAT ID as requester (to get the `requestIdentifier` proof), mapped to `Result[ViesResult]`, tested only with recorded answers. No TypeScript implementation exists; the interface is in `packages/registries/src/types.ts` and the behaviour below.

## 2. Context

- Rules: no network in tests, never log a body or a VAT number, no float, stdlib only.
- TypeScript interface (copy): `check(countryCode, vatNumber, requester: {countryCode, vatNumber}) -> RegistryResult<ViesResult>`; `ViesResult = { countryCode, vatNumber, valid: boolean, requestDate: string, requestIdentifier: string|null, name: string|null, address: string|null }`. "An invalid number is `ok` with `valid: false`, not `not_found`."
- Endpoint (research section 3, `[O]`): `POST https://ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number`, JSON body `{"countryCode":"DE","vatNumber":"123456789","requesterMemberStateCode":"CZ","requesterNumber":"12345679"}` (country code `EL` for Greece; `vatNumber` without the country prefix; requester number without prefix). Header `Content-Type: application/json`, `Accept: application/json`. URL is an option.
- Success body: `{"countryCode","vatNumber","requestDate","valid","requestIdentifier","name","address"}`. `name` and `address` may be null, empty or `"---"` (member state does not disclose): all three become nil. Empty `requestIdentifier` -> nil.
- Errors come back mostly as **HTTP 200 with an error list** (`[verify]` the exact key: research says `errors[].code`; the live API has also been seen with `errorWrappers[].error` and a top-level `userError`). Be tolerant: collect codes from `errors[].code`, `errorWrappers[].error` and `userError`. Mapping:
  - `MS_UNAVAILABLE, SERVICE_UNAVAILABLE, TIMEOUT, GLOBAL_MAX_CONCURRENT_REQ, GLOBAL_MAX_CONCURRENT_REQ_TIME, MS_MAX_CONCURRENT_REQ, MS_MAX_CONCURRENT_REQ_TIME, IP_BLOCKED` -> `unavailable/vies_unavailable`
  - `INVALID_INPUT` and `VAT_BLOCKED` -> `ok`, `valid:false`, `requestDate` = now (the check was answered), name/address/requestIdentifier nil
  - `INVALID_REQUESTER_INFO` and any unknown code -> `unavailable/http_error` (our configuration or an unknown state; never "invalid")
  - HTTP non-2xx (a malformed request gives HTTP 500 `VOW-ERR-1`), network error, unparsable JSON -> `unavailable/http_error`; timeout -> `unavailable/timeout`.
- Input check: `countryCode` matches `^[A-Z]{2}$` after upper-casing, `vatNumber` matches `^[0-9A-Za-z+*.]{2,12}$` after removing spaces, both requester parts non-empty; otherwise return `ErrViesInput` and make no request. A leading country prefix in `vatNumber` is NOT stripped (caller's job); `CZ` prefix in a `vatNumber` where `countryCode=="CZ"` is rejected with `ErrViesInput` (a letter pair followed by digits where the first two letters equal the country).
- Decode with `json.Decoder.UseNumber()`; there is no number you need.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/registries/vies.go | create | types, client |
| backend/internal/registries/vies_test.go | create | tests (step 2) |
| backend/internal/registries/testdata/vies-valid.json, vies-invalid.json, vies-ms-unavailable.json, vies-error-wrappers.json | create | recorded-style answers (step 1) |

## 4. Steps

1. Create the four fixtures (exact content):
   - `vies-valid.json`: `{"countryCode":"DE","vatNumber":"123456789","requestDate":"2026-10-25T10:01:02.123Z","valid":true,"requestIdentifier":"WAPIAAAAZ1x9y2Qw","name":"SYNTHETIC GMBH","address":"MUSTERSTR. 1\n10115 BERLIN"}`
   - `vies-invalid.json`: `{"countryCode":"DE","vatNumber":"000000000","requestDate":"2026-10-25T10:01:02.123Z","valid":false,"requestIdentifier":"","name":"---","address":"---"}`
   - `vies-ms-unavailable.json`: `{"errors":[{"code":"MS_UNAVAILABLE","message":"Member state service unavailable"}]}`
   - `vies-error-wrappers.json`: `{"actionSucceed":false,"errorWrappers":[{"error":"GLOBAL_MAX_CONCURRENT_REQ","message":"busy"}]}`
2. Create `vies_test.go` (exact; reuse `fakeDoer`, `reply`, `fixedNow` from `ares_test.go`):

```go
package registries

import (
	"context"
	"errors"
	"io"
	"net/http"
	"os"
	"strings"
	"testing"
	"time"
)

func viesFile(t *testing.T, name string) string {
	t.Helper()
	b, err := os.ReadFile("testdata/" + name)
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

var czRequester = ViesRequester{CountryCode: "CZ", VatNumber: "12345679"}

func newVies(respond func(*http.Request) (*http.Response, error)) (*ViesClient, *fakeDoer) {
	d := &fakeDoer{respond: respond}
	return NewViesClient(ViesOptions{Doer: d, Now: fixedNow}), d
}

func TestViesValid(t *testing.T) {
	var sent string
	c, d := newVies(func(r *http.Request) (*http.Response, error) {
		b, _ := io.ReadAll(r.Body)
		sent = string(b)
		return reply(200, viesFile(t, "vies-valid.json"))(r)
	})
	r, err := c.Check(context.Background(), "de", "123456789", czRequester)
	if err != nil || r.Status != StatusOK || r.FetchedAt != "2026-10-25T10:00:00.000Z" {
		t.Fatalf("r = %+v err = %v", r, err)
	}
	g := r.Data
	if !g.Valid || g.CountryCode != "DE" || g.VatNumber != "123456789" || g.RequestDate != "2026-10-25T10:01:02.123Z" ||
		g.RequestIdentifier == nil || *g.RequestIdentifier != "WAPIAAAAZ1x9y2Qw" || *g.Name != "SYNTHETIC GMBH" || *g.Address != "MUSTERSTR. 1\n10115 BERLIN" {
		t.Fatalf("data = %+v", g)
	}
	for _, want := range []string{`"countryCode":"DE"`, `"vatNumber":"123456789"`, `"requesterMemberStateCode":"CZ"`, `"requesterNumber":"12345679"`} {
		if !strings.Contains(sent, want) {
			t.Errorf("request body lacks %s: %s", want, sent)
		}
	}
	if d.calls[0] != "https://ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number" {
		t.Fatalf("url = %s", d.calls[0])
	}
}

func TestViesInvalidIsOkWithValidFalse(t *testing.T) {
	c, _ := newVies(reply(200, viesFile(t, "vies-invalid.json")))
	r, _ := c.Check(context.Background(), "DE", "000000000", czRequester)
	if r.Status != StatusOK || r.Data.Valid || r.Data.Name != nil || r.Data.Address != nil || r.Data.RequestIdentifier != nil {
		t.Fatalf("r = %+v", r)
	}
}

func TestViesInvalidInputCodeIsOkInvalid(t *testing.T) {
	c, _ := newVies(reply(200, `{"errors":[{"code":"INVALID_INPUT"}]}`))
	r, _ := c.Check(context.Background(), "DE", "1234", czRequester)
	if r.Status != StatusOK || r.Data.Valid || r.Data.RequestDate != "2026-10-25T10:00:00.000Z" {
		t.Fatalf("r = %+v", r)
	}
}

func TestViesUnavailableCodes(t *testing.T) {
	for _, body := range []string{viesFile(t, "vies-ms-unavailable.json"), viesFile(t, "vies-error-wrappers.json"), `{"userError":"TIMEOUT"}`, `{"errors":[{"code":"IP_BLOCKED"}]}`} {
		c, _ := newVies(reply(200, body))
		r, err := c.Check(context.Background(), "DE", "123456789", czRequester)
		if err != nil || r.Status != StatusUnavailable || r.Reason != ReasonViesUnavailable {
			t.Errorf("%s: r = %+v err = %v", body, r, err)
		}
	}
}

func TestViesOtherFailuresAreHTTPError(t *testing.T) {
	cases := map[string]func(*http.Request) (*http.Response, error){
		"500":       reply(500, `{"code":"VOW-ERR-1"}`),
		"not json":  reply(200, "x"),
		"requester": reply(200, `{"errors":[{"code":"INVALID_REQUESTER_INFO"}]}`),
		"unknown":   reply(200, `{"errors":[{"code":"WHAT"}]}`),
		"network":   func(*http.Request) (*http.Response, error) { return nil, errors.New("boom") },
	}
	for name, respond := range cases {
		c, _ := newVies(respond)
		r, _ := c.Check(context.Background(), "DE", "123456789", czRequester)
		if r.Status != StatusUnavailable || r.Reason != ReasonHTTPError {
			t.Errorf("%s: r = %+v", name, r)
		}
	}
}

func TestViesTimeout(t *testing.T) {
	slow := func(r *http.Request) (*http.Response, error) { <-r.Context().Done(); return nil, r.Context().Err() }
	c := NewViesClient(ViesOptions{Doer: &fakeDoer{respond: slow}, Now: fixedNow, Timeout: 20 * time.Millisecond})
	if r, _ := c.Check(context.Background(), "DE", "123456789", czRequester); r.Reason != ReasonTimeout {
		t.Fatalf("r = %+v", r)
	}
}

func TestViesRejectsBadInputWithoutRequest(t *testing.T) {
	c, d := newVies(reply(200, viesFile(t, "vies-valid.json")))
	bad := []struct{ cc, vn string; rq ViesRequester }{
		{"D", "123456789", czRequester}, {"DE", "1", czRequester}, {"DE", "12 34$", czRequester},
		{"CZ", "CZ12345679", czRequester}, {"DE", "123456789", ViesRequester{}},
	}
	for i, b := range bad {
		if _, err := c.Check(context.Background(), b.cc, b.vn, b.rq); !errors.Is(err, ErrViesInput) {
			t.Errorf("case %d: err = %v", i, err)
		}
	}
	if len(d.calls) != 0 {
		t.Fatalf("calls = %v", d.calls)
	}
}
```
3. Create `vies.go`. API (exact): `const ViesURL = "https://ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number"`; `var ErrViesInput = errors.New("vies: invalid country code, VAT number or requester")`; `type ViesRequester struct{ CountryCode, VatNumber string }` (JSON tags `countryCode`, `vatNumber`); `type ViesResult struct { CountryCode string \`json:"countryCode"\`; VatNumber string \`json:"vatNumber"\`; Valid bool \`json:"valid"\`; RequestDate string \`json:"requestDate"\`; RequestIdentifier, Name, Address *string (tags requestIdentifier, name, address) }`; `type ViesOptions struct { Doer Doer; URL string; Timeout time.Duration; Now func() time.Time }`; `NewViesClient(ViesOptions) *ViesClient`; `(*ViesClient) Check(ctx, countryCode, vatNumber string, requester ViesRequester) (Result[ViesResult], error)`. `RequestDate` in the invalid-input case is `FormatInstant(now())`. Implement until the tests pass; do not edit the test file.
4. Run §6.

## 5. Do not touch

`ares.go`, `crpdph.go`, `packages/`. No dependency. Hard rules 1, 4, 9.

## 6. Commands

- `cd backend && go test ./internal/registries/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] All 7 new tests pass, none skipped
- [ ] `grep -rn "log\.\|fmt.Print" backend/internal/registries/vies.go | head` prints nothing
- [ ] `[verify]` finding on the error key (`errors[].code` vs `errorWrappers[].error`): write what the code accepts; no network check is required

## 8. Stop and ask

Stop if: the TypeScript `ViesResult` differs from §2; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0153-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/registries/vies.go` (the result is legal proof of the check for intra-EU supplies and reverse charge).

## Owner steps

None. (To get live-recorded fixtures later: the owner supplies his own VAT ID as requester through env, not in git.)
