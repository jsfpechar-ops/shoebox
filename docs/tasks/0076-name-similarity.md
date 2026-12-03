# 0076: Vendor-name similarity for the bank matcher

Status: todo
Ticket: none (owner request 2026-12-03, decisions `[reuse]`) | Depends on: none | Base commit: branch head | Branch: task/0076-name-similarity | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Add a pure function that scores how alike a bank-statement merchant name and a supplier name are (0 to 1). It is the `nameSim` input of the M07 scoring table (§4.6.3). Today `packages/bank` is an empty stub.

## 2. Context

- Approach taken from Midday's `calculateNameScore` (AGPL-3.0, Copyright (c) 2023-present Midday Labs AB, https://github.com/midday-ai/midday, file `packages/db/src/utils/transaction-matching.ts`). Only a prose summary of that function was read, not its source, so this brief specifies behavior and the code is written fresh. Record the commit SHA you see in the report, or "not visible".
- Rule: the score is an input to M07's explainable logistic score and never decides a match alone.
- Behavior, in order. `normalize(name)`: NFKD, drop U+0300–U+036F, lowercase; delete a trailing-domain suffix `\.(com|cz|eu|net|org)\b`; delete all `.`; replace every other non-alphanumeric run with a space; split on spaces; drop legal-form tokens `sro as bv ltd limited inc gmbh se llc`; drop empty tokens.
- `nameSimilarity(a, b)` = max of:
  - Jaccard of the two token sets (1 when identical);
  - containment: every token of the smaller set is in the larger set → `0.85`;
  - concatenated: tokens joined with no space are equal but token lists differ → `0.95`;
  - first-token prefix: first tokens share a prefix relation (one `startsWith` the other, the shorter at least 3 characters, equal counts) → `0.6`.
  Either side with no tokens → `0`.

## 3. Files

| Path | Action | What |
|---|---|---|
| `packages/bank/src/matcher/name-similarity.ts` | create | `normalizeName`, `nameSimilarity` |
| `packages/bank/src/matcher/name-similarity.test.ts` | create | tests below (do not edit) |
| `packages/bank/src/index.ts` | edit | add one export line |

No other file may change.

## 4. Steps

1. Create `name-similarity.ts` with header comment `// Behavior after Midday's name scoring (AGPL-3.0, Midday Labs AB), https://github.com/midday-ai/midday. Written fresh in TypeScript.` Export `normalizeName(name: string): string[]` and `nameSimilarity(a: string, b: string): number`. Run the test command (§6).
2. Add `export * from './matcher/name-similarity';` to `packages/bank/src/index.ts`. Run the typecheck.

Test file `name-similarity.test.ts` (copy exactly):

```ts
import { describe, expect, it } from 'vitest';
import { nameSimilarity, normalizeName } from './name-similarity';

describe('normalizeName', () => {
  it('drops legal forms, domains, accents and punctuation', () => {
    expect(normalizeName('Alza.cz a.s.')).toEqual(['alza']);
    expect(normalizeName('Cloudflare, Inc.')).toEqual(['cloudflare']);
    expect(normalizeName('ŠKODA Auto')).toEqual(['skoda', 'auto']);
  });
});

describe('nameSimilarity', () => {
  it('is 1 for the same name after normalization', () => {
    expect(nameSimilarity('Alza.cz a.s.', 'ALZA')).toBe(1);
    expect(nameSimilarity('Škoda Auto', 'SKODA AUTO')).toBe(1);
  });
  it('scores containment at 0.85', () => {
    expect(nameSimilarity('Google Cloud EMEA', 'Google')).toBe(0.85);
  });
  it('scores concatenated names at 0.95', () => {
    expect(nameSimilarity('Web Hosting', 'WebHosting')).toBe(0.95);
  });
  it('scores a shared first token at 0.6', () => {
    expect(nameSimilarity('Amazon Web Services', 'Amazon Prime')).toBe(0.6);
  });
  it('is 0 for unrelated or empty names', () => {
    expect(nameSimilarity('Tesco', 'Alza')).toBe(0);
    expect(nameSimilarity('', 'Alza')).toBe(0);
  });
  it('is symmetric', () => {
    expect(nameSimilarity('Google Cloud EMEA', 'Google')).toBe(nameSimilarity('Google', 'Google Cloud EMEA'));
  });
});
```

## 5. Do not touch

`packages/domain/**`, any `package.json`, lockfiles, the M07 spec. No new dependency.

## 6. Commands

- `pnpm --filter @shoebox/bank test -- name-similarity 2>&1 | tail -30` → all pass.
- `pnpm --filter @shoebox/bank typecheck 2>&1 | tail -30` → no errors.

## 7. Acceptance

- [ ] Both commands green.
- [ ] Attribution header present.

## 8. Stop and ask

As in the template. If a test seems wrong, stop and report it, do not edit the test.

## 9. Report

`docs/tasks/0076-report.md`, per the template.

## Risk list (for the reviewer)

None touches money. Check that the legal-form stoplist does not strip real names.

## Owner steps

None.
