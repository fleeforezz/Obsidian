---
tags:
  - homelab
  - media
  - service
status: reference
last-updated: 2026-12-17
---
# Radarr

## Purpose
Radarr is an automated movie collection manager that pairs with [[04 - Self_Learning/HomeLab_Services/Media/Prowlarr/Prowlarr|Prowlarr]] and [[04 - Self_Learning/HomeLab_Services/Media/Qbittorrent/Install Qbittorrent|qBittorrent]] to grab, rename, and organize movies for [[04 - Self_Learning/HomeLab_Services/Media/Jellyfin/Jellyfin|Jellyfin]].

## Deployment Configuration

### Docker Compose
```yaml
services:
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./config:/config
      - /data:/data
    ports:
      - "7878:7878"
    restart: unless-stopped
```

## Common Tasks
- **Access Web UI**: `http://<host-ip>:7878`
- **Logs**: `docker logs -f radarr`

## Gotchas
- **Root folders & permissions**: Keep `PUID`/`PGID` consistent across all `*arr` containers and qBittorrent so imported files remain readable by Jellyfin.
