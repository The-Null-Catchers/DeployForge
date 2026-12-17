# DeployForge progress log

Short, append-only log so work can resume across sessions. Newest first.

## Current state — 2026-11-16

| Area | Current evidence |
| --- | --- |
| API, worker, contracts and React dashboard | Source and tests are checked in; current CI results determine validation. |
| Go runner | Reimplemented `internal/build`; local vet/race/build pass. Real Docker runner integration passes in CI; full-stack evidence is tracked in PR #1. |
| Deployment/rollback/recovery | Historical acceptance report records 14/14 checks on 2026-09-29; not reproduced from this checkout. |
| CI | Added required TypeScript/unit/build, PostgreSQL/Redis integration, Go/race/Docker, acceptance and browser jobs. |
| Initial CI | JavaScript checks passed; 63 API integration tests passed. Runner-auth integration is blocked by the missing Go package. Bake also exposed an external `/dev/null` secret path, replaced with an empty file inside the build context. |
| Source tracking | Root-scoped `/build/` ignore rule prevents nested build-source packages being silently ignored. |
| Public DNS/HTTPS and real GitHub App | Not verified by the local fixture. |
| Flutter | Not present. |

## Next

1. Run all CI jobs against the rewritten build manager and fix clean-checkout failures before merging.
2. Validate public TLS, real GitHub integration, backup/restore and host behavior separately.

The older session log below is historical and does not override the current
checkout evidence. The acceptance report is retained with its original date.

## 2026-11-16 — build package reconstruction

- Added the missing Go build manager against the existing HTTP/protocol contracts.
- BuildKit loads an image from an exact Git SHA; success requires a valid image
  ID and matching instance/workspace/application/deployment ownership labels.
- Requests, logs and terminal status are bounded; submission is idempotent by
  operation and deployment identity. Deadlines include queue time.
- Cancellation kills Git/Docker process groups; workspaces and temporary secret
  files are cleaned on success, failure, timeout and cancellation.
- Build secrets are passed as mode-0600 files outside the repository context;
  streaming redaction covers split, multiline and short secret values.
- Added race-tested concurrency, queue, cursor, path escape, secret, ownership,
  command argument and cancellation coverage. All Go packages pass locally.
- Fixed the container fixture's host/container Git ownership mismatch and kept
  Docker pull progress separate from container IDs in ownership tests.
- Read the loaded image's config digest from Buildx metadata, covering exporters
  whose iidfile contains a manifest digest. Regression tests retain strict image
  identity and ownership checks.

## 2026-09-29 — session 1

- Repository was empty; initialized pnpm monorepo (`apps/api`, `apps/web`,
  `packages/contracts`, `services/runner`, `infra`, `examples`, `docs`, `scripts`).
- Version choices recorded in `docs/adr/0002-technology-versions.md`.
- Go runner: stdlib-only; 6 real-Docker integration tests pass
  (`go test -tags docker ./internal/server/`).
- Manual end-to-end run in dev mode (API+worker, runner and git fixture on the
  host; Postgres, Redis, Caddy in Docker):
  - deploy A → served via Caddy at `sample.localhost:8080` ✔
  - deploy B → response changed ✔
  - deploy unhealthy commit → failed at `checking_health`, B still served,
    candidate removed ✔
  - rollback to #1 → A served, no image built ✔
  - restart Caddy + API → app still served, reconciler converged ✔
- Environment notes: Docker Hub rate-limits anonymous pulls here (429); the
  sandbox daemon was configured with `registry-mirrors: ["https://mirror.gcr.io"]`
  (host configuration, not part of the repository).

## Reviewed browser screenshots — 2026-12-17

The browser E2E job saves a full-page screenshot right after the assertions
for each state pass, and uploads them as `deployforge-browser-evidence`. The
set in [`docs/evidence/browser/`](evidence/browser/) comes from
[CI run 50064416106](https://github.com/The-Null-Catchers/DeployForge/actions/runs/50064416106) at commit `88d2534e3cc6c50e07d44650aa92ff1e4fa7a2a6`;
[`environment.json`](evidence/browser/environment.json) records the run.

- Tested environment: GitHub Actions `ubuntu-24.04` runner (image
  ubuntu24 20261129.29.1), Docker 28.0.4, Compose 2.38.2, Playwright 1.63.0
  with Chromium 153.0.8010.12, the stack from `scripts/acceptance.sh` served at
  `http://deploy.acceptance.localhost:18080`, synthetic fixture repository and
  synthetic users.
- Each screenshot was checked by eye against what its test asserts:

| Screenshot | Shows |
| --- | --- |
| [01](evidence/browser/01-deployment-succeeded-with-build-log.png) | Deployment #1 succeeded through all six stages, BuildKit log, active release |
| [02](evidence/browser/02-variables-secret-hidden.png) | Variables: plain value shown, secret value masked |
| [03](evidence/browser/03-runtime-logs.png) | Runtime logs streamed from the active container (version A) |
| [04](evidence/browser/04-rollback-confirmation.png) | Rollback dialog: no rebuild, expired-credential and migration warnings |
| [05](evidence/browser/05-rollback-reused-image.png) | Deployment #3 rolled back to #1, clone and build skipped ("Reused image") |
| [06](evidence/browser/06-viewer-read-only.png) | Viewer role: no deploy, lifecycle or edit controls |

- Defect found in the review: the first run showed viewers an **Edit** link on
  the overview's Configuration card, pointing to settings they cannot change.
  The link now follows the `app.update` permission and the viewer test
  asserts it is absent; screenshot 06 is from after the fix.
- Not shown: production DNS/TLS, the GitHub App flow, mobile layouts.
