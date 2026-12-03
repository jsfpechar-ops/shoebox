# 0256: A VAT rate is listed only if it equals a legal rate exactly; VAT is computed at that rate (TypeScript, before the Go vectors)

Status: todo
Ticket: GO-PRE-03 | Depends on: none (run after 0255, same file) | Base commit: 7d3477a | Branch: task/0256-ts-vat-rate-exact | PR base: main
Executor: Opus 5.5 (reason: critical, money/tax: VAT per rate) | Fits one session: 30 tool calls, 60k tokens
Risk: HIGH

## 1. Objective

The `vat_rate_math` check accepts a printed rate only when it is equal in value to a rate from `vat.rates` (`21` = `21.0` = `21.00`), and computes the expected VAT at that listed rate. Today `21.004` is rounded to `21.00`, accepted as the 21 % rate, and the VAT is then computed at 21.004 %: the check and the math use two different numbers.

## 2. Context

- **Order (owner, 2026-12-03):** land this **before 0130-0134** (TypeScript conformance vectors). Otherwise `testdata/validation-vectors-v1.json` freezes the rounding (0133's case `vat: rate 21.004 keys to 21`) and Go 0137 copies it. If a vector file already exists when this merges, regenerate it (`UPDATE_VECTORS=1 …`, 0133 §4) in a follow-up PR. Run after 0255 (both edit `checks.ts`; anchors do not overlap).
- **Behaviour chosen:** reject non-listed rates (the existing `unknown_rate` warning, same as for `15`), never normalise by rounding. The legal list comes only from `packages/domain/rules` key `vat.rates` (06 §2.1: `{standard: 21, reduced: 12}`) plus `0`, as `allowedRates()` already builds it. No rate literal is added (AGENTS hard rule 1).
- Current code, `packages/validation/src/proto-checks/checks.ts` (verbatim):

```ts
function rateKey(rate: string): string {
  return Money.parse(rate, CZK).toFixed2();
}
```

```ts
  const allowedKeys = allowed.rates.map(rateKey);
```

```ts
    if (!allowedKeys.includes(rateKey(line.rate_pct))) {
```

```ts
    const expected = vatForRate(base, line.rate_pct);
```

  Before these lines `rate_pct` has passed `/^\d+(\.\d+)?$/`, so `Money.parse(rate, CZK)` cannot throw. `allowed.rates` is `['0', String(rates.reduced), String(rates.standard)]`. `Money#equals(other)` is exact decimal equality (28 digits, no rounding). `params.rate` keeps the printed `line.rate_pct` (unchanged UI text).
- Existing tests in `proto-checks.test.ts` and `proto-checks-v3.test.ts` must pass unchanged (they use `21`, `12`, `15`, `0`).

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/validation/test/proto-checks-rate-precision.test.ts | create | full text in step 1 |
| packages/validation/src/proto-checks/checks.ts | edit | exact rate match (step 2) |

No other file may change.

## 4. Steps

1. Create `packages/validation/test/proto-checks-rate-precision.test.ts` with exactly:

```ts
import { parseLegalDate } from '@shoebox/domain';
import { describe, expect, it } from 'vitest';
import { type ProtoCheckInput, type ProtoCheckResult, runProtoChecks } from '../src/index';

// 0256: a rate is listed only if equal in value to vat.rates (or 0); VAT is computed at that rate.
const TODAY = parseLegalDate('2026-10-18');

function rateMath(rate_pct: string, base: string, vat: string): ProtoCheckResult | undefined {
  const input: ProtoCheckInput = {
    supplier: { ico: '25596641', dic: 'CZ25596641' },
    dates: { issue_date: '2026-09-12', duzp: '2026-08-31', due_date: '2026-09-26' },
    currency: 'CZK',
    totals: { gross: null },
    vat_recap: [{ rate_pct, base, vat }],
  };
  return runProtoChecks(input, { today: TODAY }).find((r) => r.id === 'vat_rate_math');
}

describe('vat_rate_math rate precision (0256)', () => {
  it('21.004 is not 21 %: unknown rate, not a pass at 21.004 %', () => {
    expect(rateMath('21.004', '1000.00', '210.04')).toEqual({
      id: 'vat_rate_math',
      severity: 'warn',
      key: 'proto.check.vat_rate_math.unknown_rate',
      params: { rate: '21.004', date: '2026-09-12' },
    });
  });

  it('21.004 with VAT printed at 21 % is unknown, not a fail computed at 21.004 %', () => {
    expect(rateMath('21.004', '100000.00', '21000.00')?.key).toBe(
      'proto.check.vat_rate_math.unknown_rate',
    );
  });

  it('a rate that rounds up to a listed rate is unknown too', () => {
    expect(rateMath('20.995', '1000.00', '209.95')?.key).toBe(
      'proto.check.vat_rate_math.unknown_rate',
    );
    expect(rateMath('11.999', '1000.00', '120.00')?.key).toBe(
      'proto.check.vat_rate_math.unknown_rate',
    );
  });

  it('equal spellings of a listed rate are accepted and computed at the listed rate', () => {
    expect(rateMath('21.00', '96.66', '20.30')).toEqual({
      id: 'vat_rate_math',
      severity: 'pass',
      key: 'proto.check.vat_rate_math.pass',
      params: { rate: '21.00', base: '96.66', vat: '20.30', expected: '20.30' },
    });
    expect(rateMath('12.0', '100.00', '12.00')?.severity).toBe('pass');
    expect(rateMath('0.000', '90.00', '0.00')?.severity).toBe('pass');
    expect(rateMath('021', '1000.00', '210.00')?.severity).toBe('pass');
  });
});
```

   Run §6 command 1. Expected **before step 2**: the first three tests FAIL (old code: `pass`, `fail`, `pass`); the fourth passes. Commit `0256 step 1`.

2. Edit `packages/validation/src/proto-checks/checks.ts`:
   a. Replace the whole `rateKey` function (3 lines, anchor `function rateKey(rate: string): string {`) with:

```ts
/** The listed rate equal in value to `rate` ('21' = '21.00'), or null; exact, never rounded (0256). */
function listedRate(rate: string, listed: readonly string[]): string | null {
  const value = Money.parse(rate, CZK);
  return listed.find((candidate) => Money.parse(candidate, CZK).equals(value)) ?? null;
}
```

   b. Delete the line `  const allowedKeys = allowed.rates.map(rateKey);`.
   c. Replace the line `    if (!allowedKeys.includes(rateKey(line.rate_pct))) {` with:

```ts
    const rate = listedRate(line.rate_pct, allowed.rates);
    if (rate === null) {
```

   d. Replace the line `    const expected = vatForRate(base, line.rate_pct);` with:

```ts
    const expected = vatForRate(base, rate);
```

   Run §6 commands 1-4. Expected: all pass. Commit `0256 step 2`.

## 5. Do not touch

`packages/domain/` (rules and `vatForRate` unchanged), `packages/i18n/`, every existing test file, the `vat_sum` lines (0255), `params.rate` (stays the printed value), `backend/`, `testdata/`. Hard rules 1 (no rate literal outside rules, Money only), 2, 9.

## 6. Commands

1. `pnpm --filter @shoebox/validation test -- proto-checks-rate-precision 2>&1 | tail -30` → 4 passed.
2. `pnpm --filter @shoebox/validation test -- proto-checks 2>&1 | tail -30` → all passed.
3. `pnpm --filter @shoebox/validation typecheck 2>&1 | tail -30` → no errors.
4. `pnpm eval --quick 2>&1 | tail -30` → same scores as on `main`. If it needs a key or cassette that is missing, write that in the report and go on.

## 7. Acceptance

- [ ] Step 1 commit fails on the old code (failing lines pasted in the report).
- [ ] `grep -n "rateKey" packages/validation/src/proto-checks/checks.ts` → no hit (no rounding of a rate is left).
- [ ] `grep -n "vatForRate(base, line.rate_pct)" packages/validation/src/proto-checks/checks.ts` → no hit.
- [ ] `git diff --stat main` lists exactly the 2 files of §3; eval scores unchanged.

## 8. Stop and ask

Stop, and write the report, if:

- an excerpt is not found;
- a test fails twice, or a test the brief wrote seems wrong;
- `pnpm eval --quick` changes any score (a golden sample printed an odd rate: list it, do not tune);
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a new dependency seems needed;
- a file outside §3 needs a change;
- §5 would be touched;
- a step is unclear;
- you need push to `main`, merge, secrets, accounts or deploy (hand that to the owner with the exact command).

## 9. Report

Write `docs/tasks/0256-report.md` (600 tokens at most) and set `Status: review`. The report has:

1. The files changed (`git diff --stat`).
2. Each command, with the last 5 lines of its output.
3. §7 ticked.
4. Deviations, and `[verify]` findings with their source.
5. Questions.
6. Owner steps left.

## Risk list (for the reviewer)

- `packages/validation/src/proto-checks/checks.ts`: `vatForRate` receives the listed rate string from `vat.rates`, never the printed one; the match is exact (`equals`), no `toFixed2` on a rate.

## Owner steps

None.
