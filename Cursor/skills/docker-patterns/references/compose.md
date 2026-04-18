# Docker Compose for Local Development

## Standard Web App Stack

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      target: dev                       # use the dev stage of multi-stage Dockerfile
    ports:
      - "3000:3000"
    volumes:
      - .:/app                          # bind mount for hot reload
      - /app/node_modules               # anonymous volume — protect container deps
    environment:
      - DATABASE_URL=postgres://postgres:postgres@db:5432/app_dev
      - REDIS_URL=redis://redis:6379/0
      - NODE_ENV=development
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    command: npm run dev

  db:
    image: postgres:16-alpine
    ports:
      - "127.0.0.1:5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app_dev
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - redisdata:/data

  mailpit:                              # local SMTP capture for emails
    image: axllent/mailpit
    ports:
      - "8025:8025"                     # web UI
      - "1025:1025"                     # SMTP

volumes:
  pgdata:
  redisdata:
```

## Override Files

`docker-compose.override.yml` is auto-loaded on top of `docker-compose.yml` — keep dev-only tweaks there.

```yaml
# docker-compose.override.yml
services:
  app:
    environment:
      - DEBUG=app:*
      - LOG_LEVEL=debug
    ports:
      - "9229:9229"                     # Node.js debugger
```

`docker-compose.prod.yml` is explicit (not auto-loaded) and only used in CI/prod-like runs.

```yaml
# docker-compose.prod.yml
services:
  app:
    build:
      target: production
    restart: always
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
```

## Common Workflows

```bash
# Development — auto-loads override
docker compose up

# Rebuild images after Dockerfile change
docker compose up --build

# Production-like locally
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Stop and remove containers (keeps volumes)
docker compose down

# Stop and remove volumes (DESTRUCTIVE — wipes db data)
docker compose down -v
```

## `depends_on` Conditions

| Condition              | Wait until                          |
| ---------------------- | ----------------------------------- |
| `service_started`      | container started (default)         |
| `service_healthy`      | healthcheck passes                  |
| `service_completed_successfully` | one-off init container exits 0 |

Always pair `service_healthy` with a `healthcheck` block on the dependency.

## Profiles

Group optional services to keep `docker compose up` lean.

```yaml
services:
  jaeger:
    image: jaegertracing/all-in-one
    profiles: ["tracing"]

  pgadmin:
    image: dpage/pgadmin4
    profiles: ["tools"]
```

```bash
docker compose --profile tracing --profile tools up
```
