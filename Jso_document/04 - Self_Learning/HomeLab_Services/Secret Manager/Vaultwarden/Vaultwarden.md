---
tags:
  - homelab
  - secret-manager
  - service
status: reference
last-updated: 2026-12-17
---
# Vaultwarden

## Purpose
Vaultwarden is a lightweight, unofficial Rust implementation of the Bitwarden server API — ideal for homelabs compared to official [[04 - Self_Learning/HomeLab_Services/Secret Manager/Bitwarden/Bitwarden|Bitwarden]] because it uses minimal RAM and runs in a single container.

## Deployment Configuration

### Docker Compose
```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    environment:
      - DOMAIN=https://vault.yourdomain.com
      - SIGNUPS_ALLOWED=false
    volumes:
      - ./vw-data:/data
    ports:
      - "8080:80"
    restart: unless-stopped
```

## Common Tasks
- **Admin panel**: Set `ADMIN_TOKEN` (Argon2id hash) in environment variables and access `/admin`.
- **Backup**: Back up `./vw-data` (`db.sqlite3`, `attachments/`, `rsa_key*`).

## Gotchas
- **HTTPS required**: Browser extensions and mobile apps require HTTPS (via [[04 - Self_Learning/HomeLab_Services/Network/Nginx Proxy Manager/Nginx Proxy Manager|Nginx Proxy Manager]], [[04 - Self_Learning/HomeLab_Services/Network/Traefik/Traefik|Traefik]], or [[04 - Self_Learning/HomeLab_Services/Web Server/Caddy/Caddy|Caddy]]) for Web Crypto APIs to function.
- **Disable public signups**: Set `SIGNUPS_ALLOWED=false` once all personal accounts are created.
