# 0177: Go eval CLI for M02 (`--quick` equivalent over labels and cassettes)

Status: todo
Ticket: GO-41 | Depends on: 0160, 0161, 0163, 0165 | Base commit: 0c9c758 | Branch: task/0177-go-eval-cli | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create `backend/cmd/eval` (Go binary) that reproduces what `pnpm eval --quick` means for M02: load the golden labels, replay the recorded LLM cassettes through the Go proto pipeline (BuildRequest, cassette client, ParseExtraction, scorer), compute the M02 gate values and write `eval-report.json` and `eval-report.md`. Honest scope: the TypeScript `pnpm eval --quick` registers **no adapters** today (`DEFAULT_ADAPTERS = []`, every module SKIPs), so there is nothing to be byte-equal with; this CLI mirrors its flags, report shape and exit codes, and the Go side is the first real M02 measurement.

## 2. Context

- TypeScript source (read-only; read only these ranges): `packages/testkit/src/eval/cli.ts` (usage text lines 8 to 20 and `main`), `packages/testkit/src/eval/gates.ts` (the `M02.*` entries: `M02.field_accuracy` rule `min_pct 98`, `M02.invented_values` rule `zero`, `M02.line_sign` rule `all`, `M02.partner_name_similarity` rule `report`, `M02.escalation_rate`), `packages/testkit/src/eval/report.ts` (report JSON shape; `grep -n "export interface" report.ts`).
- Flags (same names): `--quick` (replay, default), `--record`, `--live` (both need `ANTHROPIC_API_KEY` through `llm` env resolution of 0159; in this brief they are accepted and implemented by calling the cassette client in the matching mode), `--out <dir>` (default `.`), `--set-dir <dir>` (default `testdata/golden-v1`, relative to the repository root found by walking up to `go.work`/`.git`), `--module M02` (only M02 is implemented; other modules print `SKIP (not ported)`). Exit codes: 0 every gate passed or skipped, 1 a gate failed, 2 usage or setup error.
- Pipeline per labelled document (proto path, M02 prototype): `proto.MediaTypeOf(file)`, read `<setDir>/docs/<file>`, `proto.BuildRequest(model, File, 0)`, cassette client in the chosen mode over `<setDir>/cassettes` (0160), `proto.ParseExtraction(response text)`, `score.ScoreDoc` (0165) against the label. A missing cassette in replay mode: if **no** cassette exists at all for the set, the module result is `SKIP` with note `no cassettes recorded` (exit 0); if some exist and some are missing, exit 2 listing the missing file names (not paths with content). The model is `claude-haiku-5-5` unless `--model` is given.
- Metrics (integers, rule 1): `M02.field_accuracy` = the 0165 `Accuracy` overall percent over the gated fields (every field except `not_tax_document`... use exactly the fields the TypeScript gate uses: read `packages/testkit/src/eval/gates.ts` and `packages/testkit/src/proto/score.ts` for which fields are gated and state your reading in the report; if unclear STOP); `M02.invented_values` = count of observations where a non-empty value was produced and the label says the field is absent (the TypeScript verdict `hallucinated`, `packages/testkit/src/proto/results.ts` `fieldVerdict` line 150; port it with a vector-free table test of five cases written from that function); `M02.line_sign`, `M02.escalation_rate`: `SKIP (needs M03 gate)`; `M02.partner_name_similarity`: report-only, the share of documents whose `NamesMatch` is true, per mille integer.
- Report JSON (field names as in TypeScript `EvalReport`; read `report.ts` and mirror: schema version, mode, set, per-module `status` (`pass|fail|skip`), per-gate `{id, label, value, rule, status}`, prompts hashes: `prompt.SystemSHA256()` or the meta hash from 0156, models). No document text, no expected or actual **values** in the report: only counts, ids (file names) and per-field `match` booleans. The markdown is a table of gates.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/eval/eval.go | create | `Run(ctx, Options) (Report, error)`, gates, verdicts |
| backend/internal/eval/report.go | create | JSON and markdown writers |
| backend/internal/eval/eval_test.go | create | tests (step 1) |
| backend/cmd/eval/main.go | create | flag parsing, exit codes (thin) |

## 4. Steps

1. `eval_test.go` first (package `eval`; the CLI `main` stays untested but thin). Tests with an in-memory cassette store (`llm.MemoryStore`, 0160) and a temp set directory built in the test (two tiny synthetic labels JSON copied in shape from `testdata/golden-v1/labels.json`, `grep -n` the keys; no real documents: use the 3 files of `testdata/go-parity/cassettes` shapes only if they fit, else construct requests with a 10-byte fake PDF):
   - all cassettes present and perfect -> field accuracy 100, invented 0, status pass, exit 0;
   - one wrong total -> accuracy below 100, `M02.field_accuracy` fail (98 gate) -> exit code 1; invented value counted once;
   - no cassettes at all -> module skip, exit 0, note text `no cassettes recorded`;
   - some missing -> setup error naming the file names, exit 2;
   - `Verdict` table (five cases from `fieldVerdict`: correct, format, wrong, missing, hallucinated);
   - report JSON contains no label values: marshal and `strings.Contains` for a unique sentinel value planted in the label (e.g. supplier name `SENTINEL-ZZ`) must be false;
   - the markdown renders every gate row; ids sorted.
2. Implement; do not edit the test. `main.go`: `os.Exit(code)` from `Run`.
3. Run section 6, then a smoke run: `cd backend && go run ./cmd/eval --quick --out "$TMPDIR" 2>&1 | tail -30` (the real set has no cassettes yet: expect SKIP and exit 0).

## 5. Do not touch

`packages/`, `scripts/eval.mjs`, `testdata/`. No dependency. Hard rule 4 (no values in output), hard rule 2 (the eval measures; it never marks anything `ready`).

## 6. Commands

- `cd backend && go test ./internal/eval/... 2>&1 | tail -30` -> ok
- `cd backend && go vet ./... 2>&1 | tail -30` -> clean
- `cd backend && go test ./... 2>&1 | tail -30` -> ok

## 7. Acceptance

- [ ] Test scenarios pass; smoke run exits 0 with `no cassettes recorded`
- [ ] No float in the package (`grep -n "float" backend/internal/eval/*.go | head` empty)
- [ ] Report written to `--out` as `eval-report.json` and `eval-report.md`

## 8. Stop and ask

Stop if: the gated field set cannot be determined from the two TypeScript files (report the lines); `report.ts` shape needs a field you cannot fill; a test fails twice; 25 tool calls.

## 9. Report

`docs/tasks/0177-report.md`, 600 tokens at most, as in 0100, plus the gated field list as you read it and any report field you left out.

## Risk list

`backend/internal/eval/eval.go` (the number that gates G2 parity: a wrong gate hides a regression).

## Owner steps

None (recording real cassettes is the owner step of 0178).
