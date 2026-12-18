# Docker Networking & Persistence

- **Network:** Custom bridge network `sis-net` created idempotently by `scripts/start.sh`.
- **Internal DNS:** `sis-app` connects using `DB_HOST=sis-postgres` and `DB_PORT=5432`.
- **Named Volume:** `sis-pgdata` mounted at `/var/lib/postgresql` (compatible with PostgreSQL 18/19+ `PGDATA` layout).
- **Persistence Behavior:**
  - `./scripts/stop.sh` removes containers and `sis-net` while **keeping `sis-pgdata`** so records survive restarts.
  - `./scripts/reset.sh` removes containers, `sis-net`, **and `sis-pgdata`** for a clean slate.