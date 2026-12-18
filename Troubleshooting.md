# Troubleshooting Guide

- **`Application container 'sis-app' is not running`**: Run `./scripts/start.sh` and check `./scripts/status.sh`.
- **`Permission denied` on scripts**: Run `chmod +x scripts/*.sh sis`.
- **CRLF line endings on Windows/WSL**: Run `sed -i 's/\r$//' scripts/*.sh sis`.
- **Changed `.env` DB credentials**: Run `./scripts/reset.sh && ./scripts/start.sh` so PostgreSQL re-initializes the volume with the new credentials.
- **Inspect audit logs**: `docker exec sis-app tail -n 20 /var/log/sis/sis.log`.