# 0208: Go database enums with a parity test against `pg_enum`

Status: todo
Ticket: GO-DB-09 | Depends on: 0200 | Base commit: 0c9c758 | Branch: task/0208-go-db-enums | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Give Go typed constants for the Postgres enums the repositories use, and a catalog of every enum's values that a DB test compares with `pg_enum`. A new or changed enum value then fails Go CI until Go knows it (rule 5: names are canonical in 04/05).

## 2. Context

- Source: `packages/db/migrations/0001_enums.sql` (read it; 27 `create type ... as enum` lines). Also grep later migrations: `grep -n "create type\|alter type" packages/db/migrations/*.sql` and include every enum you find.
- TS twin: `packages/db/test/enums-parity.test.ts` compares `packages/db/src/schema/enums.ts` with the domain. Go compares with the database itself.
- Package name `dbenum` (domain enums may be ported elsewhere; this package is the DB-facing copy).
- Typed constants needed now (type name = Go-cased enum name, constant = type name + Go-cased value, e.g. `MemberRoleOwner MemberRole = "owner"`): `member_role`, `document_status`, `document_class`, `severity`, `validation_state`, `vat_rate_type`, `field_source`, `vat_status`, `vat_period`, `tax_regime`, `tax_doc_status`, `direction`. The other enums appear only in `Catalog`.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/db/dbenum/dbenum.go | create | types, constants, Catalog, Valid |
| backend/internal/db/dbenum/dbenum_unit_test.go | create | no tag |
| backend/internal/db/dbenum/dbenum_test.go | create | `//go:build dbtest` |

No other file may change.

## 4. Steps

1. `dbenum.go`:
   ```go
   // Package dbenum mirrors the Postgres enum types (packages/db/migrations/0001_enums.sql and later).
   package dbenum

   type MemberRole string // ... one type per enum listed in §2, each with all its constants

   // Catalog holds every Postgres enum type of schema public with its values in declaration order.
   var Catalog = map[string][]string{ "vat_status": {"neplatce", "identifikovana_osoba", "platce"}, /* ... all */ }

   // Valid reports whether value belongs to the enum type (false for an unknown type).
   func Valid(typeName, value string) bool
   ```
   Each typed constant set must equal its `Catalog` entry (unit test checks).
2. `dbenum_unit_test.go`: for each of the 12 typed enums, a slice of its constants equals `Catalog[<name>]` in order; `Valid("member_role", "owner")` true; `Valid("member_role", "admin")` false; `Valid("nope", "x")` false.
3. `dbenum_test.go` (package `dbenum_test`, tag `dbtest`): open `dbtest.Open(t)`; read, as the service role through `dbtest` (add nothing to dbtest: use `dbtest.Query1` with `select json_object_agg(typname, vals)::text from (select t.typname::text, json_agg(e.enumlabel order by e.enumsortorder) vals from pg_type t join pg_enum e on e.enumtypid = t.oid join pg_namespace n on n.oid = t.typnamespace where n.nspname = 'public' group by t.typname) x`); unmarshal into `map[string][]string`; require `reflect.DeepEqual` with `Catalog`, and on failure print the first differing type.
4. Run §6.

## 5. Do not touch

Migrations, `packages/`. Rule 5: never invent a value; copy from the SQL.

## 6. Commands

1. `cd backend && go test ./internal/db/dbenum/ 2>&1 | tail -30`
2. Local DB per the test-map row `backend/internal/db`, then `cd backend && go test -tags dbtest -count=1 ./internal/db/dbenum/ 2>&1 | tail -30` → ok

## 7. Acceptance

- [ ] Unit and DB parity tests pass; the report lists the number of enum types (expected 27 unless a later migration adds one)

## 8. Stop and ask

Stop if: the DB has an enum not in any migration file you read; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0208-report.md` (600 tokens max), as in 0200. Set `Status: review`.

## Risk list

`backend/internal/db/dbenum/dbenum.go` (canonical names).

## Owner steps

None.
