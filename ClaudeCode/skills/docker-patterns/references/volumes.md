# Volumes

Three kinds, each with a clear purpose.

## Named Volume — Persistent Data

```yaml
services:
  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

- Managed by Docker, lives outside the container lifecycle
- Survives `docker compose down` (lost only on `docker compose down -v`)
- Use for databases, message brokers, anything you don't want to lose

## Bind Mount — Source Code Hot Reload

```yaml
services:
  app:
    volumes:
      - .:/app                           # host path : container path
```

- Maps a host directory into the container
- Edits on the host are visible instantly inside the container
- Use only in development — too slow and too coupled for production

## Anonymous Volume — Protect Container Files from a Bind Mount

```yaml
services:
  app:
    volumes:
      - .:/app                           # bind mount whole repo
      - /app/node_modules                # anonymous — preserves container's node_modules
      - /app/.next                       # anonymous — preserves build cache
```

Without the anonymous volume, the empty `node_modules` on the host would shadow the container's `node_modules`, breaking the app.

## Init Scripts

Mount SQL/shell scripts into a database init directory.

```yaml
services:
  db:
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
```

Postgres / MySQL run files in `/docker-entrypoint-initdb.d/` on first start (when the data dir is empty).

## Volume Drivers

```yaml
volumes:
  uploads:
    driver: local
    driver_opts:
      type: nfs
      o: addr=nfs.example.com,rw
      device: ":/exports/uploads"
```

For prod-like setups you may need NFS, S3-backed FUSE, or cloud-specific drivers. For local dev, the default `local` driver is fine.

## Performance on macOS / Windows

Bind mounts on macOS and Windows go through a virtualized filesystem and are noticeably slower than on Linux. Mitigations:

- Use the `:cached` or `:delegated` mount option (older Compose syntax)
- Move heavy directories (`node_modules`, build caches) to anonymous volumes
- Use Docker Desktop's "VirtioFS" / "gRPC FUSE" setting for newer versions
- For very large repos, consider a dev container in WSL2 / Lima / OrbStack

## Cleanup

```bash
docker volume ls                         # list volumes
docker volume inspect pgdata             # inspect one
docker volume rm pgdata                  # delete one (must not be in use)
docker volume prune                      # remove ALL unused volumes
docker system prune --volumes            # nuke everything unused
```

`prune` commands are destructive — confirm what's being removed first.
