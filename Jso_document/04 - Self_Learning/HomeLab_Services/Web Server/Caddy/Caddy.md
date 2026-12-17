---
tags:
  - homelab
  - web-server
  - reverse-proxy
  - service
status: reference
last-updated: 2026-12-17
---
# Caddy

## Purpose
Caddy is a modern, lightweight web server and reverse proxy with automatic HTTPS (Let's Encrypt / ZeroSSL) and a clean `Caddyfile` syntax.

## Deployment Configuration

### Docker Compose
```yaml
services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - ./data:/data
      - ./config:/config
```

### Example `Caddyfile`
```caddyfile
uptime.yourdomain.com {
    reverse_proxy uptime-kuma:3001
}
```

## Common Tasks
- **Reload config without downtime**: `docker exec -w /etc/caddy caddy caddy reload`
- **Validate config**: `docker exec -w /etc/caddy caddy caddy validate`

## Gotchas
- **Internal-only HTTPS**: For `.home.arpa` or local-only domains, add `tls internal` inside the site block so Caddy issues certs from its local CA instead of trying Let's Encrypt.
