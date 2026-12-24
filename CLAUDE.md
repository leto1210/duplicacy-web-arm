# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docker image project packaging [Duplicacy Web](https://duplicacy.com/) for ARM architectures (armv7 and arm64), based on Alpine Linux. There is no application source code — the repository consists entirely of shell scripts, Dockerfiles, and CI workflows.

## Build Commands

```bash
# Build for ARM 32-bit (armv7)
docker build -t duplicacy-web-arm:armv7 --build-arg ARCH=armv7 .

# Build for ARM 64-bit (arm64)
docker build -t duplicacy-web-arm:arm64 --build-arg ARCH=arm64 .
```

There are no unit tests or formatters. Local checks:

```bash
bash -n init.sh && bash -n launch.sh      # script syntax
actionlint                                # workflow lint (same as CI), if installed
# smoke test: UI on :3875, volumes /config /logs /cache
docker run --rm -p 3875:3875 -e USR_ID=1000 -e GRP_ID=1000 \
  -v /tmp/test-config:/config -v /tmp/test-logs:/logs duplicacy-web-arm:arm64
```

The image defines a `HEALTHCHECK` (wget on `127.0.0.1:3875`), so `docker ps` shows health once started. Building requires an ARM-capable builder (base images are `arm32v7/alpine` / `arm64v8/alpine`); on x86 use buildx/QEMU.

## Architecture

The main `Dockerfile` handles both architectures via `ARG ARCH=armv7` and multi-stage `FROM base-${ARCH}` selection. `Dockerfile32` and `Dockerfile64` are legacy/reference files only — do not use them for new builds.

Container startup is a two-script chain:
- **`init.sh`** — runs as root: validates prerequisites, resets `/etc/passwd`/`/etc/group`, creates the `duplicacy` user/group from `USR_ID`/`GRP_ID`, sets directory ownership, generates/validates the dbus machine-id, then `su-exec`s into `launch.sh`
- **`launch.sh`** — runs as the target user: validates binaries and directory writability, creates default `settings.json` and `duplicacy.json` if absent, tails the log, then `exec duplicacy_web`

Binary integrity is verified at build time via `sha256sum`. SHA256 hashes are stored as `ARG` values at the top of `Dockerfile` — update them alongside version bumps.

If `acrosync.com` is unreachable, the build downloads `duplicacy_web` from the Internet Archive copy of the same URL; the SHA256 check still applies. A release that is not archived yet cannot be fetched this way, and the weekly version-update workflow still needs `acrosync.com`.

## Version Updates

When bumping `DUPLICACY_WEB_VERSION` or `DUPLICACY_VERSION`, update **all three** Dockerfiles and `README.md`. The weekly CI workflow (`update-duplicacy-versions.yml`) automates this: it bumps version strings **and** fetches and patches the 4 SHA256 ARG values in all three Dockerfiles. If bumping manually, compute the SHA256 for each binary (`wget` then `sha256sum`) and update the ARG values accordingly.

## CI Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `docker-image.yml` | push/PR to master (non-`.github/` paths) | Build and push both arch images to Docker Hub |
| `trivy.yml` | scheduled + push | Scan `latest-armv7` and `latest-arm64` for vulnerabilities |
| `update-duplicacy-versions.yml` | weekly Monday 06:00 UTC | Check upstream releases and open PRs |
| `actionlint.yml` | push/PR | Lint all workflow YAML files |
| `CacheTrivyDB.yml` | daily 05:00 UTC (runs on `ubuntu-latest`) | Cache the Trivy vulnerability DB for `trivy.yml` |
| `dependency-review.yml` | PR | Review dependency changes |

CI runs on `self-hosted` runners (ARM). All GitHub Actions are pinned to commit SHAs.

## Coding Conventions

- **Language split**: code and comments in English; user-facing messages (shell `echo` output visible at runtime) in French.
- Shell scripts use `set -euo pipefail` and `IFS=$'\n\t'`. Every function has an English docstring comment block (purpose, params, returns, errors).
- Do not introduce new external GitHub Actions without checking the organization allowlist first. Prefer `git`, `gh`, or inline shell over third-party actions.
- All GitHub Actions must be pinned to full commit SHAs with a `# vX.Y.Z` version comment.
- Keep `Dockerfile32`/`Dockerfile64` in sync with `Dockerfile`: version strings, SHA256 ARGs, and Alpine patch version must all match.
- All downloaded binaries must be verified with `sha256sum -c` before `chmod +x` — this applies to all three Dockerfiles.
- Base images are pinned to exact patch versions (e.g., `alpine:3.23.4`). Update the patch version across all three Dockerfiles when Alpine releases a new patch.
- Dockerfile comments are mostly French (existing style); new shell code/comments stay English per the split above. Indent shell with 2 spaces.
- `.dockerignore` excludes `.git`, `.github`, legacy Dockerfiles, and documentation from the build context — keep it current if new files are added at the repo root.
