# hungry-habits
Mobile application to help families in the kitchen

## Status and scope
This repository is currently a **database scaffold only**: a Postgres `docker-compose.yml` and two SQL init scripts (`sql/01-init.sql`, `sql/02-create-user-table.sql`), which are placeholders and still empty. There is no application code yet.

### Roadmap (planned, not implemented)
- [ ] Define the schema (users first, then the kitchen-related entities)
- [ ] Choose the mobile and backend stack
- [ ] Backend API on top of the Postgres database
- [ ] Mobile app for families to use in the kitchen
- [ ] User stories (see issue #1)

## Local database
Requires Docker with Compose.

1. Copy the example environment file and set your own values:
   `cp .env.example .env`
2. Start Postgres: `docker compose up -d`
3. Connect at `127.0.0.1:5432` using the credentials from `.env`.

Postgres is bound to `127.0.0.1` only, so it is not reachable from other machines. Scripts in `sql/` run automatically the first time the data volume is created.
