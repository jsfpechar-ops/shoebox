# 0117: Limit-meter conformance vectors from TypeScript

Status: todo
Ticket: GO-DOM-08 | Depends on: 0110 | Base commit: 0c9c758 | Branch: task/0117-meters-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Generate `testdata/overview-meters-vectors-v1.json` from the TypeScript limit meters (`meterLevel`, `computeLimitMeters`: VAT registration, paušální daň band and eligibility, paušální výdaje cap) over every profile shape, several income levels and two rule years, plus a sync test. The Go port (0118) must give the same limit, percent, level and hint for every vector.

## 2. Context

- Source of truth (read, never change): `packages/domain/src/overview/meters.ts`: `meterLevel(current, limit, extraWarn?)`, `computeLimitMeters(profile, { incomeYtd, turnoverYtd }, rulesAt)`, `MeterProfile { vatStatus, taxRegime, pausalRate: 80|60|40|30|null, pausalDanBand: 1|2|3|null }`. `rulesAt` is `createCzRules().at(parseLegalDate(date))` (`packages/domain/src/rules/index.ts`).
- Shared helpers from 0110: `packages/domain/test/vectors/serialize.ts`.
- Money values are recorded with `toString()`; `percent` is the integer TS computes; `hint` is `null` or `'set_activity_type'`. A throwing case is recorded as `error: <Error.name>`.
- File format: `{ "version": 1, "levels": [ {current, limit, extraWarn, level} ], "meters": [ {date, profile, incomeYtd, turnoverYtd, meters: [ {id, current, limit, percent, level, hint} ] | error} ] }`.
- Rule years: 2025 data covers 2025-01-01..2025-12-31, 2026 data starts 2026-01-01; the vectors use `2025-06-30` and `2026-10-25`.

## 3. Files

| Path | Action | What |
|---|---|---|
| `packages/domain/test/vectors/overview-meters.ts` | create | `buildMetersVectors()` (full text in step 1) |
| `packages/domain/test/overview-meters-vectors.test.ts` | create | sync test (full text in step 2) |
| `testdata/overview-meters-vectors-v1.json` | create | generated in step 3, committed |

No other file may change.

## 4. Steps

1. Create `packages/domain/test/vectors/overview-meters.ts`:

```ts
import { parseLegalDate } from '../../src/dates/index';
import { TAX_REGIME_VALUES, VAT_STATUS_VALUES } from '../../src/enums/index';
import { Money } from '../../src/money/index';
import { computeLimitMeters, type LimitMeter, type MeterProfile, meterLevel } from '../../src/overview/meters';
import { createCzRules } from '../../src/rules/index';

export interface LevelVector {
  current: string;
  limit: string;
  extraWarn: boolean;
  level: string;
}
export interface MeterOut {
  id: string;
  current: string;
  limit: string;
  percent: number;
  level: string;
  hint: string | null;
}
export interface MetersCase {
  date: string;
  profile: MeterProfile;
  incomeYtd: string;
  turnoverYtd: string;
}
export type MetersVector = MetersCase & ({ meters: MeterOut[] } | { error: string });
export interface MetersVectors {
  version: 1;
  levels: LevelVector[];
  meters: MetersVector[];
}

const czk = (s: string): Money => Money.parse(s, 'CZK');
const RATES = [null, 80, 60, 40, 30] as const;
const BANDS = [null, 1, 2, 3] as const;
const TOTALS: [string, string][] = [
  ['0', '0'],
  ['950000', '950000'],
  ['1400000', '1640000'],
  ['1999999.99', '2536500.01'],
  ['-5000.5', '-5000.5'],
];
const DATES = ['2025-06-30', '2026-10-25'];

function profiles(): MeterProfile[] {
  const out: MeterProfile[] = [];
  for (const vatStatus of VAT_STATUS_VALUES) {
    for (const taxRegime of TAX_REGIME_VALUES) {
      if (taxRegime === 'pausalni_dan') {
        for (const pausalRate of RATES) {
          for (const pausalDanBand of BANDS) out.push({ vatStatus, taxRegime, pausalRate, pausalDanBand });
        }
      } else if (taxRegime === 'pausalni_vydaje') {
        for (const pausalRate of RATES) out.push({ vatStatus, taxRegime, pausalRate, pausalDanBand: null });
      } else {
        out.push({ vatStatus, taxRegime, pausalRate: null, pausalDanBand: null });
        out.push({ vatStatus, taxRegime, pausalRate: 60, pausalDanBand: 2 });
      }
    }
  }
  return out;
}

function meterOut(m: LimitMeter): MeterOut {
  return {
    id: m.id,
    current: m.current.toString(),
    limit: m.limit.toString(),
    percent: m.percent,
    level: m.level,
    hint: m.hint,
  };
}

export function buildMetersVectors(): MetersVectors {
  const levels: LevelVector[] = [];
  const currents = ['-1', '0', '10', '799.99', '800', '949.99', '950', '999.99', '1000', '1000.01'];
  for (const current of currents) {
    for (const limit of ['1000', '2000000', '3333333.33']) {
      for (const extraWarn of [false, true]) {
        levels.push({ current, limit, extraWarn, level: meterLevel(czk(current), czk(limit), extraWarn) });
      }
    }
  }

  const rules = createCzRules();
  const meters: MetersVector[] = [];
  for (const date of DATES) {
    const at = rules.at(parseLegalDate(date));
    for (const profile of profiles()) {
      for (const [incomeYtd, turnoverYtd] of TOTALS) {
        const c: MetersCase = { date, profile, incomeYtd, turnoverYtd };
        try {
          const list = computeLimitMeters(profile, { incomeYtd: czk(incomeYtd), turnoverYtd: czk(turnoverYtd) }, at);
          meters.push({ ...c, meters: list.map(meterOut) });
        } catch (e) {
          meters.push({ ...c, error: (e as Error).name });
        }
      }
    }
  }
  return { version: 1, levels, meters };
}
```

   Command: `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean.

2. Create `packages/domain/test/overview-meters-vectors.test.ts` (do not edit it afterwards):

```ts
import { describe, expect, it } from 'vitest';
import { buildMetersVectors } from './vectors/overview-meters';
import { serializeVectors, syncVectorFile } from './vectors/serialize';

const FILE = 'overview-meters-vectors-v1.json';

describe('limit meter conformance vectors', () => {
  const vectors = buildMetersVectors();
  const text = serializeVectors({ ...vectors });

  it('the committed file equals the builder output (UPDATE_VECTORS=1 regenerates it)', () => {
    expect(syncVectorFile(FILE, text) === text).toBe(true);
  });

  it('covers every profile shape, both years and every meter id', () => {
    expect(vectors.levels).toHaveLength(60);
    expect(vectors.meters).toHaveLength(2 * 87 * 5);
    const ids = new Set(vectors.meters.flatMap((v) => ('meters' in v ? v.meters.map((m) => m.id) : [])));
    expect([...ids].sort()).toEqual([
      'pausalni_dan_band',
      'pausalni_dan_eligibility',
      'pausalni_vydaje_cap',
      'vat_calendar_year',
      'vat_immediate',
    ]);
    expect(vectors.meters.some((v) => 'meters' in v && v.meters.some((m) => m.percent < 0))).toBe(true);
    expect(text.length).toBeLessThan(1_000_000);
  });

  it('pins the unit-test answer for a 60 % flat-rate cap', () => {
    const hit = vectors.meters.find(
      (v) =>
        v.date === '2026-10-25' &&
        v.profile.taxRegime === 'pausalni_vydaje' &&
        v.profile.pausalRate === 60 &&
        v.incomeYtd === '1999999.99',
    );
    const cap = hit && 'meters' in hit ? hit.meters.find((m) => m.id === 'pausalni_vydaje_cap') : undefined;
    expect(cap?.limit).toBe('2000000');
    expect(cap?.percent).toBe(99);
    expect(cap?.level).toBe('alert');
  });
});
```

3. Generate: `UPDATE_VECTORS=1 pnpm --filter @shoebox/domain test -- overview-meters-vectors 2>&1 | tail -30` → 3 passed. Check `ls -l testdata/overview-meters-vectors-v1.json` and `grep -c '"error"' testdata/overview-meters-vectors-v1.json` (write the count in the report; 0 is fine).

4. Run §6 without the variable.

## 5. Do not touch

`packages/domain/src/`, `packages/domain/package.json`, `packages/domain/test/vectors/serialize.ts`, every existing test. No dependency.

## 6. Commands

- `pnpm --filter @shoebox/domain test -- overview-meters 2>&1 | tail -30` → the old unit test and the new one pass
- `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean
- Sync proof: change one `"percent"` in the JSON by hand, rerun the first command (expect 1 failed), then `git checkout testdata/overview-meters-vectors-v1.json`.

## 7. Acceptance

- [ ] 60 level vectors and 870 meter vectors, all five meter ids present, at least one negative percent
- [ ] the test fails after a hand edit of the JSON (tried once, reverted); only the three §3 files changed

## 8. Stop and ask

Stop, and write the report, if:

- `serialize.ts` from 0110 is missing, or `createCzRules().at` does not accept a `LegalDate`;
- the count or "pins" test fails: report the actual numbers, do not change the test;
- typecheck fails twice; a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0117-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts, error count and file size.

## Risk list (for the reviewer)

`testdata/overview-meters-vectors-v1.json` (VAT-registration and flat-tax limit truth).

## Owner steps

None.
