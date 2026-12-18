# Testing Strategy & CI/CD

## Automated Tests (16/16 Passing)
- **Unit Tests (`tests/unit_tests.cpp` — 10 tests):**
  - Positive ID parsing & invalid/overflow ID rejection
  - Email regex formats, whitespace trimming & field bounds
  - CLI parsing (`add`, `list`, `update`, `delete`, unknown flags)
  - ASCII table formatting & Logger level filtering
- **PostgreSQL Integration Tests (`tests/integration_tests.cpp` — 6 tests):**
  - DB connection & schema bootstrap
  - Full CRUD lifecycle (`add`, `findById`, `list`, partial `update`, `delete`)
  - Duplicate ID & duplicate email rejection
  - Atomic batch transaction rollback verification

## GitHub Actions CI (`.github/workflows/ci.yml`)
1. `ShellCheck & Repo Policy` — verifies no `docker-compose.yml` exists & runs `shellcheck -x scripts/*.sh sis`
2. `C++17 Build, Unit & Integration Tests` — builds via CMake and runs CTest against a Postgres service container
3. `Docker & Bash Orchestration E2E` — runs `start.sh` twice, executes live CRUD + container tests, runs `stop.sh` and `reset.sh`