# 0075: Supplier templates (regex fast path before the AI read)

Status: todo
Ticket: none (owner request 2026-12-03, decisions `[reuse]`) | Depends on: none | Base commit: branch head | Branch: task/0075-supplier-templates | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a pure, dependency-free module that matches a document's text to a per-supplier regex template and pulls out fields (invoice number, date, amounts) without calling the AI. Repeat suppliers then cost nothing to read. Output is a **suggestion** only (rule 2): it never sets `ready`; M03 checks still run (wiring is a later brief).

## 2. Context

- Idea and design ported (not copied) from invoice2data (MIT, https://github.com/invoice-x/invoice2data, `src/invoice2data/extract/invoice_template.py`, branch `master`). The commit SHA was not visible when read: record it in the report. Because this is a re-implementation of the same design, add the header comment in §4 step 1.
- Money is never a float (rule 1): amounts leave this module as normalized **decimal strings** like `"1234.50"`. The caller turns them into `Money`.
- Template shape (JSON, no YAML dependency, rule 7): `issuer`, `keywords` (regex strings, all must match), `excludeKeywords` (any match rejects), `fields` (name → regex with one capture group), `options`, `requiredFields`.
- Keyword matching: each keyword is compiled as a case-insensitive regex; if it does not compile, fall back to a case-insensitive substring test (as invoice2data does).
- Field names starting `amount` are normalized as decimals; names starting `date` or ending `Date` are parsed as dates; others stay raw text (trimmed).
- Text preparation (`options`, all default false): `removeAccents` (NFKD, drop U+0300–U+036F), `lowercase`, `removeWhitespace` (delete spaces). Keywords and field regexes run on the prepared text with the `i` flag.
- `options.decimalSeparator`: `"."` (default) or `","`. `options.dateFormats`: default `["DD.MM.YYYY","YYYY-MM-DD"]`; tokens `YYYY DD D MM M`; spaces in a format match `\s*`.

## 3. Files

| Path | Action | What |
|---|---|---|
| `packages/extraction/src/templates/supplier-template.ts` | create | types + `matchTemplate`, `extractFields`, `normalizeDecimal`, `parseDate` |
| `packages/extraction/src/templates/supplier-template.test.ts` | create | the test file below (do not edit) |
| `packages/extraction/src/index.ts` | edit | add one export line |

No other file may change.

## 4. Steps

1. Create `supplier-template.ts`. First lines: `// Design after invoice2data (MIT, Copyright (c) invoice2data contributors), https://github.com/invoice-x/invoice2data. Re-implemented in TypeScript.` Export exactly:
   - `type SupplierTemplate = { issuer: string; keywords: string[]; excludeKeywords?: string[]; fields: Record<string, string>; requiredFields?: string[]; options?: { removeAccents?: boolean; lowercase?: boolean; removeWhitespace?: boolean; decimalSeparator?: '.' | ','; dateFormats?: string[] } }`
   - `type TemplateResult = { source: 'template'; issuer: string; fields: Record<string, string>; missing: string[] }`
   - `matchTemplate(text: string, templates: readonly SupplierTemplate[]): SupplierTemplate | null` (first match in array order; text prepared per that template's options).
   - `extractFields(text: string, template: SupplierTemplate): TemplateResult` (never throws; `missing` lists every field whose regex is invalid, does not match, or fails normalization).
   - `normalizeDecimal(raw: string, decimalSeparator: '.' | ','): string | null` (remove spaces and U+00A0; for `,` remove `.` then turn `,` into `.`; for `.` remove `,`; accept only `-?\d+(\.\d+)?`, else null).
   - `parseDate(raw: string, formats: readonly string[]): string | null` (ISO `YYYY-MM-DD`; reject impossible calendar dates such as 31.02.2026).
   Run: `pnpm --filter @shoebox/extraction test -- supplier-template 2>&1 | tail -30` (expect all green).
2. Edit `packages/extraction/src/index.ts`: add `export * from './templates/supplier-template';`. Run the typecheck command from §6.

Test file `supplier-template.test.ts` (copy exactly):

```ts
import { describe, expect, it } from 'vitest';
import {
  extractFields,
  matchTemplate,
  normalizeDecimal,
  parseDate,
  type SupplierTemplate,
} from './supplier-template';

const alza: SupplierTemplate = {
  issuer: 'Alza.cz a.s.',
  keywords: ['Alza\\.cz'],
  excludeKeywords: ['dobropis'],
  fields: {
    invoiceNumber: 'Faktura č\\.\\s*(\\d+)',
    date: 'Datum vystavení:\\s*([\\d.]+)',
    amountTotal: 'Celkem:\\s*([\\d ]+,\\d{2})',
  },
  requiredFields: ['invoiceNumber', 'amountTotal'],
  options: { decimalSeparator: ',' },
};

const text = 'Alza.cz a.s.\nFaktura č. 2026001\nDatum vystavení: 05.03.2026\nCelkem: 1 234,50 Kč';

describe('matchTemplate', () => {
  it('matches when all keywords are present', () => {
    expect(matchTemplate(text, [alza])?.issuer).toBe('Alza.cz a.s.');
  });
  it('rejects on an exclude keyword', () => {
    expect(matchTemplate(`${text}\ndobropis`, [alza])).toBeNull();
  });
  it('rejects when a keyword is missing', () => {
    expect(matchTemplate('Something else', [alza])).toBeNull();
  });
  it('falls back to substring when a keyword is not a valid regex', () => {
    const t: SupplierTemplate = { issuer: 'X', keywords: ['A(B'], fields: {} };
    expect(matchTemplate('xx a(b xx', [t])).not.toBeNull();
  });
});

describe('extractFields', () => {
  it('extracts text, date and amount as strings, never floats', () => {
    const r = extractFields(text, alza);
    expect(r.source).toBe('template');
    expect(r.fields.invoiceNumber).toBe('2026001');
    expect(r.fields.date).toBe('2026-03-05');
    expect(r.fields.amountTotal).toBe('1234.50');
    expect(r.missing).toEqual([]);
  });
  it('reports missing required fields', () => {
    const r = extractFields('Alza.cz a.s.\nDatum vystavení: 05.03.2026\nCelkem: 10,00 Kč', alza);
    expect(r.missing).toEqual(['invoiceNumber']);
  });
  it('does not throw on an invalid field regex', () => {
    const t: SupplierTemplate = { issuer: 'X', keywords: ['x'], fields: { a: '(' } };
    expect(extractFields('x', t).missing).toContain('a');
  });
  it('applies removeAccents and lowercase options', () => {
    const t: SupplierTemplate = {
      issuer: 'Škoda',
      keywords: ['skoda'],
      fields: { invoiceNumber: 'cislo (\\d+)' },
      options: { removeAccents: true, lowercase: true },
    };
    expect(matchTemplate('ŠKODA Auto Číslo 77', [t])).not.toBeNull();
    expect(extractFields('ŠKODA Auto Číslo 77', t).fields.invoiceNumber).toBe('77');
  });
});

describe('normalizeDecimal', () => {
  it('handles comma decimals with space thousands', () => {
    expect(normalizeDecimal('1 234,50', ',')).toBe('1234.50');
  });
  it('handles dot decimals with comma thousands', () => {
    expect(normalizeDecimal('1,234.50', '.')).toBe('1234.50');
  });
  it('rejects garbage', () => {
    expect(normalizeDecimal('12a', '.')).toBeNull();
  });
});

describe('parseDate', () => {
  it('parses DD.MM.YYYY', () => {
    expect(parseDate('05.03.2026', ['DD.MM.YYYY'])).toBe('2026-03-05');
  });
  it('parses D. M. YYYY', () => {
    expect(parseDate('5. 3. 2026', ['D. M. YYYY'])).toBe('2026-03-05');
  });
  it('rejects impossible dates', () => {
    expect(parseDate('31.02.2026', ['DD.MM.YYYY'])).toBeNull();
  });
});
```

## 5. Do not touch

`packages/domain/**` (rates stay in `packages/domain/rules`), `packages/extraction/src/llm/**`, any `package.json`, any lockfile. No new dependency. No document content in logs (rule 4).

## 6. Commands

- `pnpm --filter @shoebox/extraction test -- supplier-template 2>&1 | tail -30` → all tests pass.
- `pnpm --filter @shoebox/extraction typecheck 2>&1 | tail -30` → no errors.
- M02 area: `pnpm eval --quick 2>&1 | tail -30` → unchanged (this module is not wired in).

## 7. Acceptance

- [ ] Both commands above are green.
- [ ] The header attribution comment is present.
- [ ] No `number` is used for an amount anywhere in the file (grep `parseFloat|Number(` returns nothing).

## 8. Stop and ask

As in the template: an excerpt is not found, a test fails twice or seems wrong, a dependency seems needed, a file outside §3 needs a change.

## 9. Report

`docs/tasks/0075-report.md`, per the template. Include the invoice2data commit SHA you can see on the repo page, or "not visible".

## Risk list (for the reviewer)

`parseDate` (calendar validation), `normalizeDecimal` (separator handling): both feed money and deadlines later.

## Owner steps

None.
