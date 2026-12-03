# 0255: VAT-sum tolerance is 1.00 CZK, not 1.00 of the document currency (TypeScript, before the Go vectors)

Status: todo
Ticket: GO-PRE-02 | Depends on: none | Base commit: 7d3477a | Branch: task/0255-ts-vat-sum-tolerance | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax: VAT check severity) | Fits one session: 30 tool calls, 60k tokens
Risk: HIGH

## 1. Objective

The prototype `vat_sum` check gives a CZK document the ADR-007 tolerance of 1.00 CZK, and a foreign-currency document only the one-cent band instead of 1.00 EUR (about 25 CZK). Today a 0.90 EUR gap between the printed total and the recap passes as a harmless rounding warning.

## 2. Context

- **Order (owner, 2026-12-03):** land this **before 0130-0134** (TypeScript conformance vectors for Go validation). Otherwise `testdata/validation-vectors-v1.json` freezes the 1.00 EUR tolerance and Go 0137 copies it. If any of `testdata/money-vectors-validation-v1.json` or `testdata/validation-vectors-v1.json` exists when this merges, regenerate it (`UPDATE_VECTORS=1 …`, see 0130 and 0133 §4) in a follow-up PR. Run 0255 before 0256 (both edit `checks.ts`; anchors do not overlap).
- **ADR-007** (docs/v3/03-architecture.md, pasted): "Supplier's printed totals are authoritative. Any difference ≤ 1.00 CZK becomes a `rounding` line." The tolerance is denominated in CZK.
- **06 §2.2** (pasted): `validation.rounding.max_czk 1.00 (ADR-007)` and `validation.rounding.max_foreign 0.05 (currency units)`. Both keys have a zod schema in `packages/domain/src/rules/product.ts` but **no seeded value** (`createCzRules().at(d).get(...)` would throw `RuleMissingError`), and a product key cannot meet the primary-source test of `rules-values.test.ts`. So this brief does not read them.
- **My reading (orchestrator):** for `currency === 'CZK'` the tolerance is `ROUNDING_LINE_TOLERANCE_CZK` (domain constant, ADR-007, unchanged result). For any other currency this check has no ČNB rate (`ProtoCheckInput` has no FX field), so it cannot prove a gap ≤ 1.00 CZK; it uses the per-rate check's existing one-cent band in the document currency (0.01 EUR ≈ 0.25 CZK, never above 1.00 CZK for CZK/EUR/USD/GBP/CHF). Unknown currencies already fall back to CZK. The foreign value is an open choice: mark `TODO(decision-XX)`; alternatives are 06 §2.2 `max_foreign` 0.05 once seeded, or 1.00 CZK converted at the ČNB rate (M03 `docCzk`).
- Current code, `packages/validation/src/proto-checks/checks.ts` (verbatim):

```ts
  Money,
  roundingLineAllowed,
  vatForRate,
} from '@shoebox/domain';
```

```ts
  const tolerance = Money.parse('0.01', currency);
```

```ts
    } else if (roundingLineAllowed(diff, Money.parse('1.00', currency))) {
      results.push({ id: 'vat_sum', severity: 'warn', key: 'proto.check.vat_sum.warn', params });
```

- `ROUNDING_LINE_TOLERANCE_CZK` is exported from `@shoebox/domain` (`packages/domain/src/money/index.ts`): `Money.parse('1.00', CZK)`. `roundingLineAllowed(diff, tolerance)` returns `|diff| ≤ tolerance` and throws `CurrencyMismatchError` on mixed currencies, so the tolerance must be in `currency`.
- The existing test `warns within the 1.00 rounding tolerance and fails beyond it` (CZK) must stay green unchanged. The golden EUR sample (`Invoice-4D2A91C7…`) has a zero difference, so `pnpm eval --quick` should not move.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/validation/test/proto-checks-vat-sum-tolerance.test.ts | create | full text in step 1 |
| packages/validation/src/proto-checks/checks.ts | edit | import + tolerance by currency (step 2) |

No other file may change.

## 4. Steps

1. Create `packages/validation/test/proto-checks-vat-sum-tolerance.test.ts` with exactly:

```ts
import { parseLegalDate } from '@shoebox/domain';
import { describe, expect, it } from 'vitest';
import { type ProtoCheckInput, type ProtoCheckResult, runProtoChecks } from '../src/index';

// 0255: the vat_sum tolerance is 1.00 CZK (ADR-007), never 1.00 of a foreign currency. Synthetic values.
const TODAY = parseLegalDate('2026-10-18');

function input(currency: string, gross: string): ProtoCheckInput {
  return {
    supplier: { ico: '25596641', dic: 'CZ25596641' },
    dates: { issue_date: '2026-09-12', duzp: '2026-08-31', due_date: '2026-09-26' },
    currency,
    totals: { gross },
    vat_recap: [{ rate_pct: '21', base: '10711.44', vat: '2249.40' }], // sum 12960.84
  };
}

function vatSum(currency: string, gross: string): ProtoCheckResult | undefined {
  return runProtoChecks(input(currency, gross), { today: TODAY }).find((r) => r.id === 'vat_sum');
}

describe('vat_sum tolerance (0255)', () => {
  it('CZK keeps the 1.00 CZK band on both sides, inclusive', () => {
    expect(vatSum('CZK', '12961.84')?.severity).toBe('warn');
    expect(vatSum('CZK', '12959.84')?.severity).toBe('warn');
    expect(vatSum('CZK', '12961.85')?.severity).toBe('fail');
  });

  it('EUR gets the one-cent band, not 1.00 EUR', () => {
    expect(vatSum('EUR', '12960.84')?.severity).toBe('pass');
    expect(vatSum('EUR', '12960.85')?.severity).toBe('warn');
    expect(vatSum('EUR', '12960.83')?.severity).toBe('warn');
    expect(vatSum('EUR', '12961.00')).toMatchObject({
      severity: 'fail',
      key: 'proto.check.vat_sum.fail',
      params: { total: '12961.00', sum: '12960.84', diff: '0.16' },
    });
    expect(vatSum('EUR', '12961.84')?.severity).toBe('fail');
  });

  it('any other ISO currency behaves like EUR', () => {
    expect(vatSum('USD', '12960.85')?.severity).toBe('warn');
    expect(vatSum('USD', '12961.00')?.severity).toBe('fail');
  });

  it('an invalid currency still falls back to CZK and its 1.00 CZK band', () => {
    expect(vatSum('ZZZZ', '12961.84')?.severity).toBe('warn');
  });
});
```

   Run §6 command 1. Expected **before step 2**: FAIL in `EUR gets the one-cent band` and `any other ISO currency` (old code warns at 0.16 and 1.00); the CZK and fallback tests pass. Commit `0255 step 1`.

2. Edit `packages/validation/src/proto-checks/checks.ts`:
   a. Anchor `  roundingLineAllowed,` (import list). Insert directly above it the line `  ROUNDING_LINE_TOLERANCE_CZK,`.
   b. Anchor `  const tolerance = Money.parse('0.01', currency);`. Insert directly below it:

```ts
  // ADR-007: a printed-total gap up to 1.00 CZK is a rounding line (0255). Without a ČNB rate a
  // foreign gap cannot be proven ≤ 1.00 CZK, so it gets the one-cent band of the per-rate check.
  // TODO(decision-XX): foreign tolerance; alternatives 06 §2.2 validation.rounding.max_foreign
  // (0.05, not seeded yet) or 1.00 CZK converted at the ČNB rate (M03 docCzk).
  const sumTolerance = currency === CZK ? ROUNDING_LINE_TOLERANCE_CZK : tolerance;
```

   c. Anchor `    } else if (roundingLineAllowed(diff, Money.parse('1.00', currency))) {`. Replace that one line with:

```ts
    } else if (roundingLineAllowed(diff, sumTolerance)) {
```

   Run §6 commands 1-4. Expected: all pass. Commit `0255 step 2`.

## 5. Do not touch

`packages/domain/` (no rule seeds, no constant change), `packages/i18n/` (message keys unchanged), every existing test file, `checkVatPayer` and the per-rate `vat_rate_math` logic (0256 owns the rate lines), `backend/`, `testdata/`. Hard rules 1 (Money only, no float, no new tolerance literal), 2, 9, 10.

## 6. Commands

1. `pnpm --filter @shoebox/validation test -- proto-checks-vat-sum-tolerance 2>&1 | tail -30` → 4 passed.
2. `pnpm --filter @shoebox/validation test -- proto-checks 2>&1 | tail -30` → all passed (old proto-checks tests unchanged).
3. `pnpm --filter @shoebox/validation typecheck 2>&1 | tail -30` → no errors.
4. `pnpm eval --quick 2>&1 | tail -30` → same scores as on `main` (run it on `main` first if unsure). If it needs a key or cassette that is missing, write that in the report and go on.

## 7. Acceptance

- [ ] Step 1 commit fails on the old code (failing line pasted in the report).
- [ ] `grep -n "Money.parse('1.00'" packages/validation/src/proto-checks/checks.ts` → no hit.
- [ ] `grep -c "TODO(decision-XX)" packages/validation/src/proto-checks/checks.ts` → 1.
- [ ] `git diff --stat main` lists exactly the 2 files of §3; eval scores unchanged.

## 8. Stop and ask

Stop, and write the report, if:

- an excerpt is not found;
- a test fails twice, or a test the brief wrote seems wrong;
- `pnpm eval --quick` changes any score (paste the changed sample ids, do not tune);
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a new dependency seems needed;
- a file outside §3 needs a change;
- §5 would be touched;
- a step is unclear;
- you need push to `main`, merge, secrets, accounts or deploy (hand that to the owner with the exact command).

## 9. Report

Write `docs/tasks/0255-report.md` (600 tokens at most) and set `Status: review`. The report has:

1. The files changed (`git diff --stat`).
2. Each command, with the last 5 lines of its output.
3. §7 ticked.
4. Deviations, and `[verify]` findings with their source.
5. Questions (repeat the `TODO(decision-XX)` choice for the owner).
6. Owner steps left.

## Risk list (for the reviewer)

- `packages/validation/src/proto-checks/checks.ts`: CZK still uses exactly 1.00 CZK inclusive; non-CZK uses the 0.01 `tolerance` of the same currency; no `CurrencyMismatchError` path.

## Owner steps

1. Decide the foreign-currency tolerance (`TODO(decision-XX)` in `checks.ts`): keep one cent (default), 0.05 currency units (06 §2.2), or 1.00 CZK at the ČNB rate. Tell the orchestrator; it adds the D- id to 22 §A.
