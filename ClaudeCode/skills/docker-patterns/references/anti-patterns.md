# Anti-Patterns

## Using `docker compose` in production

`docker compose up` is for development and small single-host workloads. For production multi-host, use a real orchestrator: **Kubernetes**, **ECS**, **Nomad**, or **Docker Swarm**. Compose has no scheduling, no rolling deploys, no autoscaling.

## Storing data in a container without a volume

Containers are ephemeral. Anything written inside the container's writable layer is gone on `docker compose down`, on `docker rm`, and on every redeploy. **All persistent state lives in named volumes** (or on external storage).

## Running as root

The default user inside most images is `root`. A container compromise then means the attacker is `root` inside, and (on Linux without user-namespace remapping) often `root`-equivalent on the host. Always create and `USER` a non-root user in the Dockerfile.

## Using `:latest`

```dockerfile
FROM node:latest                         # changes meaning every time the registry updates
FROM postgres:latest                     # one day Postgres 17 silently breaks your app
```

Pin the image: `node:22.12-alpine3.20`, ideally with a digest in production:

```dockerfile
FROM node:22.12-alpine3.20@sha256:abc123...
```

## One giant container with all services

```dockerfile
# Bad
RUN apt-get install nginx postgresql redis nodejs && \
    supervisord ...
```

One process per container. Compose them. You lose nothing — and you gain independent scaling, restarts, logs, and updates.

## Secrets in `docker-compose.yml`

```yaml
# Bad — committed to git
services:
  app:
    environment:
      - API_KEY=sk-proj-abc123
```

Use `.env` (gitignored), env-var passthrough, BuildKit secrets, or Docker/Swarm secrets. See `security.md`.

## Bind-mounting `node_modules` from the host

```yaml
# Bad — host's empty/wrong-platform node_modules shadows the container's
volumes:
  - .:/app
```

Add an anonymous volume to protect the container's install:

```yaml
volumes:
  - .:/app
  - /app/node_modules
```

Same idea for `.next`, `target`, `__pycache__`, `dist`, etc.

## `COPY . .` before `npm install`

Invalidates the dependency-install layer on every source change.

```dockerfile
# Bad — every code change forces npm ci to re-run
COPY . .
RUN npm ci

# Good — manifest first, then source
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

## No `HEALTHCHECK`

Without one, the orchestrator can't tell a hung container from a healthy one. Always declare a health check on services that accept traffic.

## Building on the host, then `COPY`-ing the binary

You're now coupled to the host toolchain version. Build inside Docker via a build stage and `COPY --from=build ...` into the final image.

## Ignoring `.dockerignore`

Without a good `.dockerignore`, you ship `node_modules`, `.git`, `.env`, build caches, and IDE files into the image. This bloats images, slows builds, and can leak secrets.

## Mutating images with `docker commit`

Images should be reproducible from a Dockerfile in source control. `docker commit` produces a snowflake image that no one can rebuild.
