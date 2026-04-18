# Security & Hardening

## Dockerfile Hardening Checklist

```dockerfile
# Pin base image to a specific version (and digest in prod)
FROM node:22.12-alpine3.20

# Install only what you need; clean caches in the same layer
RUN apk add --no-cache curl=8.10.1-r0

# Create and use a non-root user
RUN addgroup -g 1001 -S app && adduser -S app -u 1001
USER app

# Set explicit env defaults (don't rely on caller)
ENV NODE_ENV=production

# Health check so the orchestrator can detect rotted containers
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1

# No secrets in layers
# (use BuildKit --mount=type=secret instead of COPY/ENV)
```

## Compose-Level Hardening

```yaml
services:
  app:
    image: myapp:1.4.2
    user: "1001:1001"
    read_only: true
    tmpfs:
      - /tmp
      - /app/.cache
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE                 # only if binding to a port < 1024
    pids_limit: 200
    ulimits:
      nofile:
        soft: 1024
        hard: 2048
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
```

## Secret Management

### Local development — `.env` file

```yaml
services:
  app:
    env_file:
      - .env                             # never commit
    environment:
      - API_KEY                          # inherits from host environment
```

`.env` and `.env.*` always go in `.gitignore`.

### Build-time — BuildKit secrets

```dockerfile
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
```

```bash
docker build --secret id=npm_token,src=$HOME/.npmrc -t myapp .
```

The secret is mounted only for that `RUN` step and never written to a layer.

### Runtime — Docker / Swarm secrets

```yaml
secrets:
  db_password:
    file: ./secrets/db_password.txt

services:
  db:
    secrets:
      - db_password
```

Inside the container the secret appears at `/run/secrets/db_password`.

### Never do this

```dockerfile
# Bakes the secret into the image layer; visible to anyone who pulls it
ENV API_KEY=sk-proj-abc123
```

```yaml
# Visible in the compose file (which is committed)
services:
  app:
    environment:
      - API_KEY=sk-proj-abc123
```

## Image Scanning

Run a vulnerability scanner in CI on every build.

```bash
docker scout cves myapp:latest
trivy image myapp:latest
grype myapp:latest
```

Pin a maximum acceptable severity in CI (e.g. fail on HIGH or CRITICAL).

## Supply Chain

- **Pin base images by digest** in production: `FROM node:22.12-alpine3.20@sha256:...`
- Use trusted registries; mirror critical images internally
- Sign images with cosign / Notation; verify in deployment
- Enable Dependabot / Renovate for `Dockerfile` and base image bumps
