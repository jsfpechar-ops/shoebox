# 0103: Rule tables as JSON snapshot, and Go loader

Status: todo
Ticket: GO-04 | Depends on: 0102 | Base commit: 0374ca9 | Branch: task/0103-rules-snapshot | PR base: main
Executor: Sonnet 5.5 (reason: first schema design across two languages; see choosing-the-executor)

## 1. Objective

Make the TypeScript rule tables (rates, limits, deadlines) exportable as one JSON snapshot, and load that snapshot in Go with identical lookup results. Law stays single-sourced in `packages/domain/rules` (hard rule 1); Go never re-types a rate.

## 2. Context

- Rules live in `packages/domain/src/rules/` (`cz/2025.ts`, `cz/2026.ts`, `cz/index.ts`, `law.ts`, `product.ts`, `resolver.ts`, `segment.ts`). Read `resolver.ts` and `segment.ts` first: they define a rule entry, its validity dates (`LegalDateSchema`) and `createRuleResolver`.
- Snapshot format: `{ "version": 1, "entries": [ { "key", "layer", "validFrom", "validTo", "value" } ] }` where Money-like values are decimal **strings**. Exact field names come from `RuleEntry` in segment.ts; do not invent others.
- Go package `backend/internal/rules`: `Load(path string) (*Set, error)`, `(*Set) At(key string, date string) (json.RawMessage, error)` using the same effective-date logic as `createRuleResolver`. Typed accessors only for `vat.rate.*` keys that exist today; read keys.ts.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/domain/scripts/export-rules.ts | create | prints the snapshot |
| testdata/rules-snapshot-v1.json | create | generated, committed |
| packages/domain/test/rules-snapshot.test.ts | create | snapshot in sync + 30 resolver probes written to `testdata/rules-probes-v1.json` |
| backend/internal/rules/rules.go | create | loader and `At` |
| backend/internal/rules/rules_test.go | create | loads snapshot, replays all probes |
| packages/domain/package.json | edit | script `gen:rules` |

## 4. Steps

1. Export script + sync test (like 0101). Probes: `{ "key", "date", "expected" | "error" }` covering each key at one date before, on and after each segment boundary, including 2025-12-31 / 2026-01-01.
2. Go loader; tests replay every probe and compare `expected` JSON structurally.
3. Run §6.

## 5. Do not touch

Rule values themselves (no law change), `packages/db`, hard rules 1 and 10. No dependency beyond the stdlib and the one from 0102.

## 6. Commands

- `pnpm --filter @shoebox/domain test -- rules 2>&1 | tail -30`
- `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30`
- `cd backend && go test ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] Snapshot and probes in sync with TypeScript (test fails if a rule value changes without regenerating)
- [ ] Go replays 100 % of probes; no rate or limit literal appears in `backend/` (grep for `0.21`, `21`: report the result)

## 8. Stop and ask

Stop if: the segment/resolver semantics are not what §2 says; a rule value is not JSON-serialisable without a lossy conversion; any value would need a float; 25 tool calls.

## 9. Report

`docs/tasks/0103-report.md`, 600 tokens max, as in 0100, plus the snapshot entry count.

## Risk list

`testdata/rules-snapshot-v1.json`, `backend/internal/rules/rules.go` (tax rates and limits).

## Owner steps

None.
