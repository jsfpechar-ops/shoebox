# 0119: Holiday, working-day and deadline conformance vectors from TypeScript

Status: todo
Ticket: GO-DOM-10 | Depends on: 0110 | Base commit: 0c9c758 | Branch: task/0119-deadlines-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Generate `testdata/overview-deadlines-vectors-v1.json` from the TypeScript Czech holidays, working days, date shifting and upcoming deadlines (VAT return, control statement, paušální daň advance, social and health advances, income tax return), plus a sync test. The Go ports (0120, 0121) must produce every due date and amount exactly, because a deadline one day late is a penalty for the user.

## 2. Context

- Source of truth (read, never change): `packages/domain/src/overview/deadlines.ts`: `czHolidays(year, rules)`, `isCzWorkingDay(date, rules)`, `shiftDate(date, policy, rules)`, `upcomingDeadlines(profile, asOf, rules, windowDays = 60)`, `DeadlineProfile { vatStatus, vatPeriod: monthly|quarterly|null, taxRegime, pausalDanBand: 1|2|3|null, insuranceSelfPaid }`. Rules come from `createCzRules()` (`packages/domain/src/rules/index.ts`).
- Rule data has no year before 2025, so anything that reads rules for 2024 throws (`RuleMissingError`); those cases are recorded as errors on purpose, and Go must error in the same cases.
- Shared helpers from 0110: `packages/domain/test/vectors/serialize.ts`.
- Compact formats (the file would be several MB otherwise):
  - `workingDays`: `[date, isWorkingDay]`
  - `shifts`: `[date, shiftedForward, shiftedBackward]`
  - each deadline: one string `kind|periodStart|periodEnd|legalDue|due|amount|amountIsMinimum|holidaysMissing`, amount = `Money.toString()` or `null`, booleans `true`/`false`.
- File format: `{ "version": 1, "holidays": [ {year, dates, movableMissing} | {year, error} ], "workingDays": [...], "shifts": [...], "deadlines": [ {profile, asOf, windowDays, deadlines: [string]} | {profile, asOf, windowDays, error} ] }`.

## 3. Files

| Path | Action | What |
|---|---|---|
| `packages/domain/test/vectors/overview-deadlines.ts` | create | `buildDeadlinesVectors()` (full text in step 1) |
| `packages/domain/test/overview-deadlines-vectors.test.ts` | create | sync test (full text in step 2) |
| `testdata/overview-deadlines-vectors-v1.json` | create | generated in step 3, committed |

No other file may change.

## 4. Steps

1. Create `packages/domain/test/vectors/overview-deadlines.ts`:

```ts
import { addDays, type LegalDate, parseLegalDate } from '../../src/dates/index';
import {
  czHolidays,
  type Deadline,
  type DeadlineProfile,
  isCzWorkingDay,
  shiftDate,
  upcomingDeadlines,
} from '../../src/overview/deadlines';
import { createCzRules } from '../../src/rules/index';

export type HolidayVector =
  | { year: number; dates: string[]; movableMissing: boolean }
  | { year: number; error: string };
export interface DeadlineCase {
  profile: DeadlineProfile;
  asOf: string;
  windowDays: number;
}
export type DeadlineVector = DeadlineCase & ({ deadlines: string[] } | { error: string });
export interface DeadlinesVectors {
  version: 1;
  holidays: HolidayVector[];
  workingDays: [string, boolean][];
  shifts: [string, string, string][];
  deadlines: DeadlineVector[];
}

function p(
  vatStatus: DeadlineProfile['vatStatus'],
  vatPeriod: DeadlineProfile['vatPeriod'],
  taxRegime: DeadlineProfile['taxRegime'],
  pausalDanBand: DeadlineProfile['pausalDanBand'],
  insuranceSelfPaid: boolean,
): DeadlineProfile {
  return { vatStatus, vatPeriod, taxRegime, pausalDanBand, insuranceSelfPaid };
}

const PROFILES: DeadlineProfile[] = [
  p('neplatce', null, 'danova_evidence', null, false),
  p('neplatce', null, 'danova_evidence', null, true),
  p('platce', 'monthly', 'danova_evidence', null, true),
  p('platce', 'quarterly', 'danova_evidence', null, false),
  p('platce', null, 'pausalni_vydaje', null, true),
  p('platce', 'quarterly', 'pausalni_vydaje', null, true),
  p('identifikovana_osoba', 'monthly', 'danova_evidence', null, false),
  p('neplatce', null, 'pausalni_dan', 1, true),
  p('neplatce', null, 'pausalni_dan', 2, false),
  p('neplatce', null, 'pausalni_dan', 3, true),
  p('neplatce', null, 'pausalni_dan', null, false),
  p('platce', 'monthly', 'pausalni_dan', 2, true),
  p('neplatce', null, 'ucetnictvi', null, true),
  p('platce', 'quarterly', 'ucetnictvi', null, true),
  p('neplatce', null, 'pausalni_vydaje', null, false),
  p('identifikovana_osoba', 'quarterly', 'pausalni_vydaje', null, true),
];

function each(from: string, to: string, step: number, f: (x: LegalDate) => void): void {
  for (let x = parseLegalDate(from); x <= to; x = addDays(x, step)) f(x);
}

function encode(x: Deadline): string {
  return [
    x.kind,
    x.periodStart,
    x.periodEnd,
    x.legalDue,
    x.due,
    x.amount === null ? 'null' : x.amount.toString(),
    String(x.amountIsMinimum),
    String(x.holidaysMissing),
  ].join('|');
}

export function buildDeadlinesVectors(): DeadlinesVectors {
  const rules = createCzRules();

  const holidays: HolidayVector[] = [];
  for (let year = 2024; year <= 2031; year++) {
    try {
      const h = czHolidays(year, rules);
      holidays.push({ year, dates: [...h.dates].sort(), movableMissing: h.movableMissing });
    } catch (e) {
      holidays.push({ year, error: (e as Error).name });
    }
  }

  const workingDays: [string, boolean][] = [];
  each('2025-01-01', '2027-12-31', 1, (x) => workingDays.push([x, isCzWorkingDay(x, rules)]));

  const shifts: [string, string, string][] = [];
  each('2025-01-02', '2026-12-31', 1, (x) =>
    shifts.push([x, shiftDate(x, 'next_working_day', rules), shiftDate(x, 'previous_working_day', rules)]),
  );

  const cases: DeadlineCase[] = [];
  for (const profile of PROFILES) {
    each('2025-01-06', '2026-12-31', 10, (x) => cases.push({ profile, asOf: x, windowDays: 60 }));
    for (const asOf of ['2026-10-25', '2026-03-15', '2025-12-20']) {
      for (const windowDays of [0, 1, 120]) cases.push({ profile, asOf, windowDays });
    }
  }
  const deadlines = cases.map((c): DeadlineVector => {
    try {
      const list = upcomingDeadlines(c.profile, parseLegalDate(c.asOf), rules, c.windowDays);
      return { ...c, deadlines: list.map(encode) };
    } catch (e) {
      return { ...c, error: (e as Error).name };
    }
  });

  return { version: 1, holidays, workingDays, shifts, deadlines };
}
```

   Command: `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean.

2. Create `packages/domain/test/overview-deadlines-vectors.test.ts` (do not edit it afterwards):

```ts
import { describe, expect, it } from 'vitest';
import { buildDeadlinesVectors } from './vectors/overview-deadlines';
import { serializeVectors, syncVectorFile } from './vectors/serialize';

const FILE = 'overview-deadlines-vectors-v1.json';

describe('holiday and deadline conformance vectors', () => {
  const vectors = buildDeadlinesVectors();
  const text = serializeVectors({ ...vectors });

  it('the committed file equals the builder output (UPDATE_VECTORS=1 regenerates it)', () => {
    expect(syncVectorFile(FILE, text) === text).toBe(true);
  });

  it('covers every group', () => {
    expect(vectors.holidays).toHaveLength(8);
    expect(vectors.holidays[0]).toHaveProperty('error');
    expect(vectors.holidays[7]).toMatchObject({ year: 2031, movableMissing: true });
    expect(vectors.workingDays).toHaveLength(1095);
    expect(vectors.shifts).toHaveLength(729);
    expect(vectors.deadlines.length).toBeGreaterThanOrEqual(1200);
    const kinds = new Set(
      vectors.deadlines.flatMap((v) => ('deadlines' in v ? v.deadlines.map((x) => x.split('|')[0]) : [])),
    );
    expect([...kinds].sort()).toEqual(['dap', 'health_advance', 'kh', 'pausalni_dan_advance', 'social_advance', 'vat_return']);
    expect(vectors.deadlines.some((v) => 'error' in v)).toBe(true);
    expect(text.length).toBeLessThan(1_500_000);
  });

  it('pins the unit-test answers', () => {
    const hit = vectors.deadlines.find(
      (v) => v.asOf === '2026-03-15' && v.windowDays === 120 && v.profile.taxRegime === 'danova_evidence' && !v.profile.insuranceSelfPaid && v.profile.vatStatus === 'neplatce',
    );
    expect(hit && 'deadlines' in hit ? hit.deadlines : null).toContain('dap|2025-01-01|2025-12-31|2026-05-01|2026-05-04|null|false|false');
    expect(vectors.shifts).toContainEqual(['2026-12-26', '2026-12-28', '2026-12-23']);
  });
});
```

3. Generate: `UPDATE_VECTORS=1 pnpm --filter @shoebox/domain test -- overview-deadlines-vectors 2>&1 | tail -30` → 3 passed. Check `ls -l testdata/overview-deadlines-vectors-v1.json` and `grep -c '"error"' testdata/overview-deadlines-vectors-v1.json`.

4. Run §6 without the variable.

## 5. Do not touch

`packages/domain/src/` (including `rules/cz/deadlines.ts`: no law change), `packages/domain/package.json`, `packages/domain/test/vectors/serialize.ts`, every existing test. No dependency.

## 6. Commands

- `pnpm --filter @shoebox/domain test -- overview-deadlines 2>&1 | tail -30` → the old unit test and the new one pass
- `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean
- Sync proof: change one due date in the JSON by hand, rerun the first command (expect 1 failed), then `git checkout testdata/overview-deadlines-vectors-v1.json`.

## 7. Acceptance

- [ ] 8 holiday, 1095 working-day, 729 shift and ≥ 1200 deadline vectors; all six deadline kinds present; at least one error vector (2024 rules)
- [ ] the test fails after a hand edit of the JSON (tried once, reverted); only the three §3 files changed

## 8. Stop and ask

Stop, and write the report, if:

- `serialize.ts` from 0110 is missing;
- the "pins" test fails: report what TypeScript returned, do not change the test (`2026-12-23` assumes 24-26 Dec are holidays and 2026-12-26 is a Saturday);
- typecheck fails twice; a file outside §3 needs a change;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0119-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts per group, error count and file size.

## Risk list (for the reviewer)

`testdata/overview-deadlines-vectors-v1.json` (legal due dates and insurance minimums).

## Owner steps

None.
