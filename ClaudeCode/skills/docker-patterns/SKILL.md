---
name: docker-patterns
description: Use when writing Dockerfiles, designing Docker Compose stacks for local development, debugging container networking/volumes, hardening container security, or migrating projects to a containerized workflow. Covers multi-stage Dockerfiles, Compose for dev, networking, volumes, secret management, hardening, and debugging commands.
---

# Docker Patterns

Docker and Docker Compose patterns for local development and container hardening.

## Core Principles

1. **One concern per container** — separate app, db, cache, mail; orchestrate with Compose
2. **Multi-stage builds** — separate `deps` / `dev` / `build` / `production` stages
3. **Pin versions** — never `:latest`; tag specific majors+minors
4. **Run as non-root** — create a dedicated user in the Dockerfile
5. **Secrets stay out of images** — env vars, `.env` files, or Docker secrets
6. **Treat containers as ephemeral** — all persistent state lives in named volumes

## Reference Index

| Topic                                              | Reference                                                     |
| -------------------------------------------------- | ------------------------------------------------------------- |
| Compose stack for typical web app + db + cache     | [`references/compose.md`](references/compose.md)              |
| Multi-stage Dockerfile (deps/dev/build/production) | [`references/dockerfile.md`](references/dockerfile.md)        |
| Service discovery, networks, port exposure         | [`references/networking.md`](references/networking.md)        |
| Named volumes, bind mounts, anonymous volumes      | [`references/volumes.md`](references/volumes.md)              |
| Hardening, capabilities, secret management         | [`references/security.md`](references/security.md)            |
| Logs, exec, inspect, network debugging             | [`references/debugging.md`](references/debugging.md)          |
| Common mistakes to avoid                           | [`references/anti-patterns.md`](references/anti-patterns.md)  |

## Quick Decision Cheatsheet

| Question                                  | Answer                                                |
| ----------------------------------------- | ----------------------------------------------------- |
| New project, want hot reload + db locally | Compose with `dev` Dockerfile stage                   |
| App needs cleanup of secrets in image     | Use `--mount=type=secret` in BuildKit                 |
| Need persistent DB data                   | Named volume → `pgdata:/var/lib/postgres`             |
| Need source-code hot reload               | Bind mount `.:/app` + anonymous `/app/node_modules`   |
| Production multi-host                     | Move off Compose → K8s / ECS / Nomad                  |
| Compose health check failing              | `docker compose logs <svc>`, check `healthcheck.test` |

## `.dockerignore` Starter

```
node_modules
.git
.env
.env.*
dist
coverage
*.log
.next
.cache
docker-compose*.yml
Dockerfile*
README.md
tests/
```
