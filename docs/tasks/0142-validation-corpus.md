# 0142: Validation parity corpus from the golden set

Status: todo
Ticket: GO-05 | Depends on: 0134 | Base commit: 0c9c758 | Branch: task/0142-validation-corpus | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Build `testdata/validation-corpus-v1.json`: every `golden-v1` label turned into a check input, plus fixed mutations of each (total off by a haléř, rate changed, buyer changed, and so on), with the TypeScript `runProtoChecks` results; and the same inputs re-built through `checkInputFromFields`. Brief 0143 runs the whole corpus through Go; this is the "full TS validation corpus" of the parity gate (G2, validation half).

## 2. Context

- `testdata/golden-v1/labels.json` (anonymized, hard rule 4): `{ taxpayer: { ico, dic, today, ... }, documents: [ { class, partner?: { ico, dic, vat_id, country }, issue_date?, duzp?, due_date?, currency?, totals?: { net, vat, gross }, vat_summary?: [{ rate_pct: number, base: string, vat: string }], ... } ] }`. 20 documents; some have no `partner` or `totals`.
- Only identifiers, dates, amounts and class go into the corpus: **no names, file names, descriptions or addresses**. Read the file with `fs` + `JSON.parse` (no `@shoebox/testkit` import: that would be a new package dependency).
- Same pattern as 0132: vitest builds; `UPDATE_VECTORS=1` writes; otherwise byte compare. One case per line keeps the file small and diffs readable.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/validation/test/vectors/corpus.ts | create | builder (full text step 1) |
| packages/validation/test/validation-corpus.test.ts | create | sync test (full text step 2) |
| testdata/validation-corpus-v1.json | create | generated, committed |

No other file may change.

## 4. Steps

1. Create `packages/validation/test/vectors/corpus.ts` with exactly:

```ts
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { CZK, Money, parseLegalDate } from '@shoebox/domain';
import {
  checkInputFromFields,
  type ProtoCheckInput,
  type ProtoOrg,
  runProtoChecks,
} from '../../src/index';

const LABELS = fileURLToPath(new URL('../../../../testdata/golden-v1/labels.json', import.meta.url));

interface Label {
  readonly class?: string;
  readonly partner?: { ico?: string | null; dic?: string | null; vat_id?: string | null; country?: string | null };
  readonly issue_date?: string | null;
  readonly duzp?: string | null;
  readonly due_date?: string | null;
  readonly currency?: string;
  readonly totals?: { vat: string | null; gross: string };
  readonly vat_summary?: readonly { rate_pct: number; base: string; vat: string }[];
}

const FLAGS = { non_vat_payer_text: false, reverse_charge_text: false, paid_text: false };

function toInput(doc: Label): ProtoCheckInput {
  return {
    ...(doc.class === undefined ? {} : { document_class: doc.class }),
    supplier: {
      ico: doc.partner?.ico ?? null,
      dic: doc.partner?.dic ?? doc.partner?.vat_id ?? null,
      country: doc.partner?.country ?? null,
    },
    buyer: { ico: null, dic: null },
    dates: { issue_date: doc.issue_date ?? null, duzp: doc.duzp ?? null, due_date: doc.due_date ?? null },
    currency: doc.currency ?? null,
    totals: { gross: doc.totals?.gross ?? null, vat: doc.totals?.vat ?? null },
    vat_recap: (doc.vat_summary ?? []).map((r) => ({ rate_pct: String(r.rate_pct), base: r.base, vat: r.vat })),
    payment: { method: null },
    flags: FLAGS,
    issues: [],
  };
}

function plus(text: string | null, delta: string): string | null {
  if (text === null) return null;
  try {
    return Money.parse(text, CZK).add(Money.parse(delta, CZK)).toString();
  } catch {
    return null;
  }
}

type Mutation = (i: ProtoCheckInput, org: ProtoOrg) => ProtoCheckInput | null;
const gross = (delta: string): Mutation => (i) => {
  const g = plus(i.totals.gross, delta);
  return g === null ? null : { ...i, totals: { ...i.totals, gross: g } };
};
const firstVat = (delta: string): Mutation => (i) => {
  const first = i.vat_recap[0];
  const v = first === undefined ? null : plus(first.vat, delta);
  return first === undefined || v === null ? null : { ...i, vat_recap: [{ ...first, vat: v }, ...i.vat_recap.slice(1)] };
};
const flag = (f: Partial<typeof FLAGS>): Mutation => (i) => ({ ...i, flags: { ...FLAGS, ...f } });

const MUTATIONS: readonly (readonly [string, Mutation])[] = [
  ['as is', (i) => i],
  ['buyer is me', (i, org) => ({ ...i, buyer: { ico: org.ico, dic: org.dic } })],
  ['gross +0.01', gross('0.01')],
  ['gross +1.00', gross('1.00')],
  ['gross +1.01', gross('1.01')],
  ['gross -1.01', gross('-1.01')],
  ['first vat +0.01', firstVat('0.01')],
  ['first vat +0.02', firstVat('0.02')],
  ['no recap', (i) => ({ ...i, vat_recap: [] })],
  ['first rate 15', (i) => (i.vat_recap[0] === undefined ? null : { ...i, vat_recap: [{ ...i.vat_recap[0], rate_pct: '15' }, ...i.vat_recap.slice(1)] })],
  ['issue tomorrow', (i) => ({ ...i, dates: { ...i.dates, issue_date: '2026-10-19' } })],
  ['due before issue', (i) => ({ ...i, dates: { ...i.dates, due_date: '2000-01-01' } })],
  ['no supplier dic', (i) => ({ ...i, supplier: { ...i.supplier, dic: null } })],
  ['non-payer text', flag({ non_vat_payer_text: true })],
  ['reverse charge text', flag({ reverse_charge_text: true })],
  ['paid stamp', flag({ paid_text: true })],
  ['currency EUR', (i) => ({ ...i, currency: 'EUR' })],
  ['other buyer', (i) => ({ ...i, buyer: { ico: '25596641', dic: null } })],
  ['supplier is me', (i, org) => ({ ...i, supplier: { ...i.supplier, ico: org.ico } })],
  ['unreadable row 0', (i) => ({ ...i, issues: ['vat_recap[0]'] })],
  ['non_document', (i) => ({ ...i, document_class: 'non_document' })],
];
const FIELD_MUTATIONS = new Set(['as is', 'buyer is me', 'gross +0.01', 'first vat +0.01', 'no supplier dic', 'non-payer text', 'paid stamp', 'no recap']);

/** The inverse of checkInputFromFields for the fields it reads (issues are not stored). */
export function toFields(i: ProtoCheckInput): Record<string, string> {
  const out: Record<string, string> = {};
  const put = (k: string, v: string | null | undefined) => {
    if (v !== null && v !== undefined) out[k] = v;
  };
  put('supplier.ico', i.supplier.ico);
  put('supplier.dic', i.supplier.dic);
  put('supplier.country', i.supplier.country);
  put('buyer.ico', i.buyer?.ico);
  put('buyer.dic', i.buyer?.dic);
  put('dates.issue_date', i.dates.issue_date);
  put('dates.duzp', i.dates.duzp);
  put('dates.due_date', i.dates.due_date);
  put('currency', i.currency);
  put('totals.gross', i.totals.gross);
  put('totals.vat', i.totals.vat);
  put('payment.method', i.payment?.method);
  i.vat_recap.forEach((r, n) => {
    put(`vat_recap[${n}].rate_pct`, r.rate_pct);
    put(`vat_recap[${n}].base`, r.base);
    put(`vat_recap[${n}].vat`, r.vat);
  });
  if (i.flags !== undefined) {
    put('flags.non_vat_payer_text', String(i.flags.non_vat_payer_text));
    put('flags.reverse_charge_text', String(i.flags.reverse_charge_text));
    put('flags.paid_text', String(i.flags.paid_text));
  }
  return out;
}

export function buildValidationCorpus() {
  const labels = JSON.parse(readFileSync(LABELS, 'utf8')) as {
    taxpayer: { ico: string; dic: string; today: string };
    documents: Label[];
  };
  const org: ProtoOrg = { ico: labels.taxpayer.ico, dic: labels.taxpayer.dic };
  const today = labels.taxpayer.today;
  const opts = (withOrg: boolean) =>
    withOrg ? { today: parseLegalDate(today), org } : { today: parseLegalDate(today) };
  const cases: unknown[] = [];
  const fieldCases: unknown[] = [];
  labels.documents.forEach((doc, index) => {
    const original = toInput(doc);
    for (const [label, mutate] of MUTATIONS) {
      const input = mutate(original, org);
      if (input === null) continue;
      for (const withOrg of [true, false]) {
        const name = `${index}:${label}${withOrg ? '' : ':no org'}`;
        const head = withOrg ? { name, input, today, org } : { name, input, today };
        cases.push({ ...head, results: runProtoChecks(input, opts(withOrg)) });
      }
      if (FIELD_MUTATIONS.has(label)) {
        const fields = toFields(input);
        const documentClass = input.document_class;
        const rebuilt = checkInputFromFields(fields, documentClass);
        fieldCases.push({ name: `${index}:${label}:fields`, fields, documentClass: documentClass ?? null, today, org, results: runProtoChecks(rebuilt, opts(true)) });
      }
    }
  });
  return { cases, fieldCases };
}

/** One JSON object per line inside each array. */
export function corpusText(corpus: { cases: unknown[]; fieldCases: unknown[] }): string {
  const lines = (xs: unknown[]) => xs.map((x) => `    ${JSON.stringify(x)}`).join(',\n');
  return `{\n  "version": 1,\n  "source": "golden-v1",\n  "cases": [\n${lines(corpus.cases)}\n  ],\n  "fieldCases": [\n${lines(corpus.fieldCases)}\n  ]\n}\n`;
}
```

2. Create `packages/validation/test/validation-corpus.test.ts` with exactly:

```ts
import { readFileSync, writeFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';
import { buildValidationCorpus, corpusText } from './vectors/corpus';

const PATH = fileURLToPath(new URL('../../../testdata/validation-corpus-v1.json', import.meta.url));

describe('validation parity corpus (golden-v1)', () => {
  const corpus = buildValidationCorpus();
  const text = corpusText(corpus);

  it('the committed file matches the TypeScript checks', () => {
    if (process.env.UPDATE_VECTORS === '1') writeFileSync(PATH, text);
    expect(readFileSync(PATH, 'utf8')).toBe(text);
  });

  it('is large enough and valid JSON', () => {
    expect(corpus.cases.length).toBeGreaterThanOrEqual(500);
    expect(corpus.fieldCases.length).toBeGreaterThanOrEqual(120);
    expect(JSON.parse(text).version).toBe(1);
  });

  it('carries no names or file names', () => {
    expect(text).not.toMatch(/"(file|name_on_doc|description|street|city|partner)"\s*:/);
  });
});
```

   Run `UPDATE_VECTORS=1 pnpm --filter @shoebox/validation test -- validation-corpus 2>&1 | tail -30` → 3 passed; then without the variable → 3 passed.
3. Run §6. If the size assertions fail, write the real counts in the report and STOP (do not lower them).

## 5. Do not touch

`packages/validation/src/`, the 0132–0134 vector files, `testdata/golden-v1/` (read only). No new dependency. Hard rule 4.

## 6. Commands

- `pnpm --filter @shoebox/validation test 2>&1 | tail -30` → all pass
- `pnpm --filter @shoebox/validation typecheck 2>&1 | tail -30` → clean
- `python3 scripts/pii_guard.py --all testdata/validation-corpus-v1.json 2>&1 | tail -30` → exit 0
- `ls -la testdata/validation-corpus-v1.json 2>&1 | tail -30` → write the size in the report (expect under 2 MB)

## 7. Acceptance

- [ ] Corpus committed: ≥ 500 cases, ≥ 120 field cases, one object per line
- [ ] No names/addresses/file names; PII guard clean; typecheck clean

## 8. Stop and ask

Stop if: `runProtoChecks` throws on a corpus case (report the name); the file is over 2 MB; typecheck rejects the label types; 25 tool calls.

## 9. Report

`docs/tasks/0142-report.md`, 600 tokens max: files changed, command tails, §7 ticked, counts and file size.

## Risk list

`testdata/validation-corpus-v1.json` (parity truth); check by eye that no name appears.

## Owner steps

None.
