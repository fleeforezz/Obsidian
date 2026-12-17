---
tags:
  - homelab
  - monitoring
  - service
status: reference
last-updated: 2026-12-17
---
# cAdvisor

## Purpose
cAdvisor (Container Advisor) collects and exports per-container CPU, memory, filesystem, and network metrics to [[04 - Self_Learning/HomeLab_Services/Monitoring/Prometheus/Install Prometheus|Prometheus]] for visualization in [[04 - Self_Learning/HomeLab_Services/Monitoring/Grafana/Grafana|Grafana]].

## Deployment Configuration

### Docker Compose
```yaml
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    privileged: true
    restart: unless-stopped
```

## Common Tasks
- **Metrics endpoint**: `http://<host-ip>:8080/metrics`
- **Prometheus scrape target**: Add `<host-ip>:8080` under `scrape_configs` in `prometheus.yml`.

## Gotchas
- **Port conflict**: Port `8080` is commonly used by other services; remap to e.g. `8081:8080` if needed.
