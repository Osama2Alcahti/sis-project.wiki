# System Architecture

The Student Information System uses two Docker containers orchestrated purely with Bash scripts (no Docker Compose):

1. **Database Container (`sis-postgres`)**: Official `postgres:latest` image persisting data in named volume `sis-pgdata` mounted at `/var/lib/postgresql`. Auto-loads `sql/init.sql`.
2. **Application Container (`sis-app`)**: Multi-stage Ubuntu 24.04 image (`osamaalchati1/sis-project-app:v1.0`) containing `/usr/local/bin/sis` plus test binaries.
3. **Private Bridge Network (`sis-net`)**: Embedded Docker DNS resolves `sis-postgres:5432` privately without exposing PostgreSQL ports to the host.
4. **CLI Wrapper (`./sis`)**: Forwards commands from the host into `sis-app` via `docker exec -i`.

Logging path: `/var/log/sis/sis.log` (UTC timestamps).