---
tags:
  - homelab
  - database
  - service
status: reference
last-updated: 2026-12-17
---
# PostgreSQL

## Purpose
PostgreSQL is an advanced open-source relational database commonly required by homelab apps such as [[04 - Self_Learning/HomeLab_Services/Storage & BackUp/Immich/Immich|Immich]], [[04 - Self_Learning/HomeLab_Services/Security & Auth/Authentik/Authentik|Authentik]], [[04 - Self_Learning/HomeLab_Services/Automation/n8n/n8n|n8n]], and [[04 - Self_Learning/HomeLab_Services/Development/Forgejo/Forgejo|Forgejo]].

## Deployment Configuration

### Docker Compose
```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
      POSTGRES_DB: postgres
    ports:
      - "5432:5432"
    volumes:
      - ./pgdata:/var/lib/postgresql/data
    restart: unless-stopped
```

## Common Tasks
- **Dump database**: `docker exec -t postgres pg_dump -U postgres <db_name> > backup.sql`
- **Restore database**: `cat backup.sql | docker exec -i postgres psql -U postgres -d <db_name>`
- **Shell access**: `docker exec -it postgres psql -U postgres`

## Gotchas
- **Major version upgrades**: PostgreSQL data directories are not binary-compatible across major versions (e.g., 15 -> 16); always dump/restore or use `pg_upgrade`.
