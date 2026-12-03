# Go backend migration plan

Status: proposed 2026-12-03, owner agreed to the direction in chat. Orchestrator document: briefs follow, nothing is implemented yet.

## Decision (not yet in decisions.md: that file is at its lint cap and has nothing older than 90 days to archive; owner to raise the cap or approve compaction, then append one line)

Backend (worker, domain/tax core, extraction, pipeline, registries, DB access, later bank/exports/tax-xml) moves from TypeScript to **Go**. The web app (`apps/web`, `packages/ui`, `packages/i18n`) **stays TypeScript/React**. ADR-001 is superseded by an ADR-001b once the spike passes (gate G1). Phase 1 is proven in TypeScript first (gate G0).

## Contract between Go and the web

- Go exposes an HTTP API described by OpenAPI. The TypeScript client and types are **generated** from it, never hand-written. CI fails if the generated client is stale.
- Postgres schema, RLS policies and migrations stay as they are (05 data model). Go reads and writes the same database.
- Money crosses the boundary as a decimal string, never a JSON number.

## Gates

| Gate | Proof | Owner action |
|---|---|---|
| G0 | Phase 1 core loop runs end to end on a real Supabase project with real (anonymized) documents; Přehled seen with real data | Set Supabase, Render, Anthropic env; send ZDR form |
| G1 | Go `Money`, rounding and rule tables pass 100 % of the `testdata/golden-v1/` vectors and the property tests, with no float anywhere | Approve new deps (rule 7) |
| G2 | Go extraction + validation match TypeScript on `pnpm eval` within the agreed tolerance | none |
| G3 | Go worker processes the queue in shadow mode for one week with identical results | none |
| G4 | Cut-over, TypeScript backend deleted | Merge |

## Stages and rough duration

| # | Stage | Weeks |
|---|---|---|
| 0 | Finish and prove Phase 1 in TypeScript (G0) | 3-4 |
| 1 | Spike: Go `Money`, rounding, rules loader (G1) | 1 |
| 2 | Port `domain`, `validation`, `registries` (ARES, VIES, CRPDPH) | 2-3 |
| 3 | Port `extraction` and `pipeline`, Anthropic SDK, eval parity (G2) | 2 |
| 4 | Port worker and e-mail worker, queue, DB layer, OpenAPI + generated client | 2 |
| 5 | Shadow run, then cut-over (G3, G4) | 1-2 |
| 6 | Phases 2-4 built natively in Go (bank, exports, tax-xml, VAT, podklady) | months, same as before |

Total to "Phase 1 shipped on Go": about 11-14 weeks. Without the migration: about 3-4 weeks.

## Risks

- Go has no sum types: `Money` is an opaque struct with unexported fields; a lint bans `float64` outside `domain/ratio`.
- XSD validation has no pure-Go option: shell out to `xmllint` (as today) behind one interface.
- Dual maintenance during stages 2-5: freeze new TypeScript backend features after G0 except fixes.
- Haiku executors: one package per brief, golden vectors as the acceptance test.

## First briefs (to write after the owner approves)

1. `0100` Go workspace, CI job, lint rules (no float, org-scoped query helper).
2. `0101` Go `Money` + rounding, golden-v1 gate (G1).
3. `0102` Rule tables loader from `packages/domain/rules` data.
