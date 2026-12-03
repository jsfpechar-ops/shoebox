# 0101: Money conformance vectors from the TypeScript implementation

Status: todo
Ticket: GO-02 | Depends on: none | Base commit: 0374ca9 | Branch: task/0101-money-vectors | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Generate a JSON file of input/output vectors from the existing TypeScript `Money` and rounding code, plus a test that keeps it in sync. The Go port (0102) must reproduce every vector; this is gate G1. (`testdata/golden-v1` holds extraction labels, not money math, so it cannot be the gate.)

## 2. Context

TypeScript source of truth (read both, do not change them): `packages/domain/src/money/money.ts`, `packages/domain/src/money/rounding.ts`.
Operations to cover (all on CZK unless noted; amounts as decimal strings, never numbers):
- `round2, round0, floor0, ceil0, round100, floor100, roundCash(amount)`
- `vatForRate(base, ratePct)` with rates "21", "12", "0", "15.5"
- `add, subtract, multiply(factor), divide(divisor), compare`
- `roundingLineAllowed(diff)` default tolerance 1.00
- error cases: invalid literal ("1e3", "abc", ""), currency mismatch (CZK + EUR), divide by "0", negative rate, VAT rate over 100 → record `"error": "<ErrorClass name>"`.
Edge values for each rounding op: 0, -0, 0.005, 0.015, 0.025, 0.5, 1.5, 2.5, -0.5, -1.5, 49.99, 50, 50.01, 99.999, 1234567.895, 999999999999.995, -1234567.895.
Existing tests use `fast-check`; this brief uses fixed lists, no randomness.

## 3. Files

| Path | Action | What |
|---|---|---|
| packages/domain/scripts/gen-money-vectors.ts | create | prints the JSON |
| testdata/money-vectors-v1.json | create | generated, committed |
| packages/domain/test/money-vectors.test.ts | create | regenerates in memory and compares to the file |
| packages/domain/package.json | edit | script `gen:money-vectors` |

## 4. Steps

1. Create the generator: builds an array of `{ "op": string, "args": string[], "currency": "CZK", "result": string }` or `{..., "error": string }`, deterministic order, written with `JSON.stringify(x, null, 2) + "\n"`. Results are `Money.toString()` values (read `toString` in money.ts to see the exact format and use it unchanged).
2. Add the npm script and run `pnpm --filter @shoebox/domain gen:money-vectors` once to create the JSON file (script writes the file path given as argv[2]; the test imports the same builder function, so export it from the script file).
3. Create the test: builds vectors in memory and `expect(...).toEqual(JSON.parse(fs.readFileSync(path)))`. Also assert at least 150 vectors and that every op listed in §2 appears.
4. Run the commands in §6.

## 5. Do not touch

`packages/domain/src/`, any other test. No new dependency. Vectors contain no personal data.

## 6. Commands

- `pnpm --filter @shoebox/domain test -- money-vectors 2>&1 | tail -30` → pass
- `pnpm --filter @shoebox/domain typecheck 2>&1 | tail -30` → clean

## 7. Acceptance

- [ ] `testdata/money-vectors-v1.json` has ≥ 150 vectors covering every op in §2
- [ ] Test passes; editing one result in the JSON makes it fail (try once, revert)

## 8. Stop and ask

Stop if: an excerpt/function in §2 does not exist; the generator throws on a case you think is valid (record it as an error vector only if TypeScript itself throws); a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0101-report.md`, 600 tokens max, as in 0100. List any op where TypeScript behaviour surprised you (for example roundCash on negatives).

## Risk list

`testdata/money-vectors-v1.json` (money rounding truth).

## Owner steps

None.
