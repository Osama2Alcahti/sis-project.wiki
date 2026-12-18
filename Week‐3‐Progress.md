# Week 3 Progress — C++ App, Tests, CI & Release

## Completed Deliverables
- Merged **PR #14** (`feature/cpp-core` -> `develop`): `Student.hpp`, `Logger`, `Validator`, and `Database` (`libpqxx`).
- Merged **PR #15** (`feature/cpp-crud-cli` -> `develop`): `StudentRepository` (CRUD with explicit `pqxx::work` transactions, rollback, parameterized SQL, `SELECT ... FOR UPDATE`), `Cli`, and `main.cpp`.
- Merged **PR #16** (`feature/tests` -> `develop`): 10 unit tests + 6 PostgreSQL integration tests (16/16 passing).
- Merged **PR #17** (`feature/ci-and-docs` -> `develop`): `.github/workflows/ci.yml`, final `README.md`, `INSTALL.md`, and `MANUAL.md`.
- Merged **PR #18** (`develop` -> `main`) and published **Release `v1.0`**.
- Pushed public image `osamaalchati1/sis-project-app:v1.0` and `:latest` to Docker Hub.
- All 3 GitHub Actions CI jobs passing (green) on `main` and `develop`.
- Closed Issues #6, #7, #8, #9, and #10.