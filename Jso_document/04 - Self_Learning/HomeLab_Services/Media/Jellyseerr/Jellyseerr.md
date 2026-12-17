---
tags:
  - homelab
  - media
  - service
status: reference
last-updated: 2026-12-17
---
# Jellyseerr

## Purpose
Jellyseerr is a request management and media discovery web UI that integrates with [[04 - Self_Learning/HomeLab_Services/Media/Jellyfin/Jellyfin|Jellyfin]], [[04 - Self_Learning/HomeLab_Services/Media/Sonarr/Sonarr|Sonarr]], and [[04 - Self_Learning/HomeLab_Services/Media/Radarr/Radarr|Radarr]] so users can request movies and shows easily.

## Deployment Configuration

### Docker Compose
```yaml
services:
  jellyseerr:
    image: fallenbagel/jellyseerr:latest
    container_name: jellyseerr
    environment:
      - LOG_LEVEL=info
      - TZ=Asia/Ho_Chi_Minh
    ports:
      - "5055:5055"
    volumes:
      - ./config:/app/config
    restart: unless-stopped
```

## Common Tasks
- **Access Web UI**: `http://<host-ip>:5055`
- **Logs**: `docker logs -f jellyseerr`

## Gotchas
- **Initial setup**: Sign in with an existing Jellyfin admin account and sync libraries before adding Sonarr/Radarr servers.
