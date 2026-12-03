# 0214: Go repository: Postgres rate-limit counter

Status: todo
Ticket: GO-DB-15 | Depends on: 0201 | Base commit: 0c9c758 | Branch: task/0214-go-repo-rate-limit | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Port `rateLimitHit` to Go: count one hit of a key in a fixed window through `app.rate_limit_hit()` and say whether it is still within the limit. The Go worker and later endpoints use it (M12 §4.5, no Redis).

## 2. Context

- TS source of truth (`packages/db/src/rate-limit.ts`, read only), verbatim:
  ```ts
  export async function rateLimitHit(key: string, max: number, windowS: number, db: RateLimitDb): Promise<boolean> {
    if (typeof key !== 'string' || key === '') { throw new TypeError('rateLimitHit: key must be a non-empty string'); }
    if (!isCount(max)) { throw new TypeError('rateLimitHit: max must be a non-negative integer'); }
    if (!isCount(windowS) || windowS === 0) { throw new TypeError('rateLimitHit: windowS must be a positive integer'); }
    const [row] = await db.execute<{ allowed: boolean }>(
      sql`select app.rate_limit_hit(${key}, ${max}::int, ${windowS}::int) as allowed`,
    );
    return row?.allowed === true;
  }
  ```
- Migration 0007: `app.rate_limit_hit(p_key text, p_max int, p_window_s int) returns boolean`, security definer; `grant execute ... to service_role, app_worker`; revoked from `authenticated` and `anon`. So the Go function accepts a tenant or service scope only, never a user scope (it would get 42501).
- Keys follow M12 §4.5 (`upload:{user}`, `api:{token}`, `ares:{user}`); a key never contains document content or e-mail addresses (rule 4). Go adds: key length ≤ 200 and printable ASCII only, else `ErrBadKey`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/ratelimit/ratelimit.go | create | Hit |
| backend/internal/db/ratelimit/ratelimit_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `ratelimit.go`:
   ```go
   package ratelimit

   // Scope is a tenant or service transaction (users may not call app.rate_limit_hit).
   type Scope interface{ *db.TenantTx | *db.ServiceTx }

   var ErrBadKey = errors.New("ratelimit: key must be 1..200 printable ASCII characters")
   var ErrBadLimit = errors.New("ratelimit: max must be >= 0 and windowS > 0 (int32)")

   // Hit counts one hit of key in the current window of windowS seconds; true while hits <= max.
   func Hit[S Scope](ctx context.Context, tx S, key string, max, windowS int) (bool, error)
   ```
   Body: validate, then `scope.Conn(any(tx).(scope.Tx))` and `select app.rate_limit_hit($1, $2::int, $3::int)`; a SQL null counts as false.
2. `ratelimit_test.go` (package `ratelimit_test`): keys `"go-test:" + <random v4 uuid>` so runs never collide. Cases:
   - Through `d.WithService(ctx, db.ReasonAdmin, ...)`: max 2, window 3600: true, true, false (three separate transactions).
   - Through `d.WithTenant(ctx, <an org seeded with dbtest.SeedOrg>, ...)`: first hit true (app_worker may execute).
   - max 0: the first hit is false.
   - `""`, a 201-char key and `"a\nb"` → `ErrBadKey`; max -1, window 0 → `ErrBadLimit`; nothing is called (check by counting rows of `rate_limit_counters` for the key with `dbtest.Query1` before and after).
   - Cleanup: `delete from rate_limit_counters where key like 'go-test:%'` in `t.Cleanup` via `dbtest.Exec`.
3. Run §6.

## 5. Do not touch

`packages/db/src/rate-limit.ts`, migrations, the scopes. Rule 4.

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/ratelimit/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All cases pass; passing a `*db.UserTx` does not compile (state it in the report; do not add a test file for it)

## 8. Stop and ask

Stop if: a test fails twice; 25 tool calls. (Not a stop: if the generic constraint does not compile with the aliases from 0201, write two functions `HitTenant` and `HitService` with the same behaviour and put the compiler message in the report.)

## 9. Report

`docs/tasks/0214-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/ratelimit/ratelimit.go`.

## Owner steps

None.
