---
tags:
  - homelab
  - nvr
  - service
status: reference
last-updated: 2026-12-17
---
# Scrypted

## Purpose
Scrypted is a high-performance home video integration and NVR platform that bridges IP cameras (RTSP/ONVIF) to Apple HomeKit Secure Video, Google Home, and Alexa with low-latency streaming and object detection.

## Related Notes
- [[04 - Self_Learning/HomeLab_Services/NVR/Scrypted/Install Scrypted|Install Scrypted]]: Installation steps and setup notes.

## Common Tasks
- **Access Web UI**: `https://<host-ip>:10443`
- **Logs**: `docker logs -f scrypted`

## Gotchas
- **Host networking**: Scrypted typically requires `network_mode: host` for mDNS/HomeKit discovery to work reliably across the LAN.
