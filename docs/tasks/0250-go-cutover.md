# 0250: Cut-over runbook with rollback, owner steps and the point-of-no-return rules (gate G4)

Status: todo
Ticket: GO-50 | Depends on: 0198, 0247, 0248, 0251, 0253, 0189 | Base commit: 0374ca9 | Branch: task/0250-go-cutover | PR base: main
Executor: Sonnet 5.5 (reason: the plan must be checked against the pg-boss behaviour in 0189 and against the real worker code for any state a half-run job can leave; a wrong sequence loses or duplicates documents; owner asked for Sonnet on the cut-over) | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Write `docs/context/runbook-go-cutover.md`: the exact order of actions that moves the production queue from the TypeScript worker to the Go worker, how to prove each step, when to roll back, and how. The owner executes it; no deploy by the executor.

## 2. Context

- Inputs: `docs/tasks/0189-decision.md` (g) cut-over recipe and (h) rollback recipe, `docs/tasks/0240-design.md` (verdict thresholds), `docs/tasks/0251-go-cutoverctl.md` (commands), `docs/tasks/0253-go-worker-image.md` (image), `docs/context/runbook-go-shadow.md` (style and wording of owner steps), `docs/tasks/go-migration-plan.md` (gates). Read those, plus `apps/worker/src/doc-extract/handler.ts` lines 55 to 100 for the states a half-run job can leave (`extracting`, no save) and `apps/worker/src/worker.ts` `stop()` (graceful, 30 s).
- Facts: exactly one runtime may claim jobs at any time; the web app (TypeScript) keeps enqueuing with pg-boss throughout; Go never alters queue options or `pgboss.version`; queues created by TypeScript already exist; the TypeScript worker image and revision must stay deployable until G4 is closed; the pg-boss maintenance of TypeScript stops when its worker stops, so Go maintenance (0247) must be running before the first job expires; `ops.heartbeat` must complete under Go within 2 minutes; documents left in `extracting` by a stopped runtime are re-read by the retried job (handler accepts `received` and `extracting`).
- Required structure of the runbook (all numbered, plain words, expected result and "If not" on every step): 1 Go/no-go checklist (G0 to G3 evidence the owner pastes into the chat; `cutoverctl preflight` all PASS; a database backup point confirmed in the Supabase dashboard; a quiet time window of 60 minutes; the TypeScript image tag noted for rollback); 2 The switch in this order: freeze other deploys; stop the TypeScript worker (scale to zero, wait the 30 s grace); `cutoverctl preflight --require-drained`; start the Go worker pool; `cutoverctl status` shows heartbeat; one sample document upload reaches `ready`; watch 30 minutes with `cutoverctl status --watch 30s`; 3 Rollback triggers (each measurable: health 503 for 3 minutes; a `doc.extract` job in `failed` that the TypeScript worker would not have failed; documents stuck in `extracting` over 5 minutes; heartbeat missing 3 minutes; any shadow-style mismatch reported by a user); 4 Rollback steps (stop Go pool; start the TypeScript worker from the noted image; wait for its first heartbeat; jobs left `active` by Go are expired and retried by TypeScript maintenance after the expiry time of 0189 (d): say how long; confirm with `cutoverctl status`; file `docs/tasks/rollback-<date>.md` with what happened); 5 After the switch (7 days of daily `cutoverctl status`; do not delete anything; then 0252); 6 What can NOT be rolled back (anything the Go worker wrote to documents stays; it is identical by G3; list the tables) and the decision to accept this.
- Also produce in the runbook a table "who may do what": the owner runs all deploy and scale commands; the orchestrator only reads outputs pasted in chat.

## 3. Files

| Path | Action | What |
|---|---|---|
| docs/context/runbook-go-cutover.md | create | the runbook (at most 220 lines) |
| docs/context/status.md | edit | one line pointing to the runbook (5 lines max rule) |

No other file may change.

## 4. Steps

1. Read the inputs of §2 (ranges only; `grep -n "^## "` first).
2. Check each statement of §2 "Facts" against the decision document and the code; write down any that is false or unverified in the runbook section "Assumptions to verify" (with the file and line you checked).
3. Write the runbook with the structure of §2. Every step is one action with a command or a console click, an expected result, and "If not".
4. Edit status.md. Run §6.

## 5. Do not touch

Everything else; no code. No real hostnames, keys or passwords.

## 6. Commands

- `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] All six parts present; every step has expected result and "If not"
- [ ] "Assumptions to verify" lists each fact of §2 as verified (with source) or unverified
- [ ] Rollback has a time estimate and does not need any code change

## 8. Stop and ask

Stop if: the decision document (0189) says Go cannot take over a queue that TypeScript created (then the runbook cannot be written: report why); the TypeScript worker can leave state that Go cannot re-read; 25 tool calls.

## 9. Report

`docs/tasks/0250-report.md`, 600 tokens max, as in 0100.

## Risk list

`docs/context/runbook-go-cutover.md` (production switch; reviewer walks the order step by step).

## Owner steps

1. Do not start until G3 is PASS (`shadowreport` exit 0) and the orchestrator confirms in the chat.
2. Follow `docs/context/runbook-go-cutover.md` from step 1. Do each step yourself; paste the output of every `cutoverctl` command into the chat.
3. At a rollback trigger, do part 4 at once and tell the orchestrator.
4. After 7 quiet days, tell the orchestrator "close G4": that releases brief 0252.
