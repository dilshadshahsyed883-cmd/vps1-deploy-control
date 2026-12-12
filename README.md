# VPS_1 — GitHub deployment control

<sub>Public source repository · GitHub/CI control plane · Production deployment separately gated</sub>

This repository contains the source, build and release-control framework for VPS_1. It is **not proof of a healthy production deployment**, and a successful GitHub workflow does not by itself authorize a VPS cutover.

## Current status and important history

- The source migration was merged through [PR #7](https://github.com/dilshadshahsyed883-cmd/vps1-deploy-control/pull/7) on **16 October 2026**.
- The public-source/security review gate [issue #21](https://github.com/dilshadshahsyed883-cmd/vps1-deploy-control/issues/21) was **closed following owner-confirmed completion on 25 October 2026**. Its closure is an administrative completion record, not an independent current live-VPS health audit.
- **Auto Script was confirmed ONLINE by the owner on 29 October 2026.** Preserve its existing scheduler, queue, SQLite data and activation during unrelated work. The offline value in the fresh-rebuild contract refers only to exclusion from that migration, not the reported live runtime. See [Auto Script status](docs/AUTO_SCRIPT_STATUS_20261029.md).
- No production cutover, service restart or remote deployment is authorized merely by changing source files or passing CI. Follow the current release gates and obtain separate authorization for any VPS operation.

Older dated issue and PR comments are historical snapshots. Use their dates and context rather than treating old status text as today's operational state.

## What the repository implements

The GitHub/CI source framework includes:

- Per-application source manifests and selective build artifacts.
- Immutable Git-SHA and SHA-256 validation.
- Isolated Ubuntu installation simulations.
- Ten application groups with independent source/build contracts.
- A shared candidate website shell and fail-closed GitOps Nginx routing.
- A durable host-wide SQLite deployment-intent queue with FIFO ordering, idempotence, fencing and recovery logic.
- Synthetic failure and rollback tests, plus public-source and reachable-history security scans.

The queue and rollback tests are simulations; they do not establish that a production executor is installed on VPS_1. Candidate website files and source artifacts do not prove that public routes, workers, databases, WebSockets or rollback are live and healthy.

## Authoritative configuration

| Source | What it defines |
| --- | --- |
| [rebuild/groups.json](rebuild/groups.json) | Fresh-rebuild application groups and migration switches |
| [rebuild/deploy-contracts.json](rebuild/deploy-contracts.json) | Per-app ownership, services, workers, migrations and health contracts |
| [rebuild/install-profiles.json](rebuild/install-profiles.json) | Proposed install dependencies and service configuration; not a live port inventory |
| [infrastructure/registry/apps.json](infrastructure/registry/apps.json) | Nginx route registry |
| [docs/TAB3_APP_COMPATIBILITY_20261016.md](docs/TAB3_APP_COMPATIBILITY_20261016.md) | Source compatibility and runtime-evidence gaps |
| [docs/STEP3_GITHUB_RELEASE_READINESS_20261016.md](docs/STEP3_GITHUB_RELEASE_READINESS_20261016.md) | GitHub release readiness and remaining gates |

Treat configuration files as source contracts. Do not infer actual running services, live ports, authenticated URLs or external-provider permissions from proposed values.

## Protected GitHub workflow

The default branch main has the active **Protect main — VPS1** ruleset ([#25220297](https://github.com/dilshadshahsyed883-cmd/vps1-deploy-control/rules/25220297)).

- Changes must enter through a pull request.
- Required checks: validate-git-source-of-truth and offline-pilot.
- Force pushes and branch deletion are blocked.
- No bypass actors are configured.

Phase 1 GitHub-to-VPS SSH/Tailscale staging, pilot, audio-probe and connection workflows remain hard-disabled in source. Fresh cutover remains fail-closed. Do not enable remote execution by changing a GitHub variable or workflow file without a separately reviewed and authorized release plan.

See [SECURITY.md](SECURITY.md) and the [public repository security decision](docs/PUBLIC_REPOSITORY_SECURITY_DECISION.md).

## VPS operations

VPS work remains under the canonical Drive Bridge workflow and assigned **VPS_1 / Agent 1** process. Use its approved package and report locations, preserve the working OS, SSH, Tailscale, Drive Bridge, models, databases, uploads and queues, and retain a verified rollback path.

An OVH snapshot claim is not restore proof. Before any separately authorized production change, verify the snapshot and external data recovery, confirm the exact target and scope, and follow the applicable preflight and rollback gates.

Do not use this README or a GitHub Actions result as permission to run commands on the VPS.

## GitHub-only validation

For a local development checkout with the test dependencies installed:

    python3 -m unittest discover -s tests -v
    python3 -m unittest discover -s rebuild/tests -v
    python3 tools/build_pilot.py
    python3 tools/validate_release.py --manifest dist/release.json
    bash -n scripts/preflight_readonly.sh

These commands validate local source/contracts and simulated build/release behaviour. They are not VPS commands and do not replace provider review, authenticated live application smoke tests, independent backups or rollback verification.

## Public-source hygiene

This repository is public. Never commit:

- API keys, access tokens, private keys, .env files or live agent credentials.
- Production user media, database files, private backups or exported archives.
- Sensitive host-specific data that is not required by the source contract.

Public visibility does not grant third parties a reuse licence. Review third-party dependencies, imported code and assets under their own licence terms. Do not add a blanket licence without a separate decision.
