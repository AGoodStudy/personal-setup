# Debugging

## Logs

```bash
docker compose logs -f app               # follow logs of one service
docker compose logs --tail=50 db         # last 50 lines of one service
docker compose logs -f                   # follow all services
docker compose logs --since=10m          # last 10 minutes
docker compose logs --timestamps         # add timestamps
```

For a single container outside Compose:

```bash
docker logs -f --tail=50 <container>
```

## Exec Into a Running Container

```bash
docker compose exec app sh                # interactive shell
docker compose exec db psql -U postgres   # one-off command
docker compose exec -u root app sh        # as root (if not the default)
```

`exec` runs in an existing container. For a fresh container with an image:

```bash
docker run --rm -it node:22-alpine sh
```

## Inspect

```bash
docker compose ps                         # list services + state
docker compose top                        # processes in each container
docker stats                              # live resource usage
docker compose config                     # show resolved compose file
docker inspect <container|image>          # full JSON dump
```

`docker compose config` is great for catching env-var interpolation mistakes before things start.

## Rebuilding

```bash
docker compose up --build                 # rebuild changed images, then start
docker compose build --no-cache app       # force full rebuild of one service
docker compose up --force-recreate        # recreate containers even if config unchanged
```

## Cleaning Up

```bash
docker compose down                       # stop + remove containers (keep volumes)
docker compose down -v                    # also remove named volumes (DESTRUCTIVE)
docker compose down --remove-orphans      # drop services no longer in the file

docker system df                          # see what's using disk
docker image prune                        # remove dangling images
docker system prune                       # remove containers + networks + dangling images
docker system prune -a --volumes          # nuke EVERYTHING unused (very destructive)
```

## Networking Issues

```bash
# Can the app see the db?
docker compose exec app nslookup db
docker compose exec app wget -qO- http://api:3000/health
docker compose exec app nc -zv db 5432

# Inspect the network and who's on it
docker network ls
docker network inspect <project>_default
```

## Volume / File Issues

```bash
# What's mounted into the container?
docker inspect <container> --format '{{json .Mounts}}' | jq

# What's actually inside a named volume?
docker run --rm -v pgdata:/data alpine ls -la /data
```

## Build Issues

```bash
# Show every layer + size
docker history myapp:latest

# Re-run a failing step interactively
docker build --target dev -t myapp:dev .
docker run --rm -it myapp:dev sh
```

For complex builds, use `docker buildx build --progress=plain` to get full step output.

## Health Check Diagnostics

```bash
docker inspect <container> --format '{{json .State.Health}}' | jq
```

Shows the last N health check results (status + output). If the check is failing, run the same command manually inside the container with `docker compose exec`.

## Performance

```bash
docker stats                              # live CPU/mem/io per container
docker compose top                        # processes inside each
```

For deeper profiling, run an APM/profiler agent inside the container or use host-level `perf`/`bpftrace` on Linux.
