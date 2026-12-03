# 0115: Overview totals conformance vectors from TypeScript

Status: todo
Ticket: GO-DOM-06 | Depends on: 0110 | Base commit: 0c9c758 | Branch: task/0115-totals-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Generate `testdata/overview-totals-vectors-v1.json` from the TypeScript Přehled totals (`computeOverviewTotals`, `overviewDocDate`): about 900 inputs with their exact results, plus a sync test. The Go port (0116) must reproduce every income, expense, turnover and pending number to the last digit.

## 2. Context

- Source of truth (read, never change): `packages/domain/src/overview/totals.ts` (`OverviewDocument`, `OverviewLine`, `computeOverviewTotals(docs, vatStatus, asOf)`, `overviewDocDate(doc)`), and its unit test `packages/domain/test/overview-totals.test.ts` (the `line()`/`doc()`/`income()` helpers below are copied from it).
- Shared helpers from 0110: `packages/domain/test/vectors/serialize.ts` (`serializeVectors`, `syncVectorFile`). Same pattern as 0110: `UPDATE_VECTORS=1` regenerates.
- Results are recorded with `Money.toString()` (exact, no rounding; for example `'1210'`, `'0'`, `'2430'`), never `toFixed2`, so Go must match the exact value.
- A case that throws is recorded as `{ ..., "error": "<Error.name>" }` (for example `MoneyParseError`). The "order" cases pin **which** bad values TypeScript actually parses (it skips text lines, stops at the first uncategorized line, uses gross for non-payers): Go must throw in exactly the same cases.
- File format: `{ "version": 1, "docDate": [ {name, doc, date} ], "totals": [ {name, vatStatus, asOf, docs, result | error} ] }`, where `result` is `{ month: {income, expenses}, ytd: {income, expenses}, turnoverYtd, countedCount, pending: {count, grossCzk} }` with Money as strings.

## 3. Files

| Path | Action | What |
|---|---|---|
| `packages/domain/test/vectors/overview-totals.ts` | create | `buildTotalsVectors()` (full text in step 1) |
| `packages/domain/test/overview-totals-vectors.test.ts` | create | sync test (full text in step 2) |
| `testdata/overview-totals-vectors-v1.json` | create | generated in step 3, committed |

No other file may change.

## 4. Steps

1. Create `packages/domain/test/vectors/overview-totals.ts`:

```ts
import { addDays, type LegalDate, parseLegalDate } from '../../src/dates/index';
import {
  DOCUMENT_CLASS_VALUES,
  DOCUMENT_STATUS_VALUES,
  type DocumentClass,
  TAX_EFFECT_VALUES,
  type TaxEffect,
  VAT_STATUS_VALUES,
  VAT_TREATMENT_VALUES,
  type VatStatus,
  type VatTreatment,
} from '../../src/enums/index';
import {
  computeOverviewTotals,
  type OverviewDocument,
  type OverviewLine,
  type OverviewTotals,
  overviewDocDate,
} from '../../src/overview/totals';

export interface TotalsOut {
  month: { income: string; expenses: string };
  ytd: { income: string; expenses: string };
  turnoverYtd: string;
  countedCount: number;
  pending: { count: number; grossCzk: string };
}
export interface TotalsCase {
  name: string;
  vatStatus: VatStatus;
  asOf: string;
  docs: OverviewDocument[];
}
export type TotalsVector = TotalsCase & ({ result: TotalsOut } | { error: string });
export interface DocDateVector {
  name: string;
  doc: OverviewDocument;
  date: string | null;
}
export interface TotalsVectors {
  version: 1;
  docDate: DocDateVector[];
  totals: TotalsVector[];
}

const d = (s: string): LegalDate => parseLegalDate(s);

function line(over: Partial<OverviewLine> = {}): OverviewLine {
  return {
    lineType: 'item',
    net: '1000.00',
    gross: '1210.00',
    vatTreatment: null,
    taxEffect: 'deductible_expense',
    businessSharePct: '100',
    ...over,
  };
}

function doc(over: Partial<OverviewDocument> = {}): OverviewDocument {
  return {
    status: 'ready',
    class: 'received_invoice',
    direction: 'in',
    businessFlag: 'business',
    deleted: false,
    duzp: d('2026-10-10'),
    issueDate: null,
    receivedDate: null,
    servicePeriodTo: null,
    currency: 'CZK',
    fxRate: null,
    totalGross: '1210.00',
    partnerCountry: 'CZ',
    partnerVatId: null,
    lines: [line()],
    ...over,
  };
}

function income(over: Partial<OverviewDocument> = {}, l: Partial<OverviewLine> = {}): OverviewDocument {
  return doc({
    class: 'issued_invoice',
    direction: 'out',
    lines: [line({ taxEffect: 'taxable_income', ...l })],
    ...over,
  });
}

/** A document of `cls` with the direction and tax effect that class normally has. */
function ofClass(cls: DocumentClass, over: Partial<OverviewDocument> = {}, l: Partial<OverviewLine> = {}) {
  const out = cls.startsWith('issued');
  return doc({
    class: cls,
    direction: out ? 'out' : 'in',
    lines: [line({ taxEffect: out ? 'taxable_income' : 'deductible_expense', ...l })],
    ...over,
  });
}

function out(t: OverviewTotals): TotalsOut {
  return {
    month: { income: t.month.income.toString(), expenses: t.month.expenses.toString() },
    ytd: { income: t.ytd.income.toString(), expenses: t.ytd.expenses.toString() },
    turnoverYtd: t.turnoverYtd.toString(),
    countedCount: t.countedCount,
    pending: { count: t.pending.count, grossCzk: t.pending.grossCzk.toString() },
  };
}

function cases(): TotalsCase[] {
  const list: TotalsCase[] = [];
  const add = (name: string, docs: OverviewDocument[], vatStatus: VatStatus = 'neplatce', asOf = '2026-10-25') =>
    list.push({ name, vatStatus, asOf, docs });

  // A. The unit-test scenarios.
  add('A empty', []);
  for (const vs of VAT_STATUS_VALUES) add(`A net or gross ${vs}`, [doc(), income()], vs);
  add('A month and ytd', [
    doc({ duzp: d('2026-10-01') }),
    doc({ duzp: d('2026-03-15') }),
    doc({ duzp: d('2026-10-26') }),
    doc({ duzp: d('2025-12-31') }),
  ]);
  add('A share effects text', [
    doc({
      lines: [
        line({ businessSharePct: '50' }),
        line({ taxEffect: 'asset', gross: '100000.00' }),
        line({ taxEffect: 'non_deductible_expense', gross: '10.00' }),
        line({ taxEffect: 'private', gross: '999.00' }),
        line({ lineType: 'text', net: null, gross: null, taxEffect: null }),
      ],
    }),
  ]);
  add('A credit notes', [
    doc(),
    doc({ class: 'received_credit_note', lines: [line({ gross: '-210.00' })] }),
    doc({ class: 'received_credit_note', lines: [line({ gross: '210.00' })] }),
  ]);
  const eur = { currency: 'EUR', totalGross: '100.00', lines: [line({ gross: '100.00' })] };
  add('A fx', [doc({ ...eur, fxRate: '24.300000' }), doc({ ...eur, fxRate: null })]);
  add('A uncategorized', [doc({ lines: [line(), line({ taxEffect: null })] })]);
  add('A no date', [doc({ status: 'extracting', duzp: null }), doc({ status: 'needs_review', duzp: d('2025-11-01') })]);
  add('A turnover', [
    income({}, { net: '1000.00', gross: '1210.00' }),
    income({}, { vatTreatment: 'iss_eu_service', net: '500.00', gross: '500.00' }),
    income({ partnerCountry: 'DE', partnerVatId: 'DE123456789' }, { net: '300.00', gross: '300.00' }),
    income({ partnerCountry: 'DE', partnerVatId: null }, { net: '200.00', gross: '200.00' }),
    income({ duzp: d('2025-12-01') }, { net: '7000.00', gross: '7000.00' }),
    doc(),
  ]);

  // B. Status x class.
  for (const status of DOCUMENT_STATUS_VALUES) {
    for (const cls of DOCUMENT_CLASS_VALUES) add(`B ${status} ${cls}`, [ofClass(cls, { status })]);
  }

  // C. Status x business flag x deleted.
  for (const status of DOCUMENT_STATUS_VALUES) {
    for (const businessFlag of ['business', 'personal', 'mixed', 'unknown'] as const) {
      for (const deleted of [false, true]) add(`C ${status} ${businessFlag} ${deleted}`, [doc({ status, businessFlag, deleted })]);
    }
  }

  // D. Line grid: tax effect x line type x class, for each VAT status.
  const effects: (TaxEffect | null)[] = [...TAX_EFFECT_VALUES, null];
  for (const vs of VAT_STATUS_VALUES) {
    for (const taxEffect of effects) {
      for (const lineType of ['item', 'text', 'rounding'] as const) {
        for (const cls of ['received_invoice', 'issued_invoice', 'issued_credit_note'] as const) {
          const second = line({ taxEffect: 'taxable_income', net: '10.00', gross: '12.10' });
          add(`D ${vs} ${taxEffect} ${lineType} ${cls}`, [ofClass(cls, { lines: [line({ taxEffect, lineType }), second] })], vs);
        }
      }
    }
    for (const [net, gross] of [[null, '5.00'], ['5.00', null], [null, null]] as const) {
      for (const taxEffect of ['taxable_income', 'deductible_expense'] as const) {
        add(`D nulls ${vs} ${net} ${gross} ${taxEffect}`, [income({}, { net, gross, taxEffect })], vs);
      }
    }
  }
  add('D issued without direction', [income({ direction: null })]);

  // E. Turnover: treatment x partner.
  const treatments: (VatTreatment | null)[] = [...VAT_TREATMENT_VALUES, null];
  const partners: [string | null, string | null][] = [
    ['CZ', null], ['CZ', 'CZ12345678'], ['DE', null], ['DE', 'DE123456789'], [null, null], [null, 'SK1234567890'],
  ];
  for (const vatTreatment of treatments) {
    for (const [partnerCountry, partnerVatId] of partners) {
      add(`E ${vatTreatment} ${partnerCountry} ${partnerVatId}`, [income({ partnerCountry, partnerVatId }, { vatTreatment })]);
    }
  }

  // F. Date windows around asOf, month start and year start.
  for (const asOf of ['2026-01-01', '2026-10-25', '2026-12-31', '2024-02-29', '2025-03-01']) {
    const a = d(asOf);
    const monthStart = d(`${asOf.slice(0, 7)}-01`);
    const ytdStart = d(`${asOf.slice(0, 4)}-01-01`);
    const probes = [
      addDays(a, -400), addDays(a, -1), a, addDays(a, 1), monthStart, addDays(monthStart, -1),
      ytdStart, addDays(ytdStart, -1), addDays(ytdStart, 366),
    ];
    for (const p of probes) add(`F ${asOf} ${p}`, [doc({ duzp: p }), doc({ status: 'needs_review', duzp: p })], 'neplatce', asOf);
  }

  // G. Money: foreign currency, business share, credit notes, pending gross, many documents.
  for (const currency of ['EUR', 'USD']) {
    for (const fxRate of ['24.300000', '25.125', '0.000001', '1', null]) {
      for (const amount of ['100.00', '0.01', '-0.01', '33.33', '1234567.89']) {
        add(`G fx ${currency} ${fxRate} ${amount}`, [doc({ currency, fxRate, totalGross: amount, lines: [line({ gross: amount, net: amount })] })]);
      }
    }
  }
  add('G czk ignores rate', [doc({ fxRate: '25.000000' })]);
  for (const businessSharePct of ['0', '33.33', '50', '99.99', '100']) {
    for (const gross of ['1210.00', '0.03', '100.01']) {
      for (const vs of ['neplatce', 'platce'] as const) {
        add(`G share ${businessSharePct} ${gross} ${vs}`, [doc({ lines: [line({ businessSharePct, gross, net: gross })] })], vs);
      }
    }
  }
  for (const cls of ['received_credit_note', 'issued_credit_note'] as const) {
    for (const amount of ['210.00', '-210.00', '0.00']) {
      for (const vs of VAT_STATUS_VALUES) add(`G credit ${cls} ${amount} ${vs}`, [ofClass(cls, {}, { gross: amount, net: amount })], vs);
    }
  }
  add('G pending gross', [
    doc({ status: 'needs_review', currency: 'EUR', fxRate: '25.000000', totalGross: '10.00' }),
    doc({ status: 'needs_review', totalGross: null }),
    doc({ status: 'received', duzp: null, totalGross: '5.50' }),
  ]);
  const classes = ['received_invoice', 'issued_invoice', 'received_receipt', 'issued_credit_note', 'platform_statement'] as const;
  const many: OverviewDocument[] = [];
  for (let i = 0; i < 60; i++) {
    const amount = `${i * 37}.${String((i * 13) % 100).padStart(2, '0')}`;
    many.push(
      ofClass(classes[i % 5] ?? 'received_invoice', {
        status: DOCUMENT_STATUS_VALUES[i % 12] ?? 'ready',
        duzp: addDays(d('2026-01-01'), i * 5),
        servicePeriodTo: addDays(d('2026-01-01'), i * 5 - 2),
        totalGross: amount,
      }, { gross: amount, net: amount, businessSharePct: i % 7 === 0 ? '60' : '100' }),
    );
  }
  add('G sixty mixed', many);
  add('G sixty mixed platce', many, 'platce');

  // H. Which bad values are parsed (evaluation order).
  add('H bad net platce', [doc({ lines: [line({ net: 'abc' })] })], 'platce');
  add('H bad gross exponent', [doc({ lines: [line({ gross: '1e3' })] })]);
  add('H bad fx rate', [doc({ currency: 'EUR', fxRate: 'x' })]);
  add('H bad business share', [doc({ lines: [line({ businessSharePct: '' })] })]);
  add('H bad pending gross', [doc({ status: 'needs_review', totalGross: 'bad' })]);
  add('H bad gross after uncategorized line', [doc({ lines: [line({ taxEffect: null }), line({ gross: 'bad' })] })]);
  add('H bad gross on uncategorized line', [doc({ lines: [line({ taxEffect: null, gross: 'bad' })] })]);
  add('H bad gross on text line', [doc({ lines: [line(), line({ lineType: 'text', gross: 'bad' })] })]);
  add('H bad gross on personal doc', [doc({ businessFlag: 'personal', lines: [line({ gross: 'bad' })] })]);
  add('H bad net non-payer', [doc({ lines: [line({ net: 'bad' })] })]);
  add('H bad net in turnover', [income({}, { net: 'bad' })]);
  add('H bad gross on deleted doc', [doc({ deleted: true, lines: [line({ gross: 'bad' })] })]);
  return list;
}

function docDateVectors(): DocDateVector[] {
  const list: DocDateVector[] = [];
  for (const cls of ['received_invoice', 'platform_statement'] as const) {
    for (const duzp of [null, d('2026-10-10')]) {
      for (const issueDate of [null, d('2026-09-01')]) {
        for (const receivedDate of [null, d('2026-08-01')]) {
          for (const servicePeriodTo of [null, d('2026-09-30')]) {
            const x = doc({ class: cls, duzp, issueDate, receivedDate, servicePeriodTo });
            list.push({ name: `${cls} ${duzp} ${issueDate} ${receivedDate} ${servicePeriodTo}`, doc: x, date: overviewDocDate(x) });
          }
        }
      }
    }
  }
  return list;
}

export function buildTotalsVectors(): TotalsVectors {
  const totals = cases().map((c): TotalsVector => {
    try {
      return { ...c, result: out(computeOverviewTotals(c.docs, c.vatStatus, d(c.asOf))) };
    } catch (e) {
      return { ...c, error: (e as Error).name };
    }
  });
  return { version: 1, docDate: docDateVectors(), totals };
}
```

   Command: `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean. If a literal type error appears in a `for ... of [...] as const` loop, add the element type annotation the error names; change nothing else.

2. Create `packages/domain/test/overview-totals-vectors.test.ts` (do not edit it afterwards):

```ts
import { describe, expect, it } from 'vitest';
import { buildTotalsVectors } from './vectors/overview-totals';
import { serializeVectors, syncVectorFile } from './vectors/serialize';

const FILE = 'overview-totals-vectors-v1.json';

describe('overview totals conformance vectors', () => {
  const vectors = buildTotalsVectors();
  const text = serializeVectors({ ...vectors });

  it('the committed file equals the builder output (UPDATE_VECTORS=1 regenerates it)', () => {
    expect(syncVectorFile(FILE, text) === text).toBe(true);
  });

  it('covers every group', () => {
    expect(vectors.docDate).toHaveLength(32);
    expect(vectors.totals.length).toBeGreaterThanOrEqual(800);
    for (const group of ['A ', 'B ', 'C ', 'D ', 'E ', 'F ', 'G ', 'H ']) {
      expect(vectors.totals.some((v) => v.name.startsWith(group))).toBe(true);
    }
    expect(vectors.totals.filter((v) => 'error' in v).length).toBeGreaterThanOrEqual(5);
    expect(text.length).toBeLessThan(1_500_000);
  });

  it('pins the unit-test answers', () => {
    const byName = new Map(vectors.totals.map((v) => [v.name, v]));
    const turnover = byName.get('A turnover');
    expect(turnover && 'result' in turnover ? turnover.result.turnoverYtd : null).toBe('1200');
    const fx = byName.get('A fx');
    expect(fx && 'result' in fx ? fx.result.ytd.expenses : null).toBe('2430');
    expect(byName.get('H bad gross after uncategorized line')).toHaveProperty('result');
    expect(byName.get('H bad gross on uncategorized line')).toHaveProperty('error');
  });
});
```

3. Generate: `UPDATE_VECTORS=1 pnpm --filter @shoebox/domain test -- overview-totals-vectors 2>&1 | tail -30` → 3 passed. Check `ls -l testdata/overview-totals-vectors-v1.json` and `grep -c '"error"' testdata/overview-totals-vectors-v1.json`.

4. Run §6 without the variable.

## 5. Do not touch

`packages/domain/src/`, `packages/domain/package.json`, `packages/domain/test/vectors/serialize.ts`, every existing test. No dependency. Test data is synthetic: the VAT ids above are fake patterns, add no real company data (rule 4).

## 6. Commands

- `pnpm --filter @shoebox/domain test -- overview-totals 2>&1 | tail -30` → the old unit test and the new one pass
- `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean
- Sync proof: change one `"turnoverYtd"` value in the JSON by hand, rerun the first command (expect 1 failed), then `git checkout testdata/overview-totals-vectors-v1.json`.

## 7. Acceptance

- [ ] the JSON has 32 docDate and ≥ 800 totals vectors, groups A-H present, ≥ 5 error vectors
- [ ] `H bad gross after uncategorized line` has a result and `H bad gross on uncategorized line` has an error (TypeScript evaluation order is pinned)
- [ ] the test fails after a hand edit of the JSON (tried once, reverted); only the three §3 files changed

## 8. Stop and ask

Stop, and write the report, if:

- `serialize.ts` from 0110 is missing;
- the "pins" test fails: TypeScript behaves differently from what this brief says; report the actual values, do not change the test;
- typecheck fails in a way the step 1 note does not cover, twice;
- a file outside §3 needs a change; you reach 25 tool calls or about 50k tokens (write the report as `blocked`, see executor.md).

## 9. Report

Write `docs/tasks/0115-report.md` (600 tokens at most) and set `Status: review`: files changed (`git diff --stat`), each command with its last 5 lines, §7 ticked, deviations, questions, vector counts, file size and the list of H-case outcomes (result or error name).

## Risk list (for the reviewer)

`testdata/overview-totals-vectors-v1.json` (income, expense and turnover truth the Go port must match).

## Owner steps

None.
