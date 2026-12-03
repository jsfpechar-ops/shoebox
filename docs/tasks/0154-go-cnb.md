# 0154: Go ČNB daily fixing client

Status: todo
Ticket: GO-14 | Depends on: 0150 | Base commit: 0c9c758 | Branch: task/0154-go-cnb | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add the ČNB daily exchange-rate client to `backend/internal/registries`. The rate stays a decimal **string** from the JSON text to the caller: no float is ever created (hard rule 1; a rate is money-adjacent).

## 2. Context

- Interface (copy from `packages/registries/src/types.ts`): `daily(date YYYY-MM-DD) -> RegistryResult<CnbDailyRates>`; `CnbDailyRates = { validFor: string, order: number, rates: CnbRate[] }`; `CnbRate = { currencyCode: string, amount: number /* unit count: 1, or 100 for JPY/HUF */, rate: string /* CZK per `amount` units, decimal string with a dot, e.g. "24.335" */ }`. "No fixing recorded for that date -> `not_found`."
- Endpoint (research section 4.2, `[O]`): `GET https://api.cnb.cz/cnbapi/exrates/daily?date=YYYY-MM-DD&lang=EN`, no auth. Body: `{"rates":[{"validFor":"2026-10-16","order":200,"country":"Australia","currency":"dollar","amount":1,"currencyCode":"AUD","rate":15.045}, ...]}`. `rate` is a JSON **number**: read it with `json.Decoder.UseNumber()` and keep `Number.String()`; reject (the whole answer -> `unavailable/http_error`) a rate whose text contains `e` or `E`, is not `^[0-9]+(\.[0-9]+)?$`, or is not positive. `amount` must be a positive integer.
- `validFor` and `order` come from the first rate row (all rows share them); `order` is an integer.
- Not found: HTTP 404, or HTTP 400 (the API answers 400 for a date it has no data for, `[verify]`), or a 200 with an empty `rates` array -> `not_found` with `fetchedAt`. Other non-2xx, network error, invalid JSON, a row without `currencyCode` -> `unavailable/http_error`; timeout (default 5000 ms) -> `unavailable/timeout`.
- Weekend/holiday: the API returns the fixing in force and a `validFor` that differs from the requested date; pass it through unchanged (the date logic for VAT is the caller's, M05).
- Input check: `date` must be a real calendar date `YYYY-MM-DD` (`time.Parse("2006-01-02", d)` and `Format` round-trips to the same text), else return `ErrCnbInput`, no request.
- Pagination: none. Each row is `{CurrencyCode, Amount, Rate}`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/registries/cnb.go | create | types and client |
| backend/internal/registries/cnb_test.go | create | tests (step 2) |
| backend/internal/registries/testdata/cnb-daily-2026-10-16.json | create | answer in the API shape (step 1) |

## 4. Steps

1. Create the fixture (exact; synthetic numbers):
   `{"rates":[{"validFor":"2026-10-16","order":200,"country":"Australia","currency":"dollar","amount":1,"currencyCode":"AUD","rate":15.045},{"validFor":"2026-10-16","order":200,"country":"EMU","currency":"euro","amount":1,"currencyCode":"EUR","rate":24.335},{"validFor":"2026-10-16","order":200,"country":"Japan","currency":"yen","amount":100,"currencyCode":"JPY","rate":16.512}]}`
2. Create `cnb_test.go` (exact; reuse `fakeDoer`, `reply`, `fixedNow` from `ares_test.go`):

```go
package registries

import (
	"context"
	"errors"
	"net/http"
	"os"
	"reflect"
	"testing"
	"time"
)

func cnbFixture(t *testing.T) string {
	t.Helper()
	b, err := os.ReadFile("testdata/cnb-daily-2026-10-16.json")
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

func newCnb(respond func(*http.Request) (*http.Response, error)) (*CnbClient, *fakeDoer) {
	d := &fakeDoer{respond: respond}
	return NewCnbClient(CnbOptions{Doer: d, Now: fixedNow}), d
}

func TestCnbDaily(t *testing.T) {
	c, d := newCnb(reply(200, cnbFixture(t)))
	r, err := c.Daily(context.Background(), "2026-10-16")
	if err != nil || r.Status != StatusOK || r.FetchedAt != "2026-10-25T10:00:00.000Z" {
		t.Fatalf("r = %+v err = %v", r, err)
	}
	want := CnbDailyRates{ValidFor: "2026-10-16", Order: 200, Rates: []CnbRate{
		{CurrencyCode: "AUD", Amount: 1, Rate: "15.045"},
		{CurrencyCode: "EUR", Amount: 1, Rate: "24.335"},
		{CurrencyCode: "JPY", Amount: 100, Rate: "16.512"},
	}}
	if !reflect.DeepEqual(*r.Data, want) {
		t.Fatalf("data = %+v", *r.Data)
	}
	if d.calls[0] != "https://api.cnb.cz/cnbapi/exrates/daily?date=2026-10-16&lang=EN" {
		t.Fatalf("url = %s", d.calls[0])
	}
}

func TestCnbKeepsTrailingZeroText(t *testing.T) {
	c, _ := newCnb(reply(200, `{"rates":[{"validFor":"2026-10-16","order":1,"amount":1,"currencyCode":"EUR","rate":24.300}]}`))
	r, _ := c.Daily(context.Background(), "2026-10-16")
	if r.Status != StatusOK || r.Data.Rates[0].Rate != "24.300" {
		t.Fatalf("r = %+v", r)
	}
}

func TestCnbNotFound(t *testing.T) {
	for name, respond := range map[string]func(*http.Request) (*http.Response, error){
		"404": reply(404, ""), "400": reply(400, ""), "empty": reply(200, `{"rates":[]}`),
	} {
		c, _ := newCnb(respond)
		r, _ := c.Daily(context.Background(), "2026-10-16")
		if r.Status != StatusNotFound || r.FetchedAt != "2026-10-25T10:00:00.000Z" {
			t.Errorf("%s: r = %+v", name, r)
		}
	}
}

func TestCnbFailures(t *testing.T) {
	cases := map[string]func(*http.Request) (*http.Response, error){
		"503":        reply(503, "x"),
		"not json":   reply(200, "x"),
		"exponent":   reply(200, `{"rates":[{"validFor":"2026-10-16","order":1,"amount":1,"currencyCode":"EUR","rate":2.4e1}]}`),
		"zero rate":  reply(200, `{"rates":[{"validFor":"2026-10-16","order":1,"amount":1,"currencyCode":"EUR","rate":0}]}`),
		"no code":    reply(200, `{"rates":[{"validFor":"2026-10-16","order":1,"amount":1,"rate":1.5}]}`),
		"bad amount": reply(200, `{"rates":[{"validFor":"2026-10-16","order":1,"amount":0,"currencyCode":"EUR","rate":1.5}]}`),
		"network":    func(*http.Request) (*http.Response, error) { return nil, errors.New("boom") },
	}
	for name, respond := range cases {
		c, _ := newCnb(respond)
		r, _ := c.Daily(context.Background(), "2026-10-16")
		if r.Status != StatusUnavailable || r.Reason != ReasonHTTPError {
			t.Errorf("%s: r = %+v", name, r)
		}
	}
}

func TestCnbTimeout(t *testing.T) {
	slow := func(r *http.Request) (*http.Response, error) { <-r.Context().Done(); return nil, r.Context().Err() }
	c := NewCnbClient(CnbOptions{Doer: &fakeDoer{respond: slow}, Now: fixedNow, Timeout: 20 * time.Millisecond})
	if r, _ := c.Daily(context.Background(), "2026-10-16"); r.Reason != ReasonTimeout {
		t.Fatalf("r = %+v", r)
	}
}

func TestCnbRejectsBadDate(t *testing.T) {
	c, d := newCnb(reply(200, cnbFixture(t)))
	for _, in := range []string{"", "2026-13-01", "2026-02-30", "16.10.2026", "2026-1-5"} {
		if _, err := c.Daily(context.Background(), in); !errors.Is(err, ErrCnbInput) {
			t.Errorf("%q: err = %v", in, err)
		}
	}
	if len(d.calls) != 0 {
		t.Fatalf("calls = %v", d.calls)
	}
}
```
3. Create `cnb.go`. API (exact): `const CnbBaseURL = "https://api.cnb.cz/cnbapi"`; `var ErrCnbInput = errors.New("cnb: date must be a real YYYY-MM-DD date")`; `type CnbRate struct { CurrencyCode string \`json:"currencyCode"\`; Amount int \`json:"amount"\`; Rate string \`json:"rate"\` }`; `type CnbDailyRates struct { ValidFor string \`json:"validFor"\`; Order int \`json:"order"\`; Rates []CnbRate \`json:"rates"\` }`; `type CnbOptions struct { Doer Doer; BaseURL string; Timeout time.Duration; Now func() time.Time }`; `NewCnbClient(CnbOptions) *CnbClient`; `(*CnbClient) Daily(ctx, date string) (Result[CnbDailyRates], error)`. Implement until the tests pass; do not edit the test file. No `float` anywhere (nofloat test).
4. Run §6.

## 5. Do not touch

Other registries files, `packages/`. No dependency. Hard rule 1.

## 6. Commands

- `cd backend && go test ./internal/registries/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok (nofloat included)

## 7. Acceptance

- [ ] 6 new tests pass, none skipped; `rate` text `24.300` survives unchanged
- [ ] `grep -rn "float\|ParseFloat" backend/internal/registries | head` prints nothing

## 8. Stop and ask

Stop if: you think a rate must be parsed to a number; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0154-report.md`, 600 tokens at most, as in 0100. Say whether the API 400-for-unknown-date assumption is `[verify]`-ed (it is not required; say "not verified").

## Risk list

`backend/internal/registries/cnb.go` (the rate feeds the CZK conversion of VAT; string-only rule).

## Owner steps

None.
