Keeping Sendora up to date and your data safe.

## What to back up

1. The **database key** (`database.key`) — separately, off the server. Without it nothing can be restored.
2. The whole **data folder** (`/data` in the container): the database and the shared files.
3. Your configuration (`.env`, `sendora.env`, ConfigMap, Secrets).

Admin → Backups makes encrypted **database-only** backups; they do not contain the shared files.

## Full backup (Docker Compose)

```sh
docker compose stop
tar -czf sendora-backup-$(date +%F).tar.gz data
docker compose start
```

On Kubernetes: scale to zero, copy the volume, scale back to one ([Kubernetes guide](https://github.com/mhenderik/sendora/blob/main/docs/kubernetes.md)).

## Upgrade

1. Read the [changelog](https://github.com/mhenderik/sendora/blob/main/CHANGELOG.md).
2. Make a backup.
3. Change the image version (Compose: `SENDORA_VERSION` in `.env`, then `docker compose pull && docker compose up -d`; Kubernetes: the `image:` line).
4. Check the log. Migrations run at start and only add tables or columns.

Going back to an older version after an upgrade is not supported: restore the backup made before the upgrade.

Details: [docs/backup-and-migration.md](https://github.com/mhenderik/sendora/blob/main/docs/backup-and-migration.md).
