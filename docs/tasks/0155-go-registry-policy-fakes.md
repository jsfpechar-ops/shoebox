# 0155: Go registry client interfaces, cache lookup policy and fakes

Status: todo
Ticket: GO-15 | Depends on: 0150, 0152, 0153, 0154 | Base commit: 0c9c758 | Branch: task/0155-go-registry-policy | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Give the Go registries package the four client interfaces, the cache-then-live-then-stale lookup policy of M03 4.3 (pure, with an in-memory cache; the Postgres `registry_cache` store belongs to the DB-layer work), and deterministic fakes for other packages' tests. TTLs and timeouts are inputs; this package never contains a rule value (hard rule 1: they live in `packages/domain/rules` as `registry.cache_ttl_hours`, `registry.stale_ok_hours`, `registry.retry_schedule_minutes`, `registry.timeout_ms`).

## 2. Context

- Existing Go (read the exported names with `grep -n "^func \|^type " backend/internal/registries/*.go | head -60`): `Result[T]`, `Status*`, `Reason*`, clients `AresClient.Subject`, `CrpdphClient.Status`, `ViesClient.Check`, `CnbClient.Daily`, `FormatInstant`.
- TypeScript fakes to mirror (read only `packages/testkit/src/registries/fakes.ts`, 170 lines): recorded answers per source; unknown ARES/ČNB key -> `not_found`; unknown DIČ -> a subject `NENALEZEN/NENALEZEN` with null optionals and `zverejneneUcty: []`; unknown VIES number -> `ok` with `valid:false`, nil name/address/identifier, `requestDate` = now; modes `recorded | unavailable (http_error) | timeout`; CRPDPH status code simulation (2 -> `crpdph_outage`, 3 -> `crpdph_unavailable`, 1 -> ok with `statusText "OK, too many DIC"`); every lookup is appended to `calls` as `(source, key)` (CRPDPH key = DIČ joined with `,`; VIES key = country code + number; ČNB key = date); CRPDPH input validation returns `ErrCrpdphInput`.
- Lookup policy (M03 4.3, verbatim):
  1. cache hit younger than `cache_ttl[source]` -> use it (result `ok`, `fetchedAt` = when it was fetched, no live call);
  2. else live call; success (`ok`) -> upsert the cache; `not_found` is returned as is and **not cached**;
  3. live failure (`unavailable`): if a cache entry exists younger than `stale_ok` -> return the `unavailable` result with `CachedData` and `CachedAt` filled (the caller marks the check stale); otherwise the plain `unavailable` result.
  4. CRPDPH `crpdph_outage` retry: after 15 minutes, never shown to users; other reasons follow `retry_schedule_minutes[attempt]`, the last value repeats.
- Registry sources are `ares, crpdph, vies, cnb` (TypeScript `REGISTRY_SOURCES`).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/registries/clients.go | create | 4 interfaces, `Clients`, `Source` |
| backend/internal/registries/policy.go | create | `Cache`, `MemoryCache`, `Policy`, `Lookup`, `RetryDelay` |
| backend/internal/registries/policy_test.go | create | tests (step 2) |
| backend/internal/registries/registriestest/fakes.go | create | `New`, `Recordings`, `Fake` |
| backend/internal/registries/registriestest/fakes_test.go | create | tests (step 4) |

## 4. Steps

1. `clients.go` (exact):

```go
package registries

import "context"

type Source string

const (
	SourceAres   Source = "ares"
	SourceCrpdph Source = "crpdph"
	SourceVies   Source = "vies"
	SourceCnb    Source = "cnb"
)

var Sources = []Source{SourceAres, SourceCrpdph, SourceVies, SourceCnb}

type AresAPI interface {
	Subject(ctx context.Context, ico string) Result[AresSubject]
}
type CrpdphAPI interface {
	Status(ctx context.Context, dics []string) (Result[CrpdphResponse], error)
}
type ViesAPI interface {
	Check(ctx context.Context, countryCode, vatNumber string, requester ViesRequester) (Result[ViesResult], error)
}
type CnbAPI interface {
	Daily(ctx context.Context, date string) (Result[CnbDailyRates], error)
}

// Clients is what the pipeline and the eval runner receive.
type Clients struct {
	Ares   AresAPI
	Crpdph CrpdphAPI
	Vies   ViesAPI
	Cnb    CnbAPI
}

var (
	_ AresAPI   = (*AresClient)(nil)
	_ CrpdphAPI = (*CrpdphClient)(nil)
	_ ViesAPI   = (*ViesClient)(nil)
	_ CnbAPI    = (*CnbClient)(nil)
)
```
2. Write `policy_test.go` first (exact), then `policy.go`:

```go
package registries

import (
	"context"
	"testing"
	"time"
)

var t0 = time.Date(2026, 10, 25, 10, 0, 0, 0, time.UTC)

func policy() Policy {
	return Policy{TTL: map[Source]time.Duration{SourceAres: 24 * time.Hour}, StaleOK: 72 * time.Hour}
}

func okResult(v string) Result[string] { s := v; return Result[string]{Status: StatusOK, Data: &s, FetchedAt: FormatInstant(t0)} }

func TestLookupFreshCacheSkipsLive(t *testing.T) {
	c := NewMemoryCache[string]()
	c.Put(context.Background(), SourceAres, "k", "cached", t0.Add(-1*time.Hour))
	calls := 0
	r := Lookup(context.Background(), policy(), c, func() time.Time { return t0 }, SourceAres, "k",
		func(context.Context) Result[string] { calls++; return okResult("live") })
	if calls != 0 || r.Status != StatusOK || *r.Data != "cached" || r.FetchedAt != FormatInstant(t0.Add(-1*time.Hour)) {
		t.Fatalf("calls = %d r = %+v", calls, r)
	}
}

func TestLookupExpiredCacheGoesLiveAndUpserts(t *testing.T) {
	c := NewMemoryCache[string]()
	c.Put(context.Background(), SourceAres, "k", "old", t0.Add(-30*time.Hour))
	r := Lookup(context.Background(), policy(), c, func() time.Time { return t0 }, SourceAres, "k",
		func(context.Context) Result[string] { return okResult("live") })
	if *r.Data != "live" {
		t.Fatalf("r = %+v", r)
	}
	if e, ok := c.Get(context.Background(), SourceAres, "k"); !ok || e.Data != "live" || !e.FetchedAt.Equal(t0) {
		t.Fatalf("entry = %+v ok = %v", e, ok)
	}
}

func TestLookupNotFoundIsNotCached(t *testing.T) {
	c := NewMemoryCache[string]()
	r := Lookup(context.Background(), policy(), c, func() time.Time { return t0 }, SourceAres, "k",
		func(context.Context) Result[string] { return Result[string]{Status: StatusNotFound, FetchedAt: FormatInstant(t0)} })
	if r.Status != StatusNotFound {
		t.Fatalf("r = %+v", r)
	}
	if _, ok := c.Get(context.Background(), SourceAres, "k"); ok {
		t.Fatal("not_found was cached")
	}
}

func TestLookupFailureUsesStaleEntryWithinStaleOK(t *testing.T) {
	c := NewMemoryCache[string]()
	c.Put(context.Background(), SourceAres, "k", "old", t0.Add(-48*time.Hour))
	down := func(context.Context) Result[string] { return Result[string]{Status: StatusUnavailable, Reason: ReasonTimeout} }
	r := Lookup(context.Background(), policy(), c, func() time.Time { return t0 }, SourceAres, "k", down)
	if r.Status != StatusUnavailable || r.Reason != ReasonTimeout || r.CachedData == nil || *r.CachedData != "old" || r.CachedAt != FormatInstant(t0.Add(-48*time.Hour)) {
		t.Fatalf("r = %+v", r)
	}
}

func TestLookupFailureBeyondStaleOKIsPlainUnavailable(t *testing.T) {
	c := NewMemoryCache[string]()
	c.Put(context.Background(), SourceAres, "k", "old", t0.Add(-100*time.Hour))
	r := Lookup(context.Background(), policy(), c, func() time.Time { return t0 }, SourceAres, "k",
		func(context.Context) Result[string] { return Result[string]{Status: StatusUnavailable, Reason: ReasonHTTPError} })
	if r.Status != StatusUnavailable || r.CachedData != nil || r.CachedAt != "" {
		t.Fatalf("r = %+v", r)
	}
}

func TestRetryDelay(t *testing.T) {
	sched := []int{5, 30, 120}
	cases := []struct {
		reason  UnavailableReason
		attempt int
		want    time.Duration
	}{
		{ReasonCrpdphOutage, 0, 15 * time.Minute}, {ReasonCrpdphOutage, 7, 15 * time.Minute},
		{ReasonTimeout, 0, 5 * time.Minute}, {ReasonHTTPError, 1, 30 * time.Minute},
		{ReasonViesUnavailable, 2, 120 * time.Minute}, {ReasonTimeout, 9, 120 * time.Minute},
	}
	for _, c := range cases {
		if got := RetryDelay(sched, c.reason, c.attempt); got != c.want {
			t.Errorf("%s/%d: got %v want %v", c.reason, c.attempt, got, c.want)
		}
	}
}
```
   API (exact): `type Cache[T any] interface { Get(ctx context.Context, s Source, key string) (CacheEntry[T], bool); Put(ctx context.Context, s Source, key string, data T, fetchedAt time.Time) }`; `type CacheEntry[T any] struct { Data T; FetchedAt time.Time }`; `NewMemoryCache[T any]() *MemoryCache[T]` (mutex-protected map keyed by source+"\x00"+key); `type Policy struct { TTL map[Source]time.Duration; StaleOK time.Duration }` (a source with no TTL entry means "never fresh": always go live); `func Lookup[T any](ctx context.Context, p Policy, c Cache[T], now func() time.Time, s Source, key string, live func(context.Context) Result[T]) Result[T]`; `func RetryDelay(scheduleMinutes []int, reason UnavailableReason, attempt int) time.Duration` (outage 15 min; else `scheduleMinutes[min(attempt, len-1)]` minutes; empty schedule -> 15 min). Do not edit the test file.
3. Run `cd backend && go test ./internal/registries/ 2>&1 | tail -30` -> ok.
4. `registriestest/fakes.go` (package `registriestest`): `type Recordings struct { Ares map[string]registries.AresSubject; Crpdph map[string]registries.CrpdphSubject; Vies map[string]registries.ViesResult; Cnb map[string]registries.CnbDailyRates }`; `type Mode string` (`Recorded`, `Unavailable`, `Timeout`); `type Call struct{ Source registries.Source; Key string }`; `type Fake struct { registries.Clients; ... }` with `New(rec Recordings, now func() time.Time) *Fake`, `(*Fake) Simulate(mode Mode, sources ...registries.Source)` (no sources = all four), `(*Fake) SimulateCrpdphStatus(code int)`, `(*Fake) Calls() []Call` (copy). Behaviour exactly as in §2. The four fake clients must satisfy the interfaces of step 1 (add compile-time assertions). Write `fakes_test.go` with: unknown ICO -> not_found; recorded ICO -> ok; unknown DIČ -> NENALEZEN row; CRPDPH code 2 and 3 -> reasons; `Simulate(Timeout, SourceVies)` affects only VIES; CRPDPH input `["CZ1"]` -> `ErrCrpdphInput`; `Calls()` records `(crpdph, "1,2")` for two DIČ; VIES unknown number -> ok with `Valid:false`. Run `cd backend && go test ./internal/registries/... 2>&1 | tail -30` -> ok.
5. Run the rest of §6.

## 5. Do not touch

The four client files (except adding nothing), `packages/`. No dependency. Hard rules 1 (no rule value in code; the tests use made-up durations), 4.

## 6. Commands

- `cd backend && go test ./internal/registries/... 2>&1 | tail -30` -> ok (both packages)
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] 6 policy tests and the fakes tests pass, none skipped
- [ ] `grep -rn "Hour\|Minute" backend/internal/registries/*.go | grep -v _test | head` shows only unit arithmetic in `RetryDelay` (15 minutes for the CRPDPH outage is the one literal, documented in M03 4.3 as a rule of that module; list it in the report)

## 8. Stop and ask

Stop if: a policy rule in §2 is unclear for a case you meet (write the case); an existing client's signature differs from the interfaces (report the difference, do not change the client); 25 tool calls.

## 9. Report

`docs/tasks/0155-report.md`, 600 tokens at most, as in 0100.

## Risk list

`backend/internal/registries/policy.go` (stale data may be shown as verified: the reviewer checks rule 3 of the policy).

## Owner steps

None.
