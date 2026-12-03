# 0249: Shadow-mode runbook for the owner (click-by-click) and weekly check routine

Status: todo
Ticket: GO-49 | Depends on: 0240, 0241, 0242, 0244, 0246, 0253 | Base commit: 0374ca9 | Branch: task/0249-shadow-runbook | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Write `docs/context/runbook-go-shadow.md`: the numbered, plain-word steps by which the owner turns shadow mode on, checks it daily, and ends it, with stop conditions. A document only: the executor deploys nothing and sets no secret.

## 2. Context

- Facts to put in (all from earlier briefs; do not open other files): TypeScript worker keeps serving production; new env on it: `SHADOW_CAPTURE=1` (0242). New service: a second worker pool running the image of 0253 built with `CMD=shadow`, env `SHOEBOX_MODE=shadow`, `SHADOW_DATABASE_URL` (login of role `shadow_runner`, 0241 owner steps), `DATABASE_URL` is NOT set on it (the runner needs only the shadow URL), `SHADOW_POLL=60s`, `PORT=8080`, `SHOEBOX_LOG_LEVEL=info`, `SHOEBOX_RULES_PATH` default. Region `europe-west1`, one instance, no autoscaling. The report command `cmd/shadowreport` (0246) runs from the owner's terminal or a one-off job with `SHADOW_DATABASE_URL`; exit 0 PASS, 1 FAIL. Thresholds from `docs/tasks/0240-design.md` (copy the final numbers from its Thresholds section; if the file is absent STOP).
- Style: AGENTS.md says the owner gets "numbered click-by-click steps in plain words". Cloud console labels may differ from the text: start the runbook with "If a button or label differs from this text, stop and tell the orchestrator; do not guess".
- Sections (exact): 1 What shadow mode is, in 5 lines (no jargon); 2 Before you start (checklist: migration applied, `shadow_runner` login created, image built and in the registry, TS capture merged); 3 Turn it on (steps: set the TypeScript worker variable and deploy a new revision; create the shadow worker pool from the image; set the 7 variables; start it; verify health shows OK; upload one sample document and see a `shadow_results` row appear within 3 minutes: where to look); 4 Every day for 7 days (one command, what OK looks like, what to do on FAIL: stop and paste the output of `shadowreport --json` into the chat); 5 Stop conditions (any `mismatch`, `go_error`, `key_mismatch`, `payload_invalid`; shadow pool unhealthy for 10 minutes; production document processing slower than before: turn capture off first); 6 Turn it off (set `SHADOW_CAPTURE` back, stop the shadow pool, run `shadowreport --purge-older-than 14d --confirm` after the verdict); 7 What the owner decides after PASS (go to 0250).
- Each step: one action, expected result in one line, and the line "If not: <what to do>".

## 3. Files

| Path | Action | What |
|---|---|---|
| docs/context/runbook-go-shadow.md | create | the runbook (at most 150 lines) |
| docs/context/status.md | edit | add one line under the current work list: `Go shadow runbook: docs/context/runbook-go-shadow.md` (5 lines max rule; replace the oldest line if needed) |

No other file may change.

## 4. Steps

1. Read only the Thresholds section of `docs/tasks/0240-design.md` (`grep -n "^## " docs/tasks/0240-design.md` then the range).
2. Write the runbook with the sections of §2, every step numbered.
3. Edit status.md with the smallest edit. Run §6.

## 5. Do not touch

Everything else. No secrets or example passwords in the runbook (use `<password from your password manager>`).

## 6. Commands

- `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] Runbook has the 7 sections, every step has an expected result and an "If not" line
- [ ] No hostnames, keys or passwords written out
- [ ] Lint passes

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0249-report.md`, 600 tokens max, as in 0100.

## Risk list

`docs/context/runbook-go-shadow.md` (owner follows it against production).

## Owner steps

After merge: follow the runbook yourself, step 1 onward. Tell the orchestrator at each stop condition.
