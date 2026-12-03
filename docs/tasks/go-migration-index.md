# Go migration: brief index and run order

Briefs written 2026-12-03 (orchestrator, with Opus/Sonnet authors). Plan: [go-migration-plan](go-migration-plan.md). All briefs are `Status: todo`; none has been run.

## Run order (each wave can run in parallel inside itself)

| Wave | Briefs | Gate |
|---|---|---|
| 0 | Prove Phase 1 in TypeScript (not a brief set) | G0 |
| 1 | 0100, 0101 | |
| 2 | 0102 Money, 0103 rules, 0200 pools | **G1** after 0102 |
| 3 | 0110-0121 domain; 0130-0143 validation (0130-0134, 0142 TS vectors first); 0113 enums | |
| 4 | 0201-0215 DB layer and RLS; 0216-0228 API | RLS tests green |
| 5 | 0150-0178 registries and extraction | **G2** = 0178 (needs cassettes) |
| 6 | 0180-0199 platform and worker | |
| 7 | 0240-0253 shadow mode, runbook, cut-over | **G3**, then **G4** (0250) |

## Counts

121 briefs: 4 + 12 + 14 + 29 + 20 + 29 + 13 (0240-0253; recheck for a gap). Executors: Opus 19, Sonnet 7, rest Haiku.

## Known gaps

- Validation catalog beyond the 11 prototype checks (duplicates, cash limit, "is this a tax document") has no TypeScript code: new Go tickets after G0.
- VAT routing and taxonomy: spec only; no brief yet.
- Worker `docextract.Store` adapter over 0212/0213: no brief yet.
- Sentry and OTel adapters: interfaces only (0185).
- Numbers 0122-0129, 0144-0149, 0179, 0229 are free.

## Owner decisions needed (consolidated)

Dependencies (rule 7, one decisions line each): pgx, golang-jwt/jwt/v5, openapi-fetch, oapi-codegen/kin-openapi/openapi-typescript, gozxing, poppler-utils and libxml2-utils (system), Sentry and OTel Go SDKs.
Data and behaviour: shadow copy of extraction data for 14 days; G3 thresholds; no live model call in G3; reprocess edges in 0182; Email Worker stays TypeScript; `app_api` role and `API_DATABASE_URL`; strict 2-decimal amounts in Go; storagePath vs signed URL; server-to-server only (no CORS).
Tax-math fixes in TypeScript first (recommended): VAT-sum tolerance in document currency vs CZK; rate "21.004" accepted as 21 % but computed at 21.004 %; move turnover exclusions into rule key `vat.registration_turnover_policy`.
Other: record golden LLM cassettes (needs an Anthropic key; blocks G2); drop Gemini adapter; English repair notes; G2 tolerance zero; vendor ISDOC XSD; currency list wider than CZK/EUR.

## TypeScript fixes first (wave 0b, owner approved 2026-12-03)

Four TypeScript-only defect fixes, each Opus, risk HIGH. They run after or alongside wave 0 and **must merge before waves 2-3 generate conformance vectors**, so the vectors do not freeze the bugs.

| Brief | Fix | Must merge before |
|---|---|---|
| 0254 | Org check (`select … for update`) in `saveDocumentReading` + cross-tenant tests | 0213 |
| 0255 | `vat_sum` tolerance 1.00 CZK; foreign currency one cent, `TODO(decision-XX)` | 0130-0134 |
| 0256 | VAT rate must equal a `vat.rates` value exactly; VAT computed at that rate | 0130-0134 (after 0255, same file) |
| 0257 | Seed `vat.registration_turnover_policy` (2025, 2026); `totals.ts` reads it | 0103, 0115 |

After each merge, regenerate any TypeScript vector or snapshot file that already exists (none at 7d3477a). Briefs written earlier still describe the old behaviour and need a one-line refresh before they run: 0133 §2 (tolerance "in the document currency", rate key by `toFixed2`, case `vat: rate 21.004 keys to 21`) and 0213 §2 ("the TS function has the same gap"). Count is now 125 briefs.
