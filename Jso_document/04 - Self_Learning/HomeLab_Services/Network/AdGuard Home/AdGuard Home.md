---
tags:
  - homelab
  - network
  - service
status: reference
last-updated: 2026-12-17
---
# AdGuard Home

## Purpose
AdGuard Home is a network-wide DNS sinkhole and ad/tracker blocker (an alternative to [[04 - Self_Learning/HomeLab_Services/Network/Pi-Hole/Pi-Hole|Pi-hole]]) with built-in support for DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), and local DNS rewrites.

## Deployment Configuration

### Docker Compose
```yaml
services:
  adguardhome:
    image: adguard/adguardhome:latest
    container_name: adguardhome
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"
      - "3000:3000/tcp" # Initial setup wizard
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    restart: unless-stopped
```

## Common Tasks
- **Initial setup**: Open `http://<host-ip>:3000` on first boot, then use port `80` (or reverse proxy) afterwards.
- **Local DNS rewrites**: Configure under *Filters -> DNS rewrites* to point `*.home.arpa` or local domains to your reverse proxy IP.

## Gotchas
- **Port 53 conflict on Ubuntu/Debian**: Disable `systemd-resolved` stub listener (`/etc/systemd/resolved.conf` -> `DNSStubListener=no`) before binding port `53`.
