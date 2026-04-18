# Multi-Stage Dockerfile

A single Dockerfile produces dev + prod images by sharing dependency stages and varying the final stage.

## Node.js Example

```dockerfile
# syntax=docker/dockerfile:1.7

# ---- deps: install dependencies once, cached ----
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

# ---- dev: hot reload, dev tools ----
FROM node:22-alpine AS dev
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

# ---- build: produce build artifacts ----
FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build && npm prune --production

# ---- production: minimal runtime image ----
FROM node:22-alpine AS production
WORKDIR /app
RUN addgroup -g 1001 -S appgroup && adduser -S appuser -u 1001
USER appuser
COPY --from=build --chown=appuser:appgroup /app/dist ./dist
COPY --from=build --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=build --chown=appuser:appgroup /app/package.json ./
ENV NODE_ENV=production
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

## Python Example

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1
WORKDIR /app

FROM base AS deps
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install uv && uv sync --frozen --no-dev

FROM base AS dev
COPY --from=deps /app/.venv ./.venv
COPY . .
ENV PATH="/app/.venv/bin:$PATH"
CMD ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0"]

FROM base AS production
RUN groupadd -r app && useradd -r -g app -u 1001 app
USER app
COPY --from=deps --chown=app:app /app/.venv ./.venv
COPY --chown=app:app . .
ENV PATH="/app/.venv/bin:$PATH"
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]
```

## Layer Cache Rules

Order from least-changing to most-changing to maximize cache reuse.

1. Base image
2. System packages (`apk add`, `apt-get install`)
3. Dependency manifests (`package.json`, `pyproject.toml`)
4. Dependency install
5. Application source code
6. Build step

Source code changes invalidate steps 5+, but dependency layers stay cached.

## BuildKit Features Worth Using

- `--mount=type=cache` — persistent build cache for npm/pip/apt
- `--mount=type=secret` — pass secrets at build time without baking them into layers
- `--mount=type=ssh` — SSH agent forwarding for private repos
- `--platform` — build multi-arch images (`linux/amd64`, `linux/arm64`)

```dockerfile
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
```

```bash
docker build --secret id=npm_token,src=$HOME/.npmrc -t myapp .
```

## Smaller Images

- Use `-alpine` or `-slim` base images
- Combine `RUN` commands to reduce layer count
- Clean apt/pip caches in the same `RUN` (`apt-get clean && rm -rf /var/lib/apt/lists/*`)
- Use `distroless` for production where possible (`gcr.io/distroless/nodejs22`)
- Prune devDependencies before the production copy
