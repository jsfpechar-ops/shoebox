# 0178: G2 parity run: Go vs TypeScript extraction on golden-v1 (judgement)

Status: todo
Ticket: GO-42 | Depends on: 0165, 0167, 0168, 0170, 0172, 0173, 0174, 0175, 0177 | Base commit: 0c9c758 | Branch: task/0178-go-parity-run | PR base: main
Executor: Sonnet 5.5 | Reason: judging whether differences are real regressions or label or tolerance issues is a parity judgement, not mechanical work | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Run the Go extraction against the 20 golden documents in two parts and write a parity verdict for the owner: (A) the LLM path, Go replay over cassettes vs the TypeScript result on the same cassettes within the stated tolerance; (B) the deterministic stages (ISDOC, QR, text layer, merge) vs the golden labels. No live call is made in this brief.

## 2. Context

- **Owner precondition.** Golden cassettes must exist: `ls testdata/golden-v1/cassettes | head -3`. None -> STOP: "needs owner step: record cassettes (`pnpm eval --record`, needs an Anthropic key, dev budget) and commit them". Everything below is replay only.
- **Tolerance (proposal, owner confirms in decisions)**: Part A: Go per-field accuracy must equal the TypeScript per-field accuracy exactly (same cassettes, same parser, same scorer: any difference is a bug, tolerance 0); the overall percent may not differ at all. Part B: no tolerance on identifiers, dates and amounts: every deterministic candidate that disagrees with a label is listed.
- Part A procedure: (1) TypeScript side: `pnpm --filter @shoebox/testkit test -- go-score 2>&1 | tail -30` proves the TS scorer vectors exist; run the TS scoring of the cassette results with the existing proto tooling (`grep -rn "scoreProto\|parseProtoResults" packages/testkit/src | head`; use the function that takes documents and returns `Accuracy`), through a small **scratch script outside the repo** (`$TMPDIR`, executed with `node scripts/eval.mjs`'s Vite loader pattern; do not add it to the repo) that writes `$TMPDIR/ts-accuracy.json` with per-field `correct`, `scored`, `percent` for the 20 documents. (2) Go side: `cd backend && go run ./cmd/eval --quick --out "$TMPDIR/go" 2>&1 | tail -30` (0177) and read per-field results from `$TMPDIR/go/eval-report.json`. (3) Compare field by field; list every difference with file name and field (no values).
- Part B procedure: a throwaway Go test (`backend/internal/extraction/parity_test.go`, new file, package `extraction_test`, **committed**: it is the regression check) that for each golden PDF runs: ISDOC (only the four fixtures in `testdata/isdoc` exist: use those, expected values from their own XML plus label totals), QR (`qr.Extract` + `qr.Parse`, 0174; skipped with `t.Skip` and a printed reason when `pdftoppm` is absent), text layer (`textlayer` + `textex.Identifiers`/`Labelled`, 0172/0173), then `merge.Merge` (0175) and compares to labels via `golden.Load`: for each label field that has a value (`supplier ico`, `document_number`, `issue_date`, `due_date`, `currency`, `total_gross` as decimal-equal) record `match|miss|wrong`. Table output through `t.Logf` as counts per field and the list of file names with `wrong` (no values). Assertions: **wrong = 0** for amounts, identifiers and dates (a deterministic stage must prefer no value to a wrong value); `miss` allowed, reported as coverage per field.
- Judgement you must write (report, 400 tokens): for each difference decide: (a) Go bug (fix belongs to a follow-up brief naming the file), (b) TypeScript bug or label error (propose, owner decides), (c) accepted deviation. Known accepted deviation already recorded: upper-casing of `ß` (see 0157/0163). Never edit labels, never edit TypeScript.
- Tool-call budget: Part A first (cheap), then Part B; if either part needs more than 12 tool calls stop and report what is done.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/extraction/parity_test.go | create | Part B check |
| docs/tasks/0178-report.md | create | the verdict |

## 4. Steps

1. Check the precondition. 2. Part A. 3. Part B (write the test first, run it, list results; do not weaken assertions to pass: report). 4. Write the verdict.

## 5. Do not touch

`packages/`, `testdata/` (read only), existing Go packages (a bug found is reported, not fixed). No dependency. No live LLM call; no document text in the report (hard rule 4).

## 6. Commands

- `cd backend && go test ./internal/extraction/ 2>&1 | tail -30`
- `cd backend && go test ./... 2>&1 | tail -30` -> ok
- `cd backend && go run ./cmd/eval --quick --out "$TMPDIR/go" 2>&1 | tail -30`

## 7. Acceptance

- [ ] Part A: per-field table Go vs TS, differences listed with a classification (a/b/c)
- [ ] Part B: `wrong = 0` for amounts, identifiers, dates, or each exception listed
- [ ] Verdict line: `G2 parity: PASS | FAIL | BLOCKED (cassettes)` with the reason in one sentence

## 8. Stop and ask

Stop if: no cassettes; a wrong deterministic value is found (report it, do not patch); the TS scratch script needs a repo change; 25 tool calls.

## 9. Report

`docs/tasks/0178-report.md` as in 0100, up to 800 tokens: verdict, the Part A table (field, TS percent, Go percent), Part B coverage per field, differences with classification.

## Risk list

`parity_test.go` is a gate artefact: it decides the claim "Go equals TypeScript" before the TypeScript code is retired.

## Owner steps

1. Record the golden cassettes once (`pnpm eval --record`, needs `ANTHROPIC_API_KEY`) and commit them.
2. Add a decisions line confirming the tolerance (Part A zero difference; Part B zero wrong).
