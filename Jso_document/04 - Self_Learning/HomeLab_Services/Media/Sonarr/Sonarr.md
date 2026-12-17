---
tags:
  - homelab
  - media
  - service
status: reference
last-updated: 2026-12-17
---
# Sonarr

## Purpose
Sonarr is an automated TV series collection manager that monitors RSS feeds via [[04 - Self_Learning/HomeLab_Services/Media/Prowlarr/Prowlarr|Prowlarr]], sends downloads to [[04 - Self_Learning/HomeLab_Services/Media/Qbittorrent/Install Qbittorrent|qBittorrent]], and organizes episodes for [[04 - Self_Learning/HomeLab_Services/Media/Jellyfin/Jellyfin|Jellyfin]].

## Deployment Configuration

### Docker Compose
```yaml
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./config:/config
      - /data:/data
    ports:
      - "8989:8989"
    restart: unless-stopped
```

## Common Tasks
- **Access Web UI**: `http://<host-ip>:8989`
- **Logs**: `docker logs -f sonarr`

## Gotchas
- **Hardlinks & atomic moves**: Mount a single parent `/data` volume containing both `torrents/` and `media/` so moves are instant hardlinks instead of slow file copies.
