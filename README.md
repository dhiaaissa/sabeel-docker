# Sabeel - Docker dev environment

Docker Compose stack used for local development of the Sabeel platform backend (Spring Boot).

| Service | Image | Port |
|---|---|---|
| PostgreSQL | `postgres:16-alpine` | 5432 |
| Keycloak (dev mode) | `quay.io/keycloak/keycloak:26.1.1` | 8082 -> 8080 |
| MailDev (SMTP + web UI) | `maildev/maildev` | 1025 (SMTP), 1080 (UI) |

## Usage
```bash
cp .env.example .env   # set your own credentials
docker compose up -d
```
Keycloak admin console: http://localhost:8082 - MailDev UI: http://localhost:1080
