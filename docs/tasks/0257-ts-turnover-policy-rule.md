# 0257: Turnover exclusions come from rule `vat.registration_turnover_policy` (TypeScript, before the Go port)

Status: todo
Ticket: GO-PRE-04 | Depends on: none | Base commit: 7d3477a | Branch: task/0257-ts-turnover-policy-rule | PR base: main
Executor: Opus 5.5 (reason: critical, tax: VAT-registration turnover and law values) | Fits one session: 30 tool calls, 60k tokens
Risk: HIGH

## 1. Objective

Seed rule `vat.registration_turnover_policy` for CZ 2025 and 2026 and make `computeOverviewTotals` read its `exclude_treatments` instead of a hard-coded set in `totals.ts`. The VAT-registration meter then follows the rule tables (AGENTS hard rule 1) with the same numbers as today.

## 2. Context

- **Order (owner, 2026-12-03):** land this **before Go 0103** (rules JSON snapshot: the snapshot must contain this key) **and 0115** (totals vectors: must be generated from the rule-driven code). If `testdata/` already holds a rules snapshot or totals vector file when this merges, regenerate it (0103 / 0115 §4) in a follow-up PR. Independent of 0254-0256.
- **06 §2.1** (pasted): `vat.registration_turnover_policy {exclude_treatments: [iss_eu_service, iss_eu_goods, iss_non_eu_service, iss_export_goods, iss_exempt], always_include_categories: [income_accommodation]}`, owner M09, `[verify]`. **22 TA-05** default: "platform gross and accommodation counted, exempt and foreign B2B excluded".
- **M09 §4.4.1** `isDomesticTurnoverLine`: 1. `l.vat_treatment ∈ policy.exclude_treatments → false`; 2. `l.category_code ∈ policy.always_include_categories → true`; 3. foreign partner with VAT id → false; 4. true. `OverviewLine` has no category code, so step 2 stays unimplemented (as today); keep a comment.
- The zod schema already exists, `packages/domain/src/rules/law.ts`: `'vat.registration_turnover_policy': z.strictObject({ exclude_treatments: z.array(Identifier), always_include_categories: z.array(Identifier) })`. Only the seed is missing (`rules.at(d).get(...)` throws `RuleMissingError` today).
- `[verify]` (rule 9): open `https://www.zakonyprolidi.cz/cs/2004-235#p4a` (ZDPH § 4a obrat) and § 6; record in the report whether exports, EU/non-EU supplies and exempt supplies are outside the registration turnover, with the paragraph. If the page cannot be fetched, write "not verified" and keep the `TODO(verify)` comment. Do not change `VERIFIED_AT` (the test allows only the seeded dates).
- Current code, `packages/domain/src/overview/totals.ts` (verbatim):

```ts
import { CZK, Money } from '../money/index';
```

```ts
// TODO(verify): move to rule key vat.registration_turnover_policy (M09 §4.4.1)
const TURNOVER_EXCLUDED_TREATMENTS: ReadonlySet<string> = new Set([
  'iss_eu_service',
  'iss_eu_goods',
  'iss_non_eu_service',
  'iss_export_goods',
  'iss_exempt',
]);
```

```ts
function isExcludedFromTurnover(doc: OverviewDocument, line: OverviewLine): boolean {
  if (line.vatTreatment !== null && TURNOVER_EXCLUDED_TREATMENTS.has(line.vatTreatment)) {
```

```ts
export function computeOverviewTotals(
  docs: readonly OverviewDocument[],
  vatStatus: VatStatus,
  asOf: LegalDate,
): OverviewTotals {
```

```ts
            if (isExcludedFromTurnover(doc, line)) continue;
```

- `packages/domain/src/overview/meters.ts` already types rules as `type RulesAt = ReturnType<ReturnType<typeof createCzRules>['at']>;` (copy that alias). `createCzRules` is exported from `../rules/index`; `rules/` does not import `overview/` (no cycle). `apps/web/src/overview/view.ts` calls `computeOverviewTotals(documents, …, asOf)` with 3 arguments: keep that call valid (new 4th parameter is optional).
- Seed files: in both `packages/domain/src/rules/cz/2025.ts` and `2026.ts` the line `  // KH: documents up to 10 000 Kč incl. VAT are reported in aggregate (A.5/B.3), above per document.` directly follows the `vat.registration_thresholds` entry; each file has `const ZDPH = 'https://www.zakonyprolidi.cz/cs/2004-235';` and a `base(key, source, value)` helper.
- `packages/domain/test/rules-values.test.ts` pins the seeded keys and counts (verbatim): `  'vat.registration_thresholds',` in `SEEDED_KEYS`; `    expect(RULES_CZ_2025).toHaveLength(18);`; `    expect(RULES_CZ_2026).toHaveLength(19);`; `    expect(RULES_CZ_2026.filter((entry) => entry.valid_from === '2026-01-01')).toHaveLength(18);`.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/domain/test/rules-turnover-policy.test.ts | create | full text in step 1 |
| packages/domain/src/rules/cz/2025.ts | edit | seed entry (step 2) |
| packages/domain/src/rules/cz/2026.ts | edit | same seed entry (step 2) |
| packages/domain/test/rules-values.test.ts | edit | seeded key list and counts (step 2) |
| packages/domain/src/overview/totals.ts | edit | read the rule (step 3) |

No other file may change.

## 4. Steps

1. Create `packages/domain/test/rules-turnover-policy.test.ts` with exactly:

```ts
import { describe, expect, it } from 'vitest';
import { type LegalDate, parseLegalDate } from '../src/dates/index';
import { VAT_TREATMENT_VALUES } from '../src/enums/index';
import { computeOverviewTotals, type OverviewDocument } from '../src/overview/totals';
import { createCzRules } from '../src/rules/index';

// 0257: turnover exclusions live in vat.registration_turnover_policy (06 §2.1, M09 §4.4.1).
const d = (s: string): LegalDate => parseLegalDate(s);
const asOf = d('2026-10-25');
const POLICY = {
  exclude_treatments: [
    'iss_eu_service',
    'iss_eu_goods',
    'iss_non_eu_service',
    'iss_export_goods',
    'iss_exempt',
  ],
  always_include_categories: ['income_accommodation'],
};

function income(vatTreatment: 'iss_exempt' | null, net: string): OverviewDocument {
  return {
    status: 'ready',
    class: 'issued_invoice',
    direction: 'out',
    businessFlag: 'business',
    deleted: false,
    duzp: d('2026-10-10'),
    issueDate: null,
    receivedDate: null,
    servicePeriodTo: null,
    currency: 'CZK',
    fxRate: null,
    totalGross: net,
    partnerCountry: 'CZ',
    partnerVatId: null,
    lines: [
      { lineType: 'item', net, gross: net, vatTreatment, taxEffect: 'taxable_income', businessSharePct: '100' },
    ],
  };
}

describe('vat.registration_turnover_policy (0257)', () => {
  it('is seeded for 2025 and 2026 and not before', () => {
    const rules = createCzRules();
    for (const date of ['2025-01-01', '2025-12-31', '2026-01-01', '2026-10-25']) {
      expect(rules.at(date).get('vat.registration_turnover_policy')).toEqual(POLICY);
    }
    expect(rules.at('2024-12-31').has('vat.registration_turnover_policy')).toBe(false);
  });

  it('every excluded treatment is an issued-side VAT treatment of 04', () => {
    for (const t of POLICY.exclude_treatments) {
      expect(VAT_TREATMENT_VALUES as readonly string[]).toContain(t);
      expect(t.startsWith('iss_')).toBe(true);
    }
  });

  it('computeOverviewTotals reads the policy: default rules exclude iss_exempt', () => {
    const docs = [income('iss_exempt', '1000.00'), income(null, '500.00')];
    expect(computeOverviewTotals(docs, 'neplatce', asOf).turnoverYtd.toFixed2()).toBe('500.00');
    const explicit = computeOverviewTotals(docs, 'neplatce', asOf, createCzRules().at(asOf));
    expect(explicit.turnoverYtd.toFixed2()).toBe('500.00');
  });

  it('an override row of the policy changes the turnover', () => {
    const override = {
      key: 'vat.registration_turnover_policy',
      layer: 'override' as const,
      valid_from: '2026-01-01',
      valid_to: null,
      source: 'https://www.zakonyprolidi.cz/cs/2004-235#p4a',
      verified_at: '2026-10-25',
      value: { exclude_treatments: [], always_include_categories: [] },
    };
    const docs = [income('iss_exempt', '1000.00'), income(null, '500.00')];
    const rules = createCzRules([override]).at(asOf);
    expect(computeOverviewTotals(docs, 'neplatce', asOf, rules).turnoverYtd.toFixed2()).toBe(
      '1500.00',
    );
  });
});
```

   Run §6 command 1. Expected **before steps 2-3**: FAIL in the first test (`RuleMissingError`) and the override test (old code ignores the 4th argument → `500.00`). Commit `0257 step 1`.

2. Seed the rule.
   a. In `packages/domain/src/rules/cz/2025.ts` and in `packages/domain/src/rules/cz/2026.ts`, anchor `  // KH: documents up to 10 000 Kč incl. VAT are reported in aggregate (A.5/B.3), above per document.`. Insert directly **above** it, in both files identically:

```ts
  // ZDPH § 4a / § 6 (obrat, M09 §4.4.1): EU and non-EU supplies, exports and exempt supplies are
  // outside the registration turnover; short-term accommodation always counts (22 TA-05 default).
  // TODO(advisor-05): iss_exempt and income_accommodation. TODO(verify): § 4a wording.
  base('vat.registration_turnover_policy', `${ZDPH}#p4a`, {
    exclude_treatments: [
      'iss_eu_service',
      'iss_eu_goods',
      'iss_non_eu_service',
      'iss_export_goods',
      'iss_exempt',
    ],
    always_include_categories: ['income_accommodation'],
  }),
```

   b. In `packages/domain/test/rules-values.test.ts`: below `  'vat.registration_thresholds',` insert `  'vat.registration_turnover_policy',`; change `toHaveLength(18);` → `toHaveLength(19);` on the `RULES_CZ_2025` line, `toHaveLength(19);` → `toHaveLength(20);` on the `RULES_CZ_2026` line, and `toHaveLength(18);` → `toHaveLength(19);` on the `filter((entry) => entry.valid_from === '2026-01-01')` line. Nothing else.
   Run §6 command 2 (`rules`). Expected: all pass except the override test of step 1. Commit `0257 step 2`.

3. Edit `packages/domain/src/overview/totals.ts`:
   a. Anchor `import { CZK, Money } from '../money/index';`. Insert below it: `import { createCzRules } from '../rules/index';`
   b. Replace the whole 8-line `TURNOVER_EXCLUDED_TREATMENTS` block (anchor `// TODO(verify): move to rule key vat.registration_turnover_policy (M09 §4.4.1)` through its `]);`) with:

```ts
type RulesAt = ReturnType<ReturnType<typeof createCzRules>['at']>;
```

   c. Replace the two-line head of `isExcludedFromTurnover` with:

```ts
function isExcludedFromTurnover(
  doc: OverviewDocument,
  line: OverviewLine,
  excluded: ReadonlySet<string>,
): boolean {
  // M09 §4.4.1 step 1; step 2 (always_include_categories) needs a line category, not in OverviewLine yet.
  if (line.vatTreatment !== null && excluded.has(line.vatTreatment)) {
```

   d. Replace the `computeOverviewTotals` signature (the 5 lines pasted in §2) with the block below, so the policy is read once per call:

```ts
export function computeOverviewTotals(
  docs: readonly OverviewDocument[],
  vatStatus: VatStatus,
  asOf: LegalDate,
  rules: RulesAt = createCzRules().at(asOf),
): OverviewTotals {
  const excluded: ReadonlySet<string> = new Set(
    rules.get('vat.registration_turnover_policy').exclude_treatments,
  );
```

   e. Replace `            if (isExcludedFromTurnover(doc, line)) continue;` with `            if (isExcludedFromTurnover(doc, line, excluded)) continue;`.
   Run §6 commands 1-4. Expected: all pass. Commit `0257 step 3`.

## 5. Do not touch

`packages/domain/src/rules/law.ts` (schema exists), `resolver.ts`, `keys.ts`, `meters.ts`, `overview-totals.test.ts` (must pass unchanged), `apps/web/` (3-argument call stays valid), `backend/`, `testdata/`. Hard rules 1 (law values only in rules), 9 (`[verify]`), 10 (TA-05 default).

## 6. Commands

1. `pnpm --filter @shoebox/domain test -- rules-turnover-policy 2>&1 | tail -30` → 4 passed.
2. `pnpm --filter @shoebox/domain test -- rules 2>&1 | tail -30` → all passed.
3. `pnpm --filter @shoebox/domain test -- overview 2>&1 | tail -30` → all passed (totals and meters unchanged).
4. `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → no errors.

## 7. Acceptance

- [ ] Step 1 commit fails on the old code (failing lines pasted in the report).
- [ ] `grep -rn "iss_export_goods" packages/domain/src` → only `enums/` and the two `rules/cz/` files.
- [ ] `overview-totals.test.ts` untouched and green; `git diff --stat main` lists exactly the 5 files of §3.
- [ ] `[verify]` § 4a finding recorded in the report.

## 8. Stop and ask

Stop, and write the report, if:

- an excerpt is not found;
- a test fails twice, or a test the brief wrote seems wrong;
- an existing overview or meter test throws `RuleMissingError` (an `asOf` before 2025 somewhere);
- the `[verify]` reading contradicts the seeded list (report the paragraph; do not change the list);
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a new dependency seems needed;
- a file outside §3 needs a change;
- §5 would be touched;
- a step is unclear;
- you need push to `main`, merge, secrets, accounts or deploy (hand that to the owner with the exact command).

## 9. Report

Write `docs/tasks/0257-report.md` (600 tokens at most) and set `Status: review`. The report has:

1. The files changed (`git diff --stat`).
2. Each command, with the last 5 lines of its output.
3. §7 ticked.
4. Deviations, and `[verify]` findings with their source.
5. Questions.
6. Owner steps left.

## Risk list (for the reviewer)

- `packages/domain/src/rules/cz/2025.ts`, `2026.ts`: the list equals 06 §2.1 exactly, source is the ZDPH URL.
- `packages/domain/src/overview/totals.ts`: turnover numbers unchanged; the policy is resolved at `asOf`.

## Owner steps

None (TA-05 stays on its default until the tax advisor answers).
