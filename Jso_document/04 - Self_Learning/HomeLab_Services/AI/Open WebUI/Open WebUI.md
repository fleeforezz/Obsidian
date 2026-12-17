---
tags:
  - homelab
  - ai
  - service
status: reference
last-updated: 2026-12-17
---
# Open WebUI

## Purpose
Open WebUI is a self-hosted, extensible web interface for interacting with local and remote LLMs (such as [[04 - Self_Learning/HomeLab_Services/AI/Ollama/Ollama|Ollama]] and OpenAI-compatible APIs), supporting RAG, chat history, multi-user auth, and model management.

## Deployment Configuration

### Docker Compose
```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    volumes:
      - ./data:/app/backend/data
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped
```

## Common Tasks
- **Update**: `docker compose pull && docker compose up -d`
- **Logs**: `docker logs -f open-webui`
- **Backup**: Back up the `./data` directory (`webui.db` and uploaded RAG documents).

## Gotchas
- **Connecting to host Ollama**: If Ollama runs directly on the host rather than the same Docker network, set `OLLAMA_BASE_URL=http://host.docker.internal:11434` and ensure Ollama listens on `0.0.0.0:11434`.
