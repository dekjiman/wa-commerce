# WA AI Commerce Agent — Production Starter Pack

Contents:

- `wa_ai_commerce_master.xlsx` — master workbook for Google Sheets.
- `n8n-workflows/` — importable workflow JSON files.
- `docker/docker-compose.yml` — n8n main + worker + PostgreSQL + Redis + Traefik.
- `docker/.env.example` — environment template.
- `docker/init/001-commerce-schema.sql` — transactional support tables.
- `docs/DEPLOYMENT.md` — deployment order and production checks.
- `docs/IMPLEMENTATION_NOTES.md` — security boundaries and locked RBAC rules.

Start with `docs/DEPLOYMENT.md`.
