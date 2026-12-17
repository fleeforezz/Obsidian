---
tags:
  - homelab
  - automation
  - service
status: reference
last-updated: 2026-12-17
---
# n8n

## Purpose
n8n is a self-hosted workflow automation tool (similar to Zapier/Make) for connecting APIs, webhooks, databases, and homelab services using visual node-based workflows.

## Deployment Configuration

### Docker Compose
```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    ports:
      - "5678:5678"
    environment:
      - GENERIC_TIMEZONE=Asia/Ho_Chi_Minh
      - TZ=Asia/Ho_Chi_Minh
      - N8N_HOST=n8n.yourdomain.com
      - WEBHOOK_URL=https://n8n.yourdomain.com/
    volumes:
      - ./n8n_data:/home/node/.n8n
    restart: unless-stopped
```

## Common Tasks
- **Logs**: `docker logs -f n8n`
- **Backup**: Back up `./n8n_data` (contains SQLite DB, encryption key, and credentials).

## Gotchas
- **Encryption key**: Never lose the `encryptionKey` inside `./n8n_data/config` — without it, saved credentials cannot be decrypted on restore.
- **Reverse Proxy WebSockets**: Enable WebSocket support in Nginx Proxy Manager / Traefik so the editor UI stays connected.
