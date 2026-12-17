---
tags:
  - homelab
  - security
  - auth
  - service
status: reference
last-updated: 2026-12-17
---
# Authentik

## Purpose
Authentik is a self-hosted Identity Provider (IdP) supporting SSO via OIDC, SAML, LDAP, and forward-auth proxy for securing homelab dashboards and internal apps.

## Deployment Configuration

### Docker Compose
```yaml
services:
  postgresql:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: ${PG_PASS}
      POSTGRES_USER: authentik
      POSTGRES_DB: authentik
    volumes:
      - ./database:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    command: --save 60 1 --loglevel warning
    restart: unless-stopped
    volumes:
      - ./redis:/data

  server:
    image: ghcr.io/goauthentik/server:latest
    command: server
    restart: unless-stopped
    environment:
      AUTHENTIK_REDIS__HOST: redis
      AUTHENTIK_POSTGRESQL__HOST: postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__NAME: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: ${PG_PASS}
      AUTHENTIK_SECRET_KEY: ${AUTHENTIK_SECRET_KEY}
    ports:
      - "9000:9000"
      - "9443:9443"
    volumes:
      - ./media:/media
      - ./custom-templates:/templates

  worker:
    image: ghcr.io/goauthentik/server:latest
    command: worker
    restart: unless-stopped
    environment:
      AUTHENTIK_REDIS__HOST: redis
      AUTHENTIK_POSTGRESQL__HOST: postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__NAME: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: ${PG_PASS}
      AUTHENTIK_SECRET_KEY: ${AUTHENTIK_SECRET_KEY}
    volumes:
      - ./media:/media
      - ./certs:/certs
      - ./custom-templates:/templates
```

## Common Tasks
- **Initial setup**: Open `http://<host-ip>:9000/if/flow/initial-setup/` to create the `akadmin` account.
- **Generate secret key**: `openssl rand -base64 36`

## Gotchas
- **Worker required**: Both `server` and `worker` containers must run; background tasks, emails, and outpost syncs fail if `worker` is down.
