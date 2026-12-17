---
tags:
  - homelab
  - network
  - service
status: reference
last-updated: 2026-12-17
---
# Cloudflare Tunnel

## Purpose
Cloudflare Tunnel (`cloudflared`) creates an outbound-only encrypted tunnel from your homelab to Cloudflare's edge, exposing internal web services securely without opening router ports or exposing your home public IP.

## Deployment Configuration

### Docker Compose
```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    restart: unless-stopped
```

## Common Tasks
- **Create tunnel**: In Cloudflare Zero Trust dashboard -> *Networks -> Tunnels -> Create a tunnel*, copy the token into `.env` (`TUNNEL_TOKEN=...`).
- **Logs**: `docker logs -f cloudflared`

## Gotchas
- **Internal HTTPS services**: When pointing a public hostname to an internal HTTPS backend with a self-signed cert, enable *No TLS Verify* in the tunnel's TLS settings.
- **Upload limits**: Cloudflare Free plan enforces a 100 MB max HTTP request body size (affects large uploads to Nextcloud/Immich).
