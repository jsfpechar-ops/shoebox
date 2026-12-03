# 0133: Validation conformance vectors, part 2 (VAT, VAT payer, missing rate, buyer, firm)

Status: todo
Ticket: GO-05 | Depends on: 0132 | Base commit: 0c9c758 | Branch: task/0133-validation-vectors-vat | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add the money and tax cases to `testdata/validation-vectors-v1.json`: VAT per rate and VAT sum (the math gate), missing VAT rate, VAT payer, buyer-is-me and `parseProtoOrg`. These are the checks whose wrong port would let a wrong VAT amount or another firm's invoice reach `ready`, so every boundary is a case.

## 2. Context

- Framework from 0132: `packages/validation/test/vectors/{base,families,build}.ts` and `test/validation-vectors.test.ts`. A family is `{ name, keys, cases }`; the test fails if a family's cases never produce one of its `keys`. `base()` is a clean invoice (21 % line 1000.00 / 210.00, gross 1210.00, totals.vat 210.00, supplier 25596641 / CZ25596641 / CZ, buyer = ORG 00006947 / CZ00006947, today 2026-10-19). `omit(input, ...keys)` removes top-level keys.
- Behaviour the cases probe (from `packages/validation/src/proto-checks/checks.ts`, read only): rate must match `/^\d+(\.\d+)?$/`; a rate is "known" when `Money.parse(rate).toFixed2()` equals one of `0`, reduced, standard for the issue date (else today); VAT per line = `round2(base × rate / 100)`, exact → pass, within 0.01 → warn, else fail; sum of bases + VAT vs gross: exact pass, within 1.00 (in the document currency) warn, else fail; unknown currency falls back to CZK.
- **Update (2026-12-03, after TS fixes 0255 and 0256 merge):** the vat_sum tolerance is 1.00 CZK for CZK documents (one cent for other currencies, TODO(decision-XX)), and a VAT rate must equal a listed rate exactly (no rounding to two decimals). Where the line above says otherwise, this note wins; the vectors are generated after those fixes.
- Synthetic values only (hard rule 4).

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/validation/test/vectors/vat.ts | create | VAT family |
| packages/validation/test/vectors/payer.ts | create | missing-rate and VAT-payer family |
| packages/validation/test/vectors/buyer.ts | create | buyer family and `ORG_SAMPLES` |
| packages/validation/test/vectors/families.ts | edit | register the three families |
| testdata/validation-vectors-v1.json | edit | regenerated |

No other file may change.

## 4. Steps

1. Create `vat.ts`:

```ts
import { base, type Family } from './base';

type Line = { rate_pct: string; base: string; vat: string };
const L = (rate_pct: string, b: string, vat: string): Line => ({ rate_pct, base: b, vat });
const recap = (gross: string | null, ...lines: Line[]) =>
  base({ totals: { gross, vat: null }, vat_recap: lines });
const L21 = L('21', '1000.00', '210.00');
const at = (issue_date: string | null) => ({ issue_date, duzp: null, due_date: null });
const BAD_RATES = ['x', '', '-21', '21%', ' 21', '21 ', '1e1', '21,0', '.21', '21.'];
const FIVE = [
  L('21', '1000.00', '210.00'), L('21', '500.00', '105.00'), L('12', '1000.00', '120.00'),
  L('12', '500.00', '60.00'), L('0', '1005.00', '0.00'),
];

export const VAT: Family = {
  name: 'vat',
  keys: [
    'proto.check.vat_rate_math.invalid', 'proto.check.vat_rate_math.unknown_rate',
    'proto.check.vat_rate_math.pass', 'proto.check.vat_rate_math.warn',
    'proto.check.vat_rate_math.fail', 'proto.check.vat_sum.pass', 'proto.check.vat_sum.warn',
    'proto.check.vat_sum.fail',
  ],
  cases: [
    { name: 'vat: clean 21', input: base() },
    { name: 'vat: one haler over', input: recap('1210.01', L('21', '1000.00', '210.01')) },
    { name: 'vat: two haler over', input: recap('1210.02', L('21', '1000.00', '210.02')) },
    { name: 'vat: one haler under', input: recap('1209.99', L('21', '1000.00', '209.99')) },
    { name: 'vat: 21 and 12', input: recap('1322.00', L21, L('12', '100.00', '12.00')) },
    { name: 'vat: 12 only', input: recap('112.00', L('12', '100.00', '12.00')) },
    { name: 'vat: zero rate', input: recap('90.00', L('0', '90.00', '0.00')) },
    { name: 'vat: unknown 15', input: recap('115.00', L('15', '100.00', '15.00')) },
    { name: 'vat: unknown 10', input: recap('110.00', L('10', '100.00', '10.00')) },
    { name: 'vat: unknown 100', input: recap('200.00', L('100', '100.00', '100.00')) },
    { name: 'vat: unknown 150', input: recap('250.00', L('150', '100.00', '150.00')) },
    { name: 'vat: rate 21.0', input: recap('1210.00', L('21.0', '1000.00', '210.00')) },
    { name: 'vat: rate 021', input: recap('1210.00', L('021', '1000.00', '210.00')) },
    { name: 'vat: rate 21.004 keys to 21', input: recap('1210.00', L('21.004', '1000.00', '210.00')) },
    { name: 'vat: rate 20.995 keys to 21', input: recap('1209.95', L('20.995', '1000.00', '209.95')) },
    { name: 'vat: rate 21.005 keys to 21.01', input: recap('1210.05', L('21.005', '1000.00', '210.05')) },
    ...BAD_RATES.map((r) => ({
      name: `vat: invalid rate ${JSON.stringify(r)}`,
      input: recap('1210.00', L(r, '1000.00', '210.00')),
    })),
    { name: 'vat: invalid base', input: recap('1210.00', L('21', 'abc', '210.00')) },
    { name: 'vat: base with comma', input: recap('1210.00', L('21', '1000,00', '210.00')) },
    { name: 'vat: empty vat', input: recap('1210.00', L('21', '1000.00', '')) },
    { name: 'vat: invalid then valid line', input: recap('1322.00', L('21', 'x', '210.00'), L('12', '100.00', '12.00')) },
    { name: 'vat: valid then invalid line', input: recap('1322.00', L('12', '100.00', '12.00'), L('x', '1000.00', '210.00')) },
    { name: 'vat: credit note', input: recap('-1210.00', L('21', '-1000.00', '-210.00')) },
    { name: 'vat: half-up 96.66', input: recap('116.95', L('21', '96.66', '20.29')) },
    { name: 'vat: exact half 2.50 low', input: recap('3.02', L('21', '2.50', '0.52')) },
    { name: 'vat: exact half 2.50 rounded', input: recap('3.03', L('21', '2.50', '0.53')) },
    { name: 'vat: negative exact half', input: recap('-3.03', L('21', '-2.50', '-0.53')) },
    { name: 'vat: tiny base', input: recap('0.06', L('21', '0.05', '0.01')) },
    { name: 'vat: sum diff 0.16', input: recap('1210.16', L21) },
    { name: 'vat: sum diff 1.00', input: recap('1211.00', L21) },
    { name: 'vat: sum diff 1.01', input: recap('1211.01', L21) },
    { name: 'vat: sum diff -1.00', input: recap('1209.00', L21) },
    { name: 'vat: sum diff -1.01', input: recap('1208.99', L21) },
    { name: 'vat: sum diff 39.16', input: recap('1249.16', L21) },
    { name: 'vat: sum diff 0.001', input: recap('1210.001', L21) },
    { name: 'vat: gross null', input: recap(null, L21) },
    { name: 'vat: gross invalid', input: recap('1 210,00', L21) },
    { name: 'vat: gross empty', input: recap('', L21) },
    { name: 'vat: no recap', input: base({ vat_recap: [] }) },
    { name: 'vat: unknown rate counted in sum', input: recap('1325.00', L21, L('15', '100.00', '15.00')) },
    { name: 'vat: five lines sum off 0.03', input: recap('4500.03', ...FIVE) },
    { name: 'vat: issue 2024 rate 15', input: { ...recap('115.00', L('15', '100.00', '15.00')), dates: at('2024-06-01') } },
    { name: 'vat: issue 2024 rate 21', input: { ...recap('1210.00', L21), dates: at('2024-06-01') } },
    { name: 'vat: invalid issue uses today', input: { ...recap('115.00', L('15', '100.00', '15.00')), dates: at('2026-13-01') } },
    { name: 'vat: null issue uses today', input: { ...recap('115.00', L('15', '100.00', '15.00')), dates: at(null) } },
    { name: 'vat: issue 2025-01-01 rate 15', input: { ...recap('115.00', L('15', '100.00', '15.00')), dates: at('2025-01-01') } },
    { name: 'vat: issue 2025-12-31', input: { ...recap('1210.00', L21), dates: at('2025-12-31') } },
    { name: 'vat: issue 2026-01-01', input: { ...recap('1210.00', L21), dates: at('2026-01-01') } },
    { name: 'vat: EUR', input: { ...recap('121.00', L('21', '100.00', '21.00')), currency: 'EUR' } },
    { name: 'vat: EUR sum diff 0.50', input: { ...recap('121.50', L('21', '100.00', '21.00')), currency: 'EUR' } },
    { name: 'vat: USD', input: { ...recap('121.00', L('21', '100.00', '21.00')), currency: 'USD' } },
    { name: 'vat: currency ZZZZ', input: { ...base(), currency: 'ZZZZ' } },
    { name: 'vat: currency czk lowercase', input: { ...base(), currency: 'czk' } },
    { name: 'vat: currency null', input: { ...base(), currency: null } },
    { name: 'vat: three-decimal base', input: recap('1493827.15', L('21', '1234567.895', '259259.26')) },
    { name: 'vat: large amount', input: recap('1209999999999.99', L('21', '999999999999.99', '210000000000.00')) },
    { name: 'vat: integers', input: recap('1210', L('21', '1000', '210')) },
    { name: 'vat: zero everything', input: recap('0', L('21', '0', '0')) },
    { name: 'vat: minus zero', input: recap('-0', L('21', '-0', '-0.00')) },
    { name: 'vat: non_document still runs math', input: { ...base(), document_class: 'non_document' } },
  ],
};
```

2. Create `payer.ts`:

```ts
import { base, type Family, NO_FLAGS, omit } from './base';

const noRecap = (vat: string | null) => base({ vat_recap: [], totals: { gross: '1210.00', vat } });
const rows = (...issues: string[]) => base({ issues });
const flags = (f: Partial<typeof NO_FLAGS>) => base({ flags: { ...NO_FLAGS, ...f } });
const country = (c: string | null) =>
  base({ supplier: { ico: '25596641', dic: 'CZ25596641', country: c } });
const NO_DIC = { ico: '25596641', dic: null, country: 'CZ' };

export const PAYER: Family = {
  name: 'payer',
  keys: [
    'proto.check.vat_rate_missing.unreadable_row', 'proto.check.vat_rate_missing.no_recap',
    'proto.check.vat_payer.non_payer', 'proto.check.vat_payer.no_dic', 'proto.check.vat_payer.pass',
  ],
  cases: [
    { name: 'missing: vat without recap', input: noRecap('210.00') },
    { name: 'missing: zero vat without recap', input: noRecap('0.00') },
    { name: 'missing: negative vat without recap', input: noRecap('-210.00') },
    { name: 'missing: vat null without recap', input: noRecap(null) },
    { name: 'missing: totals.vat absent', input: base({ vat_recap: [], totals: { gross: '1210.00' } }) },
    { name: 'missing: vat unreadable', input: noRecap('abc') },
    { name: 'missing: tiny vat 0.001', input: noRecap('0.001') },
    { name: 'missing: rows 1 and 3', input: rows('vat_recap[2].vat', 'vat_recap[2]', 'vat_recap[0]') },
    { name: 'missing: rows sort numerically', input: rows('vat_recap[10]', 'vat_recap[2]', 'vat_recap[9]') },
    { name: 'missing: duplicate row', input: rows('vat_recap[0]', 'vat_recap[0]') },
    { name: 'missing: leading zero index', input: rows('vat_recap[01]') },
    { name: 'missing: rows with empty recap', input: base({ vat_recap: [], issues: ['vat_recap[0]'] }) },
    {
      name: 'missing: issues that are not rows',
      input: rows('vat_recap[]', 'vat_recap[-1]', ' vat_recap[0]', 'vat_recap[0] ', 'vat_recap[a]', 'VAT_RECAP[0]', 'totals.gross'),
    },
    { name: 'missing: issues absent', input: omit(noRecap('210.00'), 'issues') },
    { name: 'missing: non_document', input: { ...noRecap('210.00'), document_class: 'non_document', issues: ['vat_recap[0]'] } },
    { name: 'missing: unreadable', input: { ...noRecap('210.00'), document_class: 'unreadable' } },
    { name: 'missing: class absent', input: omit(noRecap('210.00'), 'document_class') },
    { name: 'payer: pass', input: base() },
    { name: 'payer: no dic', input: base({ supplier: NO_DIC }) },
    { name: 'payer: no dic from totals', input: base({ supplier: NO_DIC, vat_recap: [] }) },
    { name: 'payer: non-payer charges vat', input: flags({ non_vat_payer_text: true }) },
    { name: 'payer: non-payer without dic', input: { ...flags({ non_vat_payer_text: true }), supplier: NO_DIC } },
    { name: 'payer: reverse charge', input: flags({ reverse_charge_text: true }) },
    { name: 'payer: reverse charge and non-payer', input: flags({ reverse_charge_text: true, non_vat_payer_text: true }) },
    { name: 'payer: flags absent', input: omit(base(), 'flags') },
    { name: 'payer: foreign DE', input: country('DE') },
    { name: 'payer: country empty string', input: country('') },
    { name: 'payer: country lowercase cz', input: country('cz') },
    { name: 'payer: country null', input: country(null) },
    { name: 'payer: country absent', input: base({ supplier: { ico: '25596641', dic: 'CZ25596641' } }) },
    { name: 'payer: zero vat', input: base({ totals: { gross: '1000.00', vat: '0.00' }, vat_recap: [{ rate_pct: '0', base: '1000.00', vat: '0.00' }] }) },
    { name: 'payer: credit note', input: base({ totals: { gross: '-1210.00', vat: '-210.00' }, vat_recap: [{ rate_pct: '21', base: '-1000.00', vat: '-210.00' }] }) },
    { name: 'payer: recap vat unreadable', input: base({ vat_recap: [{ rate_pct: '21', base: '1000.00', vat: 'abc' }] }) },
    { name: 'payer: recap wins over totals', input: base({ totals: { gross: '1210.00', vat: '0.00' } }) },
    { name: 'payer: zero recap, positive totals', input: base({ vat_recap: [{ rate_pct: '0', base: '1000.00', vat: '0.00' }] }) },
    { name: 'payer: rate unreadable, vat readable', input: base({ vat_recap: [{ rate_pct: 'x', base: '1000.00', vat: '210.00' }] }) },
    { name: 'payer: EUR', input: { ...base(), currency: 'EUR' } },
    { name: 'payer: non_document', input: { ...base(), document_class: 'non_document' } },
  ],
};
```

3. Create `buyer.ts`:

```ts
import type { ProtoOrg } from '../../src/index';
import { base, type Family, omit, type OrgSample } from './base';

const ICO_ONLY: ProtoOrg = { ico: '00006947', dic: null };
const DIC_ONLY: ProtoOrg = { ico: null, dic: 'CZ00006947' };
const buy = (ico: string | null, dic: string | null) => base({ buyer: { ico, dic } });
const none = buy(null, null);
const ofClass = (cls: string) => ({ ...none, document_class: cls });

export const ORG_SAMPLES: readonly OrgSample[] = [
  { ico: ' 000 069 47 ', dic: ' cz00006947 ' },
  { ico: null, dic: 'CZ00006947' },
  { ico: '', dic: null },
  { ico: null, dic: '  ' },
  { ico: null, dic: null },
  { ico: '\t00006947\n', dic: '\r\nCZ00006947\v\f' },
  { ico: ' 00006947 ', dic: null },
  { ico: '       　00006947', dic: null },
  { ico: '﻿00006947', dic: null },
  { ico: '\u008500006947', dic: null },
  { ico: '​00006947', dic: null },
  { ico: '᠎00006947', dic: null },
  { ico: '00006947', dic: 'cz 0000 6947' },
  { ico: '0000ab', dic: 'de123456789' },
];

export const BUYER: Family = {
  name: 'buyer',
  keys: [
    'proto.check.buyer.supplier_is_me', 'proto.check.buyer.pass',
    'proto.check.buyer.other_firm', 'proto.check.buyer.missing',
  ],
  cases: [
    { name: 'buyer: my ico', input: base() },
    { name: 'buyer: no org', input: base(), org: null },
    { name: 'buyer: other ico', input: buy('25596641', null) },
    { name: 'buyer: other dic', input: buy(null, 'CZ12345678') },
    { name: 'buyer: my dic', input: buy(null, 'CZ00006947') },
    { name: 'buyer: my ico, other dic', input: buy('00006947', 'CZ12345678') },
    { name: 'buyer: other ico, my dic', input: buy('25596641', 'CZ00006947') },
    { name: 'buyer: empty ico string', input: buy('', null) },
    { name: 'buyer: spaced ico', input: buy('000 069 47', null) },
    { name: 'buyer: lowercase dic', input: buy(null, 'cz00006947') },
    { name: 'buyer: supplier is me by ico', input: base({ supplier: { ico: '00006947', dic: 'CZ25596641', country: 'CZ' }, buyer: { ico: '25596641', dic: null } }) },
    { name: 'buyer: supplier is me by dic', input: base({ supplier: { ico: '25596641', dic: 'CZ00006947', country: 'CZ' } }) },
    { name: 'buyer: supplier is me, dic-only org', input: base({ supplier: { ico: '25596641', dic: 'CZ00006947', country: 'CZ' } }), org: DIC_ONLY },
    { name: 'buyer: supplier is me, ico-only org', input: base({ supplier: { ico: '00006947', dic: null, country: 'CZ' } }), org: ICO_ONLY },
    { name: 'buyer: supplier ids null', input: base({ supplier: { ico: null, dic: null, country: 'CZ' } }) },
    { name: 'buyer: missing on invoice', input: none },
    { name: 'buyer: missing on credit note', input: ofClass('received_credit_note') },
    { name: 'buyer: missing on proforma', input: ofClass('received_proforma') },
    { name: 'buyer: missing on advance tax doc', input: ofClass('received_advance_tax_doc') },
    { name: 'buyer: missing on receipt', input: ofClass('received_receipt') },
    { name: 'buyer: missing, class absent', input: omit(none, 'document_class') },
    { name: 'buyer: missing, non_document', input: ofClass('non_document') },
    { name: 'buyer: missing, unreadable', input: ofClass('unreadable') },
    { name: 'buyer: buyer object absent', input: omit(base(), 'buyer') },
    { name: 'buyer: ico-only org vs buyer dic', input: buy(null, 'CZ12345678'), org: ICO_ONLY },
    { name: 'buyer: dic-only org vs buyer ico', input: buy('25596641', null), org: DIC_ONLY },
    { name: 'buyer: dic-only org, buyer both', input: buy('25596641', 'CZ00006947'), org: DIC_ONLY },
    { name: 'buyer: empty org', input: base(), org: { ico: null, dic: null } },
    { name: 'buyer: other firm on non_document', input: { ...buy('25596641', null), document_class: 'non_document' } },
    { name: 'buyer: other firm on receipt', input: { ...buy('25596641', null), document_class: 'received_receipt' } },
  ],
};
```

4. Edit `families.ts`. Anchors and diff:

```diff
 import type { Family, FromFieldsCase, OrgSample, RowsCase } from './base';
+import { BUYER, ORG_SAMPLES } from './buyer';
 import { DATES } from './dates';
 import { DIC_SAMPLES, ICO_SAMPLES, IDENTIFIERS } from './identifiers';
 import { PAID } from './paid';
+import { PAYER } from './payer';
+import { VAT } from './vat';

-export const FAMILIES: readonly Family[] = [IDENTIFIERS, DATES, PAID];
-export { DIC_SAMPLES, ICO_SAMPLES };
-export const ORG_SAMPLES: readonly OrgSample[] = [];
+export const FAMILIES: readonly Family[] = [IDENTIFIERS, DATES, PAID, VAT, PAYER, BUYER];
+export { DIC_SAMPLES, ICO_SAMPLES, ORG_SAMPLES };
```

   Keep the `OrgSample` type import only if typecheck still needs it; if lint/typecheck reports it unused, remove `OrgSample` from that import line.
5. Regenerate: `UPDATE_VECTORS=1 pnpm --filter @shoebox/validation test -- validation-vectors 2>&1 | tail -30` → 3 passed. Then run §6.

## 5. Do not touch

`packages/validation/src/`, existing tests, `base.ts`, `build.ts`, the 0132 family files, `packages/domain`. No new dependency. Hard rule 4.

## 6. Commands

- `pnpm --filter @shoebox/validation test 2>&1 | tail -30` → all pass
- `pnpm --filter @shoebox/validation typecheck 2>&1 | tail -30` → clean
- `python3 scripts/pii_guard.py --all testdata/validation-vectors-v1.json 2>&1 | tail -30` → exit 0
- `git diff --stat 2>&1 | tail -30` → only the §3 files

## 7. Acceptance

- [ ] Six families in the JSON; key-coverage test passes for all 29 message keys
- [ ] `org` has 14 samples
- [ ] typecheck clean, PII guard clean

## 8. Stop and ask

Stop if: the key-coverage test fails (report family and key; do not add or change a case without asking); a case throws inside `runProtoChecks` (report its name: a throw is a finding, not something to remove silently); typecheck rejects a case; 25 tool calls.

## 9. Report

`docs/tasks/0133-report.md`, 600 tokens max: files changed, command tails, §7 ticked, case count per family, and the TypeScript results of these cases (severity and key) because the Go reviewer needs them: `vat: rate 21.004 keys to 21`, `vat: issue 2024 rate 15` (which `date` param), `vat: EUR sum diff 0.50`, `missing: tiny vat 0.001`, `buyer: empty org`.

## Risk list

`testdata/validation-vectors-v1.json` (VAT and buyer truth for 0137–0139).

## Owner steps

None.
