# Week 2 Progress — Docker & Bash Orchestration

## Completed Deliverables
- Merged **PR #12** (`feature/docker-setup` -> `develop`): multi-stage Ubuntu 24.04 `Dockerfile` and `.dockerignore`.
- Merged **PR #13** (`feature/bash-orchestration` -> `develop`):
  - `scripts/start.sh` (idempotent network, volume, PostgreSQL + `pg_isready`, image build, app container)
  - `scripts/stop.sh` (removes containers and network, preserves DB volume)
  - `scripts/reset.sh` (full teardown including named volume)
  - `scripts/status.sh` (container, DB readiness, network, and volume status)
  - `scripts/push.sh` (builds, tags `:v1.0` and `:latest`, pushes to Docker Hub)
  - Root `./sis` CLI wrapper using `docker exec`
- Verified `shellcheck -x scripts/*.sh sis` passes with zero warnings and zero `docker-compose.yml` files exist.
- Closed Issues #3, #4, and #5.