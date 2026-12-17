---
tags:
  - homelab
  - containerize
  - service
status: reference
last-updated: 2026-12-17
---
# Dockge

## Purpose
Dockge is a lightweight, reactive web UI for managing `compose.yaml` stacks directly on disk, offering a simpler alternative to [[04 - Self_Learning/HomeLab_Services/Containerize/Portainer/Portainer|Portainer]] for Docker Compose workflows.

## Deployment Configuration

### Docker Compose
```yaml
services:
  dockge:
    image: louislam/dockge:1
    container_name: dockge
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/data
      - /opt/stacks:/opt/stacks
    environment:
      - DOCKGE_STACKS_DIR=/opt/stacks
```

## Common Tasks
- **Logs**: `docker logs -f dockge`
- **Stack storage**: All compose files live as plain directories under `/opt/stacks/<stack-name>/compose.yaml`.

## Gotchas
- **Path matching**: The host path and container path for stacks (`/opt/stacks:/opt/stacks`) must match identically so relative volume mounts inside managed stacks resolve correctly.
