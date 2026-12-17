---
tags:
  - homelab
  - database
  - service
status: reference
last-updated: 2026-12-17
---
# Redis

## Purpose
Redis (or Valkey) is an in-memory key-value store used for caching, session storage, and message queuing by services such as [[04 - Self_Learning/HomeLab_Services/Storage & BackUp/NextCloud/NextCloud|Nextcloud]], [[04 - Self_Learning/HomeLab_Services/Storage & BackUp/Immich/Immich|Immich]], and [[04 - Self_Learning/HomeLab_Services/Security & Auth/Authentik/Authentik|Authentik]].

## Deployment Configuration

### Docker Compose
```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: redis
    command: redis-server --appendonly yes
    ports:
      - "6379:6379"
    volumes:
      - ./redis_data:/data
    restart: unless-stopped
```

## Common Tasks
- **CLI access**: `docker exec -it redis redis-cli`
- **Health check**: `docker exec redis redis-cli ping` (returns `PONG`)

## Gotchas
- **Overcommit memory warning**: On Linux hosts, set `vm.overcommit_memory = 1` in `/etc/sysctl.conf` to avoid background save failures under memory pressure.
