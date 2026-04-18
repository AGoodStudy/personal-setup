# Networking

## Service Discovery

Containers in the same Compose network resolve each other by **service name**.

```text
# from the "app" container:
postgres://postgres:postgres@db:5432/app_dev    # "db" resolves to the db container
redis://redis:6379/0                            # "redis" resolves to the redis container
```

No `localhost`, no IPs — Compose creates an internal DNS for you.

## Default Network

Without a `networks:` block, Compose creates one network named `<project>_default` and joins every service to it. That's almost always what you want for a small dev stack.

## Custom Networks

Split services into networks when you want isolation (e.g. db not reachable from frontend).

```yaml
services:
  frontend:
    networks: [frontend-net]

  api:
    networks: [frontend-net, backend-net]

  db:
    networks: [backend-net]              # not reachable from frontend

networks:
  frontend-net:
  backend-net:
```

## Port Exposure

```yaml
services:
  app:
    ports:
      - "3000:3000"                      # exposed on host:0.0.0.0:3000
  db:
    ports:
      - "127.0.0.1:5432:5432"            # only loopback — safer
  internal-worker:
                                         # no ports: only reachable inside Docker network
```

Rules of thumb:

- Bind to `127.0.0.1` for dev-only services (db, redis, message broker) — prevents random LAN exposure
- Omit `ports:` entirely for internal-only services
- Match `host:container` ports when convenient; use a different host port to avoid collisions

## `expose` vs `ports`

- `ports:` makes the port reachable from the host
- `expose:` documents intra-container availability only (no host binding)
- Both are advisory in Compose; the network policy is what really matters

## DNS Aliases

```yaml
services:
  db:
    networks:
      backend-net:
        aliases:
          - postgres
          - primary-db
```

Useful when migrating service names or supporting multiple consumers with different conventions.

## External Networks

Reuse a network created outside this Compose project:

```yaml
networks:
  shared:
    external: true
    name: my-shared-net
```

Lets multiple Compose projects talk to a shared service (e.g. a long-running local Postgres).

## Debugging Connectivity

```bash
# DNS resolution from inside a container
docker compose exec app nslookup db

# TCP reachability
docker compose exec app wget -qO- http://api:3000/health

# Inspect the network itself
docker network ls
docker network inspect <project>_default
```
