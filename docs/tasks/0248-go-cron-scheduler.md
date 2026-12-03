# 0248: Go cron scheduler for system jobs (Europe/Prague, one fire per slot)

Status: todo
Ticket: GO-48 | Depends on: 0191, 0192, 0198 | Base commit: 0374ca9 | Branch: task/0248-go-cron-scheduler | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Implement the minute-resolution cron scheduler that replaces `boss.schedule(name, cron, {}, {tz: "Europe/Prague"})`: parse 5-field expressions, fire each system job at most once per local minute, survive restarts and two instances without double fire. Stdlib only (no cron library, so no new dependency).

## 2. Context

- TypeScript: `registry.ts` registers a cron per system job via `boss.schedule(def.name, def.cron, {}, { tz: CRON_TIME_ZONE })`; `CRON_TIME_ZONE = 'Europe/Prague'`; today the only cron is `ops.heartbeat` `* * * * *`; M12 §4.2 lists others such as `retention.eml_purge` `10 3 * * *` (03:10 daily).
- Expression subset to support: five fields (minute 0-59, hour 0-23, day-of-month 1-31, month 1-12, day-of-week 0-7 with 0 and 7 Sunday); each field: `*`, number, `a-b`, `*/n`, `a-b/n`, comma lists of those; names (`MON`) are not supported (error). Standard rule: when both day-of-month and day-of-week are restricted (not `*`), a time matches if either matches.
- Behaviour: `Scheduler.Run(ctx)` wakes every 15 s, computes the current minute in the location (`time.LoadLocation("Europe/Prague")`; add `import _ "time/tzdata"` in the file so the distroless image has zone data), and for each job whose schedule matches and whose local wall-clock minute string (`2006-01-02T15:04`) is not the last fired one, calls `Producer.Send(ctx, name, "{}", SendOptions{ID: JobIDFromKey("cron:"+name+":"+localMinute), SingletonKey: "cron:"+name+":"+localMinute})` (the id makes a second instance or a restart a no-op). No catch-up of missed minutes (same as pg-boss: a stopped scheduler skips slots). Daylight saving: a local time that does not exist (spring, 2026-03-29 02:30) never fires; a local time that occurs twice (autumn, 2026-10-25 02:30) fires once (the local minute string dedupes).
- Does not write the `schedule` table of pg-boss (rollback to TypeScript re-creates its own rows through `boss.schedule`; verify this against `docs/tasks/0189-decision.md` (g)/(h) and report if the decision says otherwise).
- Types: `type CronJob struct{ Name pipeline.JobName; Spec string }`; `ParseCron(spec string) (Schedule, error)`; `(Schedule) Matches(t time.Time) bool` (t already in the location); `NewScheduler(jobs []CronJob, prod queue.Producer, now func() time.Time, log *slog.Logger) (*Scheduler, error)`.
- 0198 contains a temporary heartbeat ticker marked `TODO(0248)`: this brief replaces it (see the last step).

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/internal/worker/cron.go | create | parser and matcher |
| backend/internal/worker/scheduler.go | create | `Scheduler` |
| backend/internal/worker/cron_test.go | create | parser and matcher tests |
| backend/internal/worker/scheduler_test.go | create | scheduler tests with a fake producer |
| backend/cmd/worker/run.go | edit | replace the heartbeat ticker block marked `TODO(0248)` by the scheduler |

No other file may change.

## 4. Steps

1. Test first. cron_test: `* * * * *` matches any minute; `10 3 * * *` matches 03:10 only; `*/15 * * * *` matches 0,15,30,45; `0 9-17 * * 1-5` matches Monday 09:00 and not Saturday; `0 0 1,15 * *`; `0 0 13 * 5` (dom and dow both set: matches the 13th or any Friday); `0 0 * * 7` equals Sunday; errors: `61 * * * *`, `* * * *`, `*/0 * * * *`, `a * * * *`, `5-1 * * * *`. scheduler_test (fake clock, fake producer recording): fires once per minute even with 4 wake-ups inside the minute; two schedulers with the same producer produce one accepted send (producer fake enforces the singleton key); spring 2026-03-29 `30 2 * * *` never fires, autumn 2026-10-25 `30 2 * * *` fires once; a minute skipped (clock jumps 5 minutes) fires only the current minute.
2. Implement until they pass; do not edit tests.
3. Edit `run.go`: find the block with `TODO(0248)` using `grep -nF "TODO(0248)"`; replace it with the scheduler (jobs from the registry's system jobs having a non-empty `Cron`). Run the e2e test of 0198 too.
4. Run §6.

## 5. Do not touch

`apps/`, `packages/`, `registry.go` (read only; read its list of system jobs through the existing accessor, if none exists STOP). No dependency.

## 6. Commands

- `cd backend && go test ./internal/worker/... 2>&1 | tail -30`
- `cd backend && go test ./cmd/worker/... 2>&1 | tail -30`
- `cd backend && go vet ./... 2>&1 | tail -30`

## 7. Acceptance

- [ ] All cron and scheduler tests pass including both daylight-saving cases
- [ ] The `TODO(0248)` marker is gone (grep shows nothing)
- [ ] Scheduler never writes to the pgboss `schedule` table (grep)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0248-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/internal/worker/scheduler.go` (a missed or doubled cron means missed deadlines notifications or double mail, M09).

## Owner steps

None.
