---
tags:
  - homelab
  - database
  - service
status: reference
last-updated: 2026-12-17
---
# MySQL

## Purpose
MySQL is a widely used relational database management system for self-hosted web applications and services.

## Related Notes
- [[04 - Self_Learning/HomeLab_Services/Database/MySQL/Install MySQL|Install MySQL]]: Step-by-step installation guide.

## Deployment Configuration

### Docker Compose
```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: change_me
      MYSQL_DATABASE: app_db
      MYSQL_USER: app_user
      MYSQL_PASSWORD: change_me
    ports:
      - "3306:3306"
    volumes:
      - ./mysql_data:/var/lib/mysql
    restart: unless-stopped
```

## Common Tasks
- **Backup all databases**: `docker exec mysql mysqldump -u root -p --all-databases > backup.sql`
- **Shell access**: `docker exec -it mysql mysql -u root -p`

## Gotchas
- **Character set**: Use `utf8mb4` for full Unicode/emoji support.
