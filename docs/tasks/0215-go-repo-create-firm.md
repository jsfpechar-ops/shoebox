# 0215: Go repository: create the user's firm (`public.create_firm`)

Status: todo
Ticket: GO-DB-16 | Depends on: 0203, 0208 | Base commit: 0c9c758 | Branch: task/0215-go-repo-create-firm | PR base: main
Executor: Opus 5.5 (reason: critical, RLS/auth/tenant isolation: creates a tenant and its owner) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Call `public.create_firm(p jsonb)` from Go under the user scope, with a typed input and mapped errors. This is the only way a new user gets an organization; the API endpoint is 0225.

## 2. Context

- Migration 0015 (`packages/db/migrations/0015_onboarding.sql`, read only), verbatim parts:
  ```sql
  create or replace function public.create_firm(p jsonb) returns jsonb
    language plpgsql volatile security definer set search_path = public, pg_temp as $$
    v_uid uuid := auth.uid();
    if v_uid is null then
      raise exception 'not_authenticated' using errcode = '42501';
    perform pg_advisory_xact_lock(hashtext('create_firm:' || v_uid::text));
    if exists (select 1 from memberships where user_id = v_uid) then
      raise exception 'already_has_firm';
    if v_name = '' or length(v_name) > 200 or v_ico is null or v_ico !~ '^\d{8}$'
       or (p->>'valid_from') is null or jsonb_typeof(p->'address') is distinct from 'object'
       or (v_vat = 'platce' and v_period is null)
       or (v_vat = 'neplatce' and v_period is not null)
       or (v_regime = 'pausalni_vydaje') <> (v_rate is not null)
       or (v_regime = 'pausalni_dan') <> (v_band is not null)
       or (v_regime = 'pausalni_dan' and v_vat = 'platce')
       or v_regime = 'ucetnictvi' then
      raise exception 'invalid_profile';
    return jsonb_build_object('org_id', v_org, 'inbound_email_slug', v_slug,
      'inbound_email_secret', v_secret);
  grant execute on function public.create_firm(jsonb) to authenticated;
  ```
  It reads keys `name, ico, dic, vat_status, vat_period, tax_regime, pausal_rate, pausal_dan_band, slug_base, valid_from, address, fu_code, main_activity_nace`.
- TS caller (`apps/web/src/onboarding/schema.ts`, `toCreateFirmInput`), the address shape verbatim: `address: { street, house_number, orientation_number, city, zip, country: 'CZ' }`.
- `raise exception '<text>'` without errcode has SQLSTATE `P0001` and the message `<text>`; enum casts of a bad value raise `22P02`.
- The inbound e-mail secret is a credential: never log it (rule 4); return it only to the caller.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/onboarding/onboarding.go | create | CreateFirm |
| backend/internal/db/onboarding/onboarding_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `onboarding.go`:
   ```go
   package onboarding

   type Address struct {
   	Street            string  `json:"street"`
   	HouseNumber       string  `json:"house_number"`
   	OrientationNumber *string `json:"orientation_number,omitempty"`
   	City              string  `json:"city"`
   	Zip               string  `json:"zip"`
   	Country           string  `json:"country"`
   }
   type FirmInput struct {
   	Name             string             `json:"name"`
   	ICO              string             `json:"ico"`
   	DIC              *string            `json:"dic,omitempty"`
   	VatStatus        dbenum.VatStatus   `json:"vat_status"`
   	VatPeriod        *dbenum.VatPeriod  `json:"vat_period,omitempty"`
   	TaxRegime        dbenum.TaxRegime   `json:"tax_regime"`
   	PausalRate       *int               `json:"pausal_rate,omitempty"`
   	PausalDanBand    *int               `json:"pausal_dan_band,omitempty"`
   	ValidFrom        string             `json:"valid_from"`
   	Address          Address            `json:"address"`
   	FuCode           *string            `json:"fu_code,omitempty"`
   	MainActivityNace *string            `json:"main_activity_nace,omitempty"`
   	SlugBase         *string            `json:"slug_base,omitempty"`
   }
   type Firm struct{ OrgID, InboundEmailSlug, InboundEmailSecret string }

   var ErrAlreadyHasFirm = errors.New("onboarding: user already has a firm")
   var ErrInvalidProfile = errors.New("onboarding: invalid firm profile")
   var ErrNotAuthenticated = errors.New("onboarding: no user in scope")

   // CreateFirm runs public.create_firm as the scope's user and returns the new org.
   func CreateFirm(ctx context.Context, tx *db.UserTx, in FirmInput) (Firm, error)
   ```
   Body: `tx.UserID() == ""` → `ErrNotAuthenticated` without a query; `json.Marshal(in)`; `select public.create_firm($1::jsonb)::text`; unmarshal `{org_id, inbound_email_slug, inbound_email_secret}` and require all three non-empty and `db.IsUUID(org_id)`. Error mapping by `*pgconn.PgError` via `errors.As` (allowed: this is inside `backend/internal/db/`): `P0001` + message `already_has_firm` → `ErrAlreadyHasFirm`; `P0001` + `invalid_profile` → `ErrInvalidProfile`; `22P02` → `ErrInvalidProfile`; `42501` → `ErrNotAuthenticated`; anything else returned wrapped as `fmt.Errorf("onboarding: create_firm: %w", err)` (no input values in the message).
2. `onboarding_test.go` (package `onboarding_test`): user ids prefixed `d4d4d4d4-0000-4000-8000-`, inserted with `dbtest.Exec(t, d, "insert into auth.users (id) values ($1) on conflict do nothing", u)`; `t.Cleanup` deletes the created org (by returned id) and the users. Valid input: name "Testovací firma", ICO "12345679", `neplatce`, `pausalni_vydaje`, rate 60, valid_from "2026-01-01", address Street "Ulice", HouseNumber "1", City "Praha", Zip "11000", Country "CZ". Cases, each in its own `d.WithUser`:
   - valid → Firm with UUID org id, slug non-empty, secret of 8 chars; `dbtest.Query1` shows a `memberships` row `role = 'owner'` for the user and one `taxpayer_profiles` row.
   - the same user again → `ErrAlreadyHasFirm`.
   - another user: ICO "1234" → `ErrInvalidProfile`; `platce` without period → `ErrInvalidProfile`; `VatStatus: "nope"` → `ErrInvalidProfile`; `TaxRegime: "ucetnictvi"` → `ErrInvalidProfile`; and afterwards that user still has no membership.
   - `d.WithAnonymous` → `ErrNotAuthenticated`.
3. Run §6.

## 5. Do not touch

Migration 0015 and every other migration; `apps/web`; the scopes. Rules 3 and 4 (no secret, name or ICO in logs or error strings).

## 6. Commands

1. `cd backend && go vet ./... 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/onboarding/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] All cases pass; `grep -n "Secret" backend/internal/db/onboarding/onboarding.go` shows no log or error use of it

## 8. Stop and ask

Stop if: the excerpt differs from 0015; the function needs a grant `app_api` lacks (report; that is a migration); a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0215-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/onboarding/onboarding.go` (tenant creation).

## Owner steps

None.
