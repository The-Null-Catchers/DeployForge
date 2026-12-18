# DeployForge: engineering case study

## Problem and user

A small, trusted team runs its own services on one Linux server and wants to deploy a Git commit without SSH-ing in to run `docker build` and edit proxy configuration by hand. A bad release must never replace a good one, and going back must be quick. DeployForge builds an exact commit, starts it next to the running release, checks its health, and only then moves traffic. The saved result is a recorded, active release that can be rolled back to a retained image.

## Decision 1: the database decides which release serves traffic

Every deployment runs as a candidate container beside the active one. Traffic moves only after the candidate passes its HTTP health check, and the switch is fenced: during the proxy promotion, a PostgreSQL transaction checks that this worker still holds the application's deployment lease and that no newer release is already active, then marks the candidate active. The old container is retired later through the outbox, after a drain delay. If the proxy update fails, the route is rebuilt from the database, which still names the previous release.

**Alternative considered:** restart the existing container with the new image, or treat Caddy's live configuration as the record of what is deployed. Both are simpler, but a failed start then means downtime, and a crash between "Caddy updated" and "database updated" leaves two different answers to "what is live?". Keeping PostgreSQL authoritative costs an extra container during each deployment and a reconciler that rebuilds routes and recreates missing active containers.

## Decision 2: only a separate runner touches Docker

The Docker socket is root-equivalent. The API and worker never mount it; a separate Go runner does, and it accepts only HMAC-signed requests from the control plane, with a 60-second timestamp window and single-use nonces. It builds exact commits with BuildKit, and checks image ownership labels before reusing or deleting anything, so deleting an app removes only resources DeployForge created.

**Alternative considered:** let the Node worker call Docker directly. That removes a process and a protocol, but then a bug in any request handler that reaches the worker can control the host. The cost of the split is a signed internal API to maintain and a "runner unavailable" failure mode that deployments must report clearly.

## An actual failure: a release that never becomes healthy

The real-Docker acceptance run deploys version A, then version B, then a third release whose `/health` returns HTTP 503 ([acceptance report](acceptance-report.md), check 4; repeated in [CI run 44541477785](https://github.com/The-Null-Catchers/DeployForge/actions/runs/44541477785) at `fe82f20`).

What the system does:

1. The candidate container starts, and the health check is retried 10 times. Every attempt gets 503.
2. The deployment fails with category `health_check_failed` and the message "Health check /health on port 3000 did not pass after 10 attempts: unexpected status 503". The candidate container is removed; the route was never changed.
3. The deployment log records that the previously active release keeps serving traffic, and `/version` still answers `B`.
4. Rolling back to A reuses A's original image (`752a79f911f9`) without cloning or building; the number of app images is unchanged.

The same run covers related failures: an invalid Dockerfile is reported as a build failure, a container that exits with code 3 is reported as a startup crash, a Caddy admin socket removed during promotion keeps the old route, and a worker killed while cloning marks the deployment `interrupted` with the active release unchanged. If a worker dies after the promotion committed, recovery sees that the deployment is already active and marks it succeeded instead.

Limits: this runs on a disposable CI Docker host with local HTTP domains and synthetic apps. Public DNS and TLS, the real GitHub App, real traffic and production key backup are separate release gates.
