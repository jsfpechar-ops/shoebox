# 0253: Container image for the Go worker and shadow binaries, built in CI (no push)

Status: todo
Ticket: GO-53 | Depends on: 0198, 0244 | Base commit: 0374ca9 | Branch: task/0253-go-worker-image | PR base: main
Executor: Haiku 5.5 | Fits one session: 30 tool calls, 60k tokens

## 1. Objective

Create a reproducible, minimal container image definition for `cmd/worker` and `cmd/shadow` (and `cmd/cutoverctl` and `cmd/shadowreport` as tools) and make CI build it without pushing. The executor never deploys: the owner deploys the image (0249, 0250).

## 2. Context

- ADR-003 deployment: Cloud Run worker pool, one instance. ADR-004b: region `europe-west1`. The rules snapshot `testdata/rules-snapshot-v1.json` (0103) must be in the image at `/app/rules-snapshot-v1.json` (default of `SHOEBOX_RULES_PATH`, 0183).
- Dockerfile at `backend/Dockerfile`, build context = the repository root (it needs `testdata/`): two stages. Stage `build`: `golang:<go version of backend/go.mod>-bookworm` (read the version with `grep -m1 "^go " backend/go.mod`), `ARG CMD=worker`, copy `backend/` to `/src/backend`, `cd /src/backend && CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/${CMD}`. Final stage: `gcr.io/distroless/static-debian12:nonroot`, copy `/out/app` to `/app/app`, copy `testdata/rules-snapshot-v1.json` to `/app/rules-snapshot-v1.json`, `USER nonroot`, `ENTRYPOINT ["/app/app"]`. No shell, no package manager, no secrets, no `.env`.
- `.dockerignore` (repo root level is where Docker reads it for the root context: create `backend/Dockerfile.dockerignore` which BuildKit uses for `-f backend/Dockerfile`): ignore `.git`, `node_modules`, `apps`, `packages`, `docs`, `**/.env*`.
- CI: in job `go` add a step `docker build -f backend/Dockerfile --build-arg CMD=worker -t shoebox-worker:ci .` and the same for `shadow`; no login, no push. The build must not need network except the Go module proxy and the base images.

## 3. Files

| Path | Action | What |
|---|---|---|
| backend/Dockerfile | create | two-stage build |
| backend/Dockerfile.dockerignore | create | ignore list |
| .github/workflows/ci.yml | edit | two build steps in job `go` |
| backend/README.md | edit | append 3 lines: how to build the image |

No other file may change.

## 4. Steps

1. Create the Dockerfile and ignore file. If `docker` is available (`which docker`), run `docker build -f backend/Dockerfile --build-arg CMD=worker -t shoebox-worker:local . 2>&1 | tail -30` and the same for `shadow`; else skip and say so.
2. Edit CI and README.
3. Run §6.

## 5. Do not touch

`apps/`, `packages/`, any deploy configuration, registries, secrets.

## 6. Commands

- `which docker | tail -3`
- `cd backend && go build ./cmd/... 2>&1 | tail -30`
- `python3 scripts/context_lint.py 2>&1 | tail -30`

## 7. Acceptance

- [ ] Dockerfile has no `COPY` of `.env`, no `ADD http`, base images pinned by tag
- [ ] Image builds locally or the report says why not; CI step added
- [ ] Final stage user is `nonroot` (grep)

## 8. Stop and ask

Stop if: an excerpt is not found verbatim; a test or vector fails twice; a vector looks like a TypeScript bug (report it, never make Go differ silently); a new dependency seems needed; a file outside §3 needs a change; 25 tool calls.

## 9. Report

`docs/tasks/0253-report.md`, 600 tokens max, as in 0100.

## Risk list

`backend/Dockerfile` (what runs in production) and the ci.yml edit.

## Owner steps

None here. The first push of an image to a registry is an owner step in 0249.
