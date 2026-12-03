# 0132: Validation conformance vectors, part 1 (framework, identifiers, dates, paid)

Status: todo
Ticket: GO-05 | Depends on: none | Base commit: 0c9c758 | Branch: task/0132-validation-vectors-base | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create the generator for `testdata/validation-vectors-v1.json`: fixed check inputs run through the TypeScript `runProtoChecks`, with the results recorded, so the Go port of `packages/validation` (0135–0143) can replay them. This part adds the framework and the identifier, date and paid cases; 0133 and 0134 add the rest.

## 2. Context

- `packages/validation` is the deterministic gate (AGENTS.md rule 2): AI output reaches `ready` only when these checks do not block. The Go port must give the same results, so the vectors are its acceptance test.
- Public API used (from `packages/validation/src/index.ts`, do not change `src/`): `runProtoChecks(input, { today, org? })`, `icoChecksumValid`, `DIC_CZ_RE`, `FOREIGN_VAT_ID_RE`, `parseProtoOrg`, `checkInputFromFields`, `validationRowsOf`, types `ProtoCheckInput`, `ProtoCheckResult`, `ProtoOrg`. `parseLegalDate` comes from `@shoebox/domain`.
- Pattern (no script runner): the vitest test builds the vectors; `UPDATE_VECTORS=1` writes the file, otherwise it compares byte for byte.
- Case files live under `packages/validation/test/vectors/` (test code, not shipped). `families.ts` is the one list later briefs edit.
- Synthetic values only (hard rule 4). `25596641`, `00006947`, `27082440`, `21737959` are valid IČO checksums used by the existing tests.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/validation/test/vectors/base.ts | create | shared types and `base()` |
| packages/validation/test/vectors/identifiers.ts | create | IČO/DIČ samples and cases |
| packages/validation/test/vectors/dates.ts | create | date cases |
| packages/validation/test/vectors/paid.ts | create | paid cases |
| packages/validation/test/vectors/families.ts | create | the list of families |
| packages/validation/test/vectors/build.ts | create | `buildValidationVectors()` |
| packages/validation/test/validation-vectors.test.ts | create | sync + coverage test |
| testdata/validation-vectors-v1.json | create | generated, committed |

No other file may change.

## 4. Steps

1. Create `packages/validation/test/vectors/base.ts`:

```ts
// Shared shapes for the Go conformance vectors (briefs 0132-0134). Synthetic values only (hard rule 4).
import type { ProtoCheckInput, ProtoCheckResult, ProtoOrg } from '../../src/index';

export const TODAY = '2026-10-19';
export const ORG: ProtoOrg = { ico: '00006947', dic: 'CZ00006947' };
export const NO_FLAGS = { non_vat_payer_text: false, reverse_charge_text: false, paid_text: false };

export interface CheckCase {
  readonly name: string;
  readonly input: ProtoCheckInput;
  /** Default TODAY. */
  readonly today?: string;
  /** Default ORG; null = no firm, so the buyer check is skipped. */
  readonly org?: ProtoOrg | null;
}

export interface Family {
  readonly name: string;
  /** Message keys the family's cases must produce at least once. */
  readonly keys: readonly string[];
  readonly cases: readonly CheckCase[];
}

/** Arguments of parseProtoOrg; null stands for `undefined`. */
export interface OrgSample {
  readonly ico: string | null;
  readonly dic: string | null;
}

export interface FromFieldsCase {
  readonly name: string;
  readonly fields: Readonly<Record<string, string>>;
  readonly documentClass?: string;
}

export interface RowsCase {
  readonly name: string;
  readonly results: readonly ProtoCheckResult[];
}

/** A clean domestic invoice to ORG, every v3 field present. */
export function base(overrides: Partial<ProtoCheckInput> = {}): ProtoCheckInput {
  return {
    document_class: 'received_invoice',
    supplier: { ico: '25596641', dic: 'CZ25596641', country: 'CZ' },
    buyer: { ico: '00006947', dic: 'CZ00006947' },
    dates: { issue_date: '2026-09-12', duzp: '2026-09-12', due_date: '2026-09-26' },
    currency: 'CZK',
    totals: { gross: '1210.00', vat: '210.00' },
    vat_recap: [{ rate_pct: '21', base: '1000.00', vat: '210.00' }],
    payment: { method: 'bank_transfer' },
    flags: NO_FLAGS,
    issues: [],
    ...overrides,
  };
}

/** The input with top-level keys removed (absent, not null). */
export function omit(input: ProtoCheckInput, ...keys: (keyof ProtoCheckInput)[]): ProtoCheckInput {
  const kept = Object.entries(input).filter(([k]) => !keys.includes(k as keyof ProtoCheckInput));
  return Object.fromEntries(kept) as unknown as ProtoCheckInput;
}
```

2. Create `identifiers.ts`:

```ts
import { base, type Family } from './base';

const sup = (ico: string | null, dic: string | null) =>
  base({ supplier: { ico, dic, country: 'CZ' } });

export const ICO_SAMPLES: readonly string[] = [
  '25596641', '00006947', '27082440', '21737959', '27074358', '00000001', '00000000',
  '25596642', '2559664', '255966410', '2559664A', '2559 6641', ' 25596641', '25596641 ',
  '', '１２３４５６７８', '99999999', '10000000', '12345678', '25596641\n',
];

export const DIC_SAMPLES: readonly string[] = [
  'CZ25596641', 'CZ123456789', 'CZ1234567890', 'CZ1234567', 'CZ12345678901', 'cz25596641',
  'CZ 25596641', 'CZ25596641 ', 'CZ25596641\n', 'IE4276970QH', 'NL805734958B01', 'DE123456789',
  'ATU12345678', 'AT U12345678', 'CZABCDEFGH', 'XX1', 'SK', '', 'AB123456789012',
  'AB1234567890123', 'de123456789', 'EL123456789', '12345678',
];

export const IDENTIFIERS: Family = {
  name: 'identifiers',
  keys: [
    'proto.check.ico_checksum.pass',
    'proto.check.ico_checksum.fail',
    'proto.check.dic_format.pass',
    'proto.check.dic_format.warn',
    'proto.check.dic_format.fail',
  ],
  cases: [
    { name: 'id: valid ico and cz dic', input: base() },
    ...ICO_SAMPLES.map((ico) => ({ name: `id: ico ${JSON.stringify(ico)}`, input: sup(ico, null) })),
    ...DIC_SAMPLES.map((dic) => ({ name: `id: dic ${JSON.stringify(dic)}`, input: sup(null, dic) })),
    { name: 'id: both absent', input: sup(null, null) },
    { name: 'id: non_document still checks ids', input: base({ document_class: 'non_document' }) },
  ],
};
```

3. Create `dates.ts`:

```ts
import { base, type Family } from './base';

const d = (issue_date: string | null, duzp: string | null, due_date: string | null) =>
  base({ dates: { issue_date, duzp, due_date } });

const INVALID = [
  '2026-13-01', '2026-00-10', '2026-02-29', '2026-04-31', '2100-02-29', '0000-01-01',
  '26-10-01', '2026-1-01', '2026-10-1', '2026-10-01T00:00', '', ' 2026-10-01', '2026/10/01',
  '2026-10-32', '２０２６-10-01', '2026-10-01\n',
];

export const DATES: Family = {
  name: 'dates',
  keys: [
    'proto.check.date.pass',
    'proto.check.date.fail_invalid',
    'proto.check.date.fail_future',
    'proto.check.date.fail_due',
  ],
  cases: [
    { name: 'date: all past', input: d('2026-09-12', '2026-09-12', '2026-09-26') },
    { name: 'date: issue is today', input: d('2026-10-19', null, null) },
    { name: 'date: issue tomorrow', input: d('2026-10-20', null, null) },
    { name: 'date: duzp today', input: d(null, '2026-10-19', null) },
    { name: 'date: duzp tomorrow', input: d(null, '2026-10-20', null) },
    { name: 'date: due far future', input: d('2026-09-12', null, '2027-03-01') },
    { name: 'date: due equals issue', input: d('2026-09-12', null, '2026-09-12') },
    { name: 'date: due before issue', input: d('2026-09-12', null, '2026-09-11') },
    { name: 'date: due before a future issue', input: d('2026-10-25', null, '2026-10-21') },
    { name: 'date: due with invalid issue', input: d('2026-13-01', null, '2000-01-01') },
    { name: 'date: due without issue', input: d(null, null, '2000-01-01') },
    ...INVALID.map((v) => ({ name: `date: invalid ${JSON.stringify(v)}`, input: d(v, v, v) })),
    { name: 'date: leap day 2028 as due', input: d('2026-09-12', null, '2028-02-29') },
    { name: 'date: leap day 2000 issue', input: d('2000-02-29', null, null) },
    { name: 'date: year one', input: d('0001-01-01', null, null) },
    { name: 'date: all null', input: d(null, null, null) },
    { name: 'date: new year', input: d('2025-12-31', '2025-12-31', '2026-01-01'), today: '2026-01-01' },
    { name: 'date: today before issue', input: d('2026-01-01', null, null), today: '2025-12-31' },
    {
      name: 'date: non_document still checks dates',
      input: { ...d('2026-10-20', null, null), document_class: 'non_document' },
    },
  ],
};
```

4. Create `paid.ts`:

```ts
import { base, type Family, NO_FLAGS, omit } from './base';

const pay = (method: string | null, paid_text = false) =>
  base({ payment: { method }, flags: { ...NO_FLAGS, paid_text } });

export const PAID: Family = {
  name: 'paid',
  keys: ['proto.check.paid.card', 'proto.check.paid.cash', 'proto.check.paid.stamp'],
  cases: [
    { name: 'paid: card', input: pay('card') },
    { name: 'paid: cash', input: pay('cash') },
    { name: 'paid: stamp', input: pay('bank_transfer', true) },
    { name: 'paid: card and stamp', input: pay('card', true) },
    { name: 'paid: cash and stamp', input: pay('cash', true) },
    { name: 'paid: bank transfer', input: pay('bank_transfer') },
    { name: 'paid: method null', input: pay(null) },
    { name: 'paid: method null with stamp', input: pay(null, true) },
    { name: 'paid: other method with stamp', input: pay('other', true) },
    { name: 'paid: Card capitalised', input: pay('Card') },
    { name: 'paid: no payment object', input: omit(base(), 'payment') },
    { name: 'paid: no payment, no flags', input: omit(base(), 'payment', 'flags') },
    { name: 'paid: flags absent, cash', input: omit(pay('cash'), 'flags') },
    { name: 'paid: card on non_document', input: { ...pay('card'), document_class: 'non_document' } },
    { name: 'paid: cash on unreadable', input: { ...pay('cash'), document_class: 'unreadable' } },
    { name: 'paid: card without class', input: omit(pay('card'), 'document_class') },
    { name: 'paid: card on receipt', input: { ...pay('card'), document_class: 'received_receipt' } },
  ],
};
```

5. Create `families.ts`:

```ts
import type { Family, FromFieldsCase, OrgSample, RowsCase } from './base';
import { DATES } from './dates';
import { DIC_SAMPLES, ICO_SAMPLES, IDENTIFIERS } from './identifiers';
import { PAID } from './paid';

export const FAMILIES: readonly Family[] = [IDENTIFIERS, DATES, PAID];
export { DIC_SAMPLES, ICO_SAMPLES };
export const ORG_SAMPLES: readonly OrgSample[] = [];
export const FROM_FIELDS_CASES: readonly FromFieldsCase[] = [];
export const ROWS_CASES: readonly RowsCase[] = [];
```

6. Create `build.ts`:

```ts
import { parseLegalDate } from '@shoebox/domain';
import {
  checkInputFromFields,
  DIC_CZ_RE,
  FOREIGN_VAT_ID_RE,
  icoChecksumValid,
  parseProtoOrg,
  runProtoChecks,
  validationRowsOf,
} from '../../src/index';
import { ORG, TODAY } from './base';
import {
  DIC_SAMPLES,
  FAMILIES,
  FROM_FIELDS_CASES,
  ICO_SAMPLES,
  ORG_SAMPLES,
  ROWS_CASES,
} from './families';

export function buildValidationVectors() {
  const checks = FAMILIES.flatMap((family) =>
    family.cases.map((c) => {
      const today = c.today ?? TODAY;
      const org = c.org === undefined ? ORG : c.org;
      const options =
        org === null ? { today: parseLegalDate(today) } : { today: parseLegalDate(today), org };
      const results = runProtoChecks(c.input, options);
      const head = { name: c.name, family: family.name, input: c.input, today };
      return org === null ? { ...head, results } : { ...head, org, results };
    }),
  );
  return {
    version: 1,
    ico: ICO_SAMPLES.map((ico) => ({ ico, valid: icoChecksumValid(ico) })),
    dic: DIC_SAMPLES.map((dic) => ({
      dic,
      cz: DIC_CZ_RE.test(dic),
      foreign: FOREIGN_VAT_ID_RE.test(dic),
    })),
    org: ORG_SAMPLES.map((s) => ({
      ico: s.ico,
      dic: s.dic,
      result: parseProtoOrg(s.ico ?? undefined, s.dic ?? undefined) ?? null,
    })),
    checks,
    fromFields: FROM_FIELDS_CASES.map((c) => ({
      name: c.name,
      fields: c.fields,
      documentClass: c.documentClass ?? null,
      input: checkInputFromFields(c.fields, c.documentClass),
    })),
    rows: ROWS_CASES.map((c) => ({ name: c.name, results: c.results, rows: validationRowsOf(c.results) })),
  };
}
```

7. Create `packages/validation/test/validation-vectors.test.ts`:

```ts
import { readFileSync, writeFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';
import { buildValidationVectors } from './vectors/build';
import { FAMILIES } from './vectors/families';

const PATH = fileURLToPath(new URL('../../../testdata/validation-vectors-v1.json', import.meta.url));

describe('validation conformance vectors (Go port)', () => {
  const built = buildValidationVectors();
  const text = `${JSON.stringify(built, null, 2)}\n`;

  it('the committed file matches the TypeScript checks', () => {
    if (process.env.UPDATE_VECTORS === '1') writeFileSync(PATH, text);
    expect(readFileSync(PATH, 'utf8')).toBe(text);
  });

  it('every family produces each of its message keys', () => {
    for (const family of FAMILIES) {
      const seen = new Set(
        built.checks.filter((c) => c.family === family.name).flatMap((c) => c.results.map((r) => r.key)),
      );
      for (const key of family.keys) expect(seen.has(key), `${family.name}: ${key}`).toBe(true);
    }
  });

  it('case names are unique', () => {
    const names = [...built.checks, ...built.fromFields, ...built.rows].map((c) => c.name);
    expect(new Set(names).size).toBe(names.length);
  });
});
```

   Run `UPDATE_VECTORS=1 pnpm --filter @shoebox/validation test -- validation-vectors 2>&1 | tail -30` → 3 passed; the JSON exists. Then without the variable → 3 passed.
8. Prove the guard once: edit one `"severity"` in the JSON, rerun → FAIL, `git checkout` the file, rerun → pass. Then run §6.

## 5. Do not touch

`packages/validation/src/`, the existing tests in `packages/validation/test/`, `packages/domain`. No new dependency. Hard rule 4: no real data.

## 6. Commands

- `pnpm --filter @shoebox/validation test 2>&1 | tail -30` → all pass (package suite is small: 5 files)
- `pnpm --filter @shoebox/validation typecheck 2>&1 | tail -30` → clean
- `python3 scripts/pii_guard.py --all testdata/validation-vectors-v1.json 2>&1 | tail -30` → exit 0 (if a sample is flagged, report it; do not change it without asking)

## 7. Acceptance

- [ ] `testdata/validation-vectors-v1.json` committed with `ico`, `dic`, `checks` (families identifiers, dates, paid), empty `org`, `fromFields`, `rows`
- [ ] The three tests pass; a hand edit of the JSON makes the sync test fail
- [ ] typecheck clean, PII guard clean

## 8. Stop and ask

Stop if: an import in steps 1–7 does not exist; typecheck rejects a case shape (report the error, do not loosen types with `any`); the key-coverage test fails (a case list does not reach a key: report which); a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0132-report.md`, 600 tokens max: files changed, command tails, §7 ticked, the number of `checks` cases, and any TypeScript result that surprised you.

## Risk list

`testdata/validation-vectors-v1.json` (acceptance truth for the Go gate).

## Owner steps

None.
