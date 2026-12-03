# 0134: Validation conformance vectors, part 3 (stored rows, recheck input)

Status: todo
Ticket: GO-05 | Depends on: 0133 | Base commit: 0c9c758 | Branch: task/0134-validation-vectors-stored | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add vectors for the two helpers in `packages/validation/src/proto-checks/stored.ts`: `validationRowsOf` (check results → `validation_results` rows) and `checkInputFromFields` (stored `document_fields` → check input, used when a user corrects a value and the checks re-run). A wrong Go port here would silently drop VAT lines on re-check and let a document reach `ready`.

## 2. Context

- Framework from 0132/0133: `packages/validation/test/vectors/families.ts` exports `FROM_FIELDS_CASES` and `ROWS_CASES` (empty today); `build.ts` already turns them into `fromFields: [{ name, fields, documentClass, input }]` and `rows: [{ name, results, rows }]`.
- Behaviour to probe (stored.ts, read only): recap indexes come from keys matching `/^vat_recap\[(\d+)\]\./`, converted with `Number(...)`, sorted numerically; a line is kept only if `vat_recap[${n}].rate_pct`, `.base` and `.vat` all exist (so `vat_recap[02].x` is dropped, because the lookup key is `vat_recap[2].x`); flags appear only if one of the three flag keys exists, each is `=== 'true'`; `document_class` only when given; `issues` is always `[]`. `validationRowsOf` drops passes, `ruleId = 'PROTO_' + id.toUpperCase()`, `ruleVersion: 1`, fail → `blocking`, anything else → `warning`, params get `messageKey`.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/validation/test/vectors/stored.ts | create | the two case lists |
| packages/validation/test/vectors/families.ts | edit | use them |
| testdata/validation-vectors-v1.json | edit | regenerated |

No other file may change.

## 4. Steps

1. Create `packages/validation/test/vectors/stored.ts`:

```ts
import type { ProtoCheckResult } from '../../src/index';
import type { FromFieldsCase, RowsCase } from './base';

const line = (n: string, rate: string, b: string, vat: string) => ({
  [`vat_recap[${n}].rate_pct`]: rate,
  [`vat_recap[${n}].base`]: b,
  [`vat_recap[${n}].vat`]: vat,
});

export const FROM_FIELDS_CASES: readonly FromFieldsCase[] = [
  {
    name: 'fields: stored.test example',
    fields: {
      'supplier.ico': '27082440', 'dates.issue_date': '2026-10-01', currency: 'CZK',
      'totals.gross': '1210', ...line('10', '12', '100', '12'), ...line('2', '21', '1000', '210'),
      'vat_recap[3].rate_pct': '21', 'flags.paid_text': 'true',
    },
    documentClass: 'received_invoice',
  },
  { name: 'fields: empty', fields: {} },
  { name: 'fields: empty with class', fields: {}, documentClass: 'received_receipt' },
  {
    name: 'fields: every scalar',
    fields: {
      'supplier.ico': '25596641', 'supplier.dic': 'CZ25596641', 'supplier.country': 'CZ',
      'buyer.ico': '00006947', 'buyer.dic': 'CZ00006947', 'dates.issue_date': '2026-09-12',
      'dates.duzp': '2026-09-12', 'dates.due_date': '2026-09-26', currency: 'CZK',
      'totals.gross': '1210.00', 'totals.vat': '210.00', 'payment.method': 'card',
      ...line('0', '21', '1000.00', '210.00'),
    },
    documentClass: 'received_invoice',
  },
  { name: 'fields: empty strings stay strings', fields: { 'supplier.ico': '', currency: '', 'totals.gross': '' } },
  { name: 'fields: one flag true', fields: { 'flags.reverse_charge_text': 'true' } },
  { name: 'fields: flag TRUE and 1 are false', fields: { 'flags.non_vat_payer_text': 'TRUE', 'flags.paid_text': '1' } },
  { name: 'fields: flag false', fields: { 'flags.paid_text': 'false' } },
  {
    name: 'fields: recap order 10, 2, 0, 1',
    fields: { ...line('10', '0', '5', '0'), ...line('2', '12', '100', '12'), ...line('0', '21', '1000', '210'), ...line('1', '21', '10', '2.10') },
  },
  { name: 'fields: leading zero index dropped', fields: line('02', '21', '1000', '210') },
  { name: 'fields: 02 and 2 together', fields: { ...line('02', '12', '1', '1'), ...line('2', '21', '1000', '210') } },
  {
    name: 'fields: incomplete lines dropped',
    fields: { 'vat_recap[0].rate_pct': '21', 'vat_recap[0].base': '1000', 'vat_recap[1].vat': '12', 'vat_recap[2].extra': 'x' },
  },
  { name: 'fields: key without dot ignored', fields: { 'vat_recap[0]rate_pct': '21', ...line('1', '21', '100', '21') } },
  { name: 'fields: empty recap values kept', fields: line('0', '', '', '') },
  { name: 'fields: unknown keys ignored', fields: { foo: 'bar', 'supplier.name': 'X', 'lines[0].gross': '1' } },
  { name: 'fields: large index', fields: line('123', '12', '100', '12') },
];

const r = (id: string, severity: string, key: string, params: Record<string, unknown>) =>
  ({ id, severity, key, params }) as unknown as ProtoCheckResult;

export const ROWS_CASES: readonly RowsCase[] = [
  {
    name: 'rows: stored.test example',
    results: [
      r('ico', 'pass', 'proto.check.ico.pass', {}),
      r('vat_rate_math', 'fail', 'proto.check.vat_rate_math.fail', { rate: '21' }),
      r('dic_format', 'warn', 'proto.check.dic_format.warn', {}),
    ],
  },
  { name: 'rows: all passes', results: [r('paid', 'pass', 'proto.check.paid.card', {})] },
  { name: 'rows: numeric param', results: [r('vat_rate_missing', 'fail', 'proto.check.vat_rate_missing.unreadable_row', { row: 3 })] },
  { name: 'rows: empty', results: [] },
  {
    name: 'rows: order kept',
    results: [
      r('buyer', 'warn', 'proto.check.buyer.missing', {}),
      r('date_due', 'fail', 'proto.check.date.fail_due', { field: 'date_due', due: '2026-10-01', issue: '2026-10-19' }),
      r('vat_sum', 'warn', 'proto.check.vat_sum.warn', { total: '1210.16', sum: '1210.00', diff: '0.16' }),
    ],
  },
];
```

2. Edit `families.ts`:

```diff
-import type { Family, FromFieldsCase, OrgSample, RowsCase } from './base';
+import type { Family } from './base';
 import { BUYER, ORG_SAMPLES } from './buyer';
```
```diff
 import { PAYER } from './payer';
+import { FROM_FIELDS_CASES, ROWS_CASES } from './stored';
 import { VAT } from './vat';
```
```diff
-export { DIC_SAMPLES, ICO_SAMPLES, ORG_SAMPLES };
-export const FROM_FIELDS_CASES: readonly FromFieldsCase[] = [];
-export const ROWS_CASES: readonly RowsCase[] = [];
+export { DIC_SAMPLES, FROM_FIELDS_CASES, ICO_SAMPLES, ORG_SAMPLES, ROWS_CASES };
```

   If 0133 already removed `OrgSample` from the first import, apply the same result: the import line must end up as `import type { Family } from './base';`.
3. Regenerate: `UPDATE_VECTORS=1 pnpm --filter @shoebox/validation test -- validation-vectors 2>&1 | tail -30` → 3 passed. Check: `python3 -c "import json;d=json.load(open('testdata/validation-vectors-v1.json'));print(len(d['fromFields']),len(d['rows']))"` → `16 5`.
4. Run §6.

## 5. Do not touch

`packages/validation/src/`, existing tests, every other vector file. No new dependency.

## 6. Commands

- `pnpm --filter @shoebox/validation test 2>&1 | tail -30` → all pass
- `pnpm --filter @shoebox/validation typecheck 2>&1 | tail -30` → clean
- `python3 scripts/pii_guard.py --all testdata/validation-vectors-v1.json 2>&1 | tail -30` → exit 0

## 7. Acceptance

- [ ] `fromFields` has 16 cases, `rows` 5; the `fields: stored.test example` input equals the expectation in `test/stored.test.ts` (same recap order 2 then 10)
- [ ] All package tests pass; typecheck clean

## 8. Stop and ask

Stop if: an anchor in step 2 is not found (after applying the note); typecheck rejects a case; 25 tool calls.

## 9. Report

`docs/tasks/0134-report.md`, 600 tokens max: files changed, command tails, §7 ticked, and the TypeScript `input.vat_recap` for `fields: 02 and 2 together` and `fields: recap order 10, 2, 0, 1`.

## Risk list

`testdata/validation-vectors-v1.json` (`fromFields` is the re-check truth).

## Owner steps

None.
