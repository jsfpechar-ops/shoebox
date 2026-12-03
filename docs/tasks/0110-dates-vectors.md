# 0110: Legal-date and Prague-clock conformance vectors from TypeScript

Status: todo
Ticket: GO-DOM-01 | Depends on: none | Base commit: 0c9c758 | Branch: task/0110-dates-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Generate `testdata/dates-vectors-v1.json` from the existing TypeScript legal-date code (parse, add days, compare, "today in Prague"), plus a test that keeps the file in sync. The Go port (0111) must reproduce every vector, so every deadline and VAT period in Go starts from the same calendar dates as TypeScript.

## 2. Context

- Source of truth (read, never change): `packages/domain/src/dates/index.ts` exports `isLegalDate`, `parseLegalDate`, `compareLegalDates`, `addDays` (throws `RangeError` outside years 0001-9999), `pragueDateOf(instantMs)`.
- No TypeScript runner (`tsx`) is installed, so this brief does **not** use the 0101 script pattern. The builder lives under `packages/domain/test/vectors/`; the vitest test compares the committed file with the builder output, and with `UPDATE_VECTORS=1` it rewrites the file first. `packages/domain/package.json` stays unchanged.
- `test/vectors/serialize.ts` is shared: 0115, 0117 and 0119 import it. Write it exactly as below.
- Vector file format (exact):

```json
{
  "version": 1,
  "parse": [ {"input":"2026-10-19","valid":true} ],
  "addDays": [ {"date":"2026-10-18","days":1,"result":"2026-10-19"}, {"date":"9999-12-31","days":1,"error":"RangeError"} ],
  "compare": [ {"a":"2026-10-18","b":"2024-02-29","result":1} ],
  "prague": [ [1792360800000,"2026-10-19"] ]
}
```

`prague` items are `[epoch milliseconds, Prague calendar date]` pairs, kept compact because there are about 8 000 of them.

## 3. Files

| Path | Action | What |
|---|---|---|
| `packages/domain/test/vectors/serialize.ts` | create | shared writer and sync helper (full text in step 1) |
| `packages/domain/test/vectors/dates.ts` | create | `buildDatesVectors()` (full text in step 2) |
| `packages/domain/test/dates-vectors.test.ts` | create | sync test (full text in step 3) |
| `testdata/dates-vectors-v1.json` | create | generated in step 4, committed |

No other file may change.

## 4. Steps

1. Create `packages/domain/test/vectors/serialize.ts`:

```ts
// Shared by every conformance-vector builder (Go migration, briefs 0110-0121).
import { readFileSync, writeFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';

/** Absolute path of a file in the repo-root `testdata/` folder. */
export function vectorPath(name: string): string {
  return fileURLToPath(new URL(`../../../../testdata/${name}`, import.meta.url));
}

/** Stable JSON: one top-level object, every array item on its own line, so diffs stay readable. */
export function serializeVectors(v: Record<string, unknown>): string {
  const parts = Object.entries(v).map(([key, value]) => {
    const k = JSON.stringify(key);
    if (!Array.isArray(value)) return `  ${k}: ${JSON.stringify(value)}`;
    if (value.length === 0) return `  ${k}: []`;
    return `  ${k}: [\n${value.map((item) => `    ${JSON.stringify(item)}`).join(',\n')}\n  ]`;
  });
  return `{\n${parts.join(',\n')}\n}\n`;
}

/** Returns the committed file's text; with UPDATE_VECTORS=1 it first overwrites the file with `text`. */
export function syncVectorFile(name: string, text: string): string {
  const path = vectorPath(name);
  if (process.env.UPDATE_VECTORS === '1') writeFileSync(path, text);
  return readFileSync(path, 'utf8');
}
```

   Command: `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean.

2. Create `packages/domain/test/vectors/dates.ts`:

```ts
import {
  addDays,
  compareLegalDates,
  isLegalDate,
  parseLegalDate,
  pragueDateOf,
} from '../../src/index';

export type AddDaysVector =
  | { date: string; days: number; result: string }
  | { date: string; days: number; error: string };

export interface DatesVectors {
  version: 1;
  parse: { input: string; valid: boolean }[];
  addDays: AddDaysVector[];
  compare: { a: string; b: string; result: -1 | 0 | 1 }[];
  prague: [number, string][];
}

const PARSE_EXTRA = [
  '2026-10-19', '2024-02-29', '2000-02-29', '0001-01-01', '9999-12-31', '2026-02-29',
  '1900-02-29', '2100-02-29', '2026-04-31', '2026-13-01', '2026-00-10', '2026-10-00',
  '0000-01-01', '2026-1-01', '2026-10-1', '20261019', '2026/10/19', '19.10.2026',
  '2026-10-19T00:00', ' 2026-10-19', '2026-10-19 ', '2026-10-19\n', '-2026-10-19',
  '+2026-10-19', '10000-01-01', '2026-10-32', '2026-06-31', '',
];

// The first 8 are also used for the compare matrix.
const STARTS = [
  '2026-10-18', '2024-02-29', '1970-01-01', '2000-02-28', '2025-12-31', '2026-03-29',
  '2100-02-28', '1899-12-31', '0001-01-01', '0001-12-31', '1900-02-28', '1999-12-31',
  '2024-02-28', '2026-01-01', '2026-12-31', '9999-01-01', '9999-12-31',
];

const DELTAS = [
  -3652059, -3652058, -800000, -36525, -1000, -366, -365, -31, -1, 0, 1, 28, 29, 30, 31, 59,
  60, 365, 366, 1000, 20744, 36525, 800000, 3652058, 3652059,
];

const DAY_MS = 86_400_000;
// Before UTC midnight: 21:59:59.999, 22:00, 22:59:59.999, 23:00 (both Prague offsets).
const BEFORE_MIDNIGHT = [7_200_001, 7_200_000, 3_600_001, 3_600_000];

/** 00:00Z of the last Sunday of a month (monthIndex0: 0 = January). */
function lastSundayUtc(year: number, monthIndex0: number): number {
  const last = new Date(Date.UTC(year, monthIndex0 + 1, 0));
  return Date.UTC(year, monthIndex0, last.getUTCDate() - last.getUTCDay());
}

const pad2 = (n: number): string => String(n).padStart(2, '0');

export function buildDatesVectors(): DatesVectors {
  const parse: DatesVectors['parse'] = [];
  for (const input of PARSE_EXTRA) parse.push({ input, valid: isLegalDate(input) });
  for (const year of ['2024', '2026']) {
    for (let m = 1; m <= 12; m++) {
      for (let day = 0; day <= 32; day++) {
        const input = `${year}-${pad2(m)}-${pad2(day)}`;
        parse.push({ input, valid: isLegalDate(input) });
      }
    }
  }

  const add: AddDaysVector[] = [];
  for (const date of STARTS) {
    for (const days of DELTAS) {
      try {
        add.push({ date, days, result: addDays(parseLegalDate(date), days) });
      } catch (e) {
        add.push({ date, days, error: (e as Error).name });
      }
    }
  }

  const compare: DatesVectors['compare'] = [];
  for (const a of STARTS.slice(0, 8)) {
    for (const b of STARTS.slice(0, 8)) {
      compare.push({ a, b, result: compareLegalDates(parseLegalDate(a), parseLegalDate(b)) });
    }
  }

  const prague: [number, string][] = [];
  const push = (ms: number): void => {
    prague.push([ms, pragueDateOf(ms)]);
  };
  for (let ms = Date.UTC(2024, 0, 1); ms <= Date.UTC(2028, 11, 31); ms += DAY_MS) {
    for (const back of BEFORE_MIDNIGHT) push(ms - back);
  }
  for (let year = 1980; year <= 2100; year++) {
    push(Date.UTC(year, 0, 1) - 3_600_001);
    push(Date.UTC(year, 0, 1) - 3_600_000);
  }
  for (let year = 1997; year <= 2037; year++) {
    for (const month of [2, 9]) {
      const sunday = lastSundayUtc(year, month);
      for (const offset of [-1, 0, 1]) {
        const midnight = sunday + (offset + 1) * DAY_MS;
        for (const back of BEFORE_MIDNIGHT) push(midnight - back);
      }
    }
  }

  return { version: 1, parse, addDays: add, compare, prague };
}
```

   Command: `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean.

3. Create `packages/domain/test/dates-vectors.test.ts` (do not edit it afterwards):

```ts
import { describe, expect, it } from 'vitest';
import { buildDatesVectors } from './vectors/dates';
import { serializeVectors, syncVectorFile } from './vectors/serialize';

const FILE = 'dates-vectors-v1.json';

describe('dates conformance vectors', () => {
  const vectors = buildDatesVectors();
  const text = serializeVectors({ ...vectors });

  it('the committed file equals the builder output (UPDATE_VECTORS=1 regenerates it)', () => {
    expect(syncVectorFile(FILE, text) === text).toBe(true);
  });

  it('covers every group with enough cases', () => {
    expect(vectors.parse.length).toBeGreaterThanOrEqual(800);
    expect(vectors.addDays.length).toBe(17 * 25);
    expect(vectors.compare.length).toBe(64);
    expect(vectors.prague.length).toBeGreaterThanOrEqual(8000);
    expect(vectors.parse.some((v) => v.valid)).toBe(true);
    expect(vectors.parse.some((v) => !v.valid)).toBe(true);
    expect(vectors.addDays.some((v) => 'error' in v)).toBe(true);
  });

  it('pins two known answers', () => {
    expect(vectors.prague).toContainEqual([1792360800000, '2026-10-19']);
    expect(vectors.addDays).toContainEqual({ date: '0001-01-01', days: 3652058, result: '9999-12-31' });
  });
});
```

   (`syncVectorFile(...) === text` keeps a mismatch from printing a 300 KB diff.)

4. Generate the file once: `UPDATE_VECTORS=1 pnpm --filter @shoebox/domain test -- dates-vectors 2>&1 | tail -30` → 3 passed. Check `ls -l testdata/dates-vectors-v1.json` (expect 200-400 KB) and `head -c 300 testdata/dates-vectors-v1.json`.

5. Run §6 without the variable.

## 5. Do not touch

`packages/domain/src/`, `packages/domain/package.json`, every existing test. No new dependency (rule 7). Vectors hold dates only, no personal data (rule 4).

## 6. Commands

- `pnpm --filter @shoebox/domain test -- dates-vectors 2>&1 | tail -30` → 3 passed
- `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean
- Sync proof: change one date in the JSON by hand, rerun the first command (expect 1 failed), then `git checkout testdata/dates-vectors-v1.json`.

## 7. Acceptance

- [ ] `testdata/dates-vectors-v1.json` exists, starts with `{\n  "version": 1,`, holds ≥ 800 parse, 425 addDays, 64 compare, ≥ 8000 prague vectors
- [ ] the test passes without `UPDATE_VECTORS`, and fails after a hand edit of the JSON (tried once, reverted)
- [ ] `git diff --stat` lists only the four files in §3

## 8. Stop and ask

Stop, and write the report, if:

- a function named in §2 does not exist or has another signature;
- typecheck fails on the code given here twice (paste the error; do not redesign the builder);
- a test fails twice, or a test the brief wrote seems wrong;
- you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md);
- a new dependency seems needed, or a file outside §3 needs a change;
- you need push to `main`, merge, secrets, accounts or deploy.

## 9. Report

Write `docs/tasks/0110-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, the vector counts per group and the file size.

## Risk list (for the reviewer)

`testdata/dates-vectors-v1.json` (the date truth every Go deadline builds on), `packages/domain/test/vectors/serialize.ts` (shared by later vector briefs).

## Owner steps

None.
