# Databases

A **database** is a managed data store Coolify runs in a container. Aliases for the noun: `database`, `databases`, `db`, `dbs`.

## Supported types

Pass one as `<type>` to `coolify database create`:

`postgresql`, `mysql`, `mariadb`, `mongodb`, `redis`, `keydb`, `clickhouse`, `dragonfly`

## Finding databases and reading state

```bash
coolify database list
coolify database list --format json
coolify database get <uuid>
coolify database get <uuid> -s        # reveal passwords/connection strings (hidden by default)
```

## Creating a database

Always requires `--project-uuid` and `--server-uuid`. Add `--instant-deploy` to start it right away.

```bash
coolify database create postgresql \
  --project-uuid <uuid> --server-uuid <uuid> \
  --name my-db \
  --postgres-db appdb --postgres-user app --postgres-password s3cret \
  --instant-deploy
```

### Per-engine credential flags

Each engine has its own credential flags; pass the ones for the type you chose:

- **postgresql**: `--postgres-db`, `--postgres-user`, `--postgres-password`
- **mysql**: `--mysql-database`, `--mysql-user`, `--mysql-password`, `--mysql-root-password`
- **mariadb**: `--mariadb-database`, `--mariadb-user`, `--mariadb-password`, `--mariadb-root-password`
- **mongodb**: `--mongo-database`, `--mongo-root-username`, `--mongo-root-password`
- **redis**: `--redis-password`
- **keydb**: `--keydb-password`
- **dragonfly**: `--dragonfly-password`
- **clickhouse**: `--clickhouse-admin-user`, `--clickhouse-admin-password`

If you omit credentials, Coolify generates them — read them back with `coolify database get <uuid> -s`.

### Other create flags

- `--image`: override the Docker image (e.g. pin a version).
- `--is-public` + `--public-port`: expose the DB on a public port (use with care).
- `--limits-cpus` (e.g. `0.5`, `2`), `--limits-memory` (e.g. `512m`, `2g`).
- `--description`, `--destination-uuid`, `--environment-uuid` / `--environment-name`.

## Lifecycle

```bash
coolify database start <uuid>
coolify database stop <uuid>
coolify database restart <uuid>
```

## Updating

`coolify database update <uuid>` changes only the fields you pass: `--name`, `--description`, `--image`, `--is-public`, `--public-port`, `--limits-cpus`, `--limits-memory`.

## Deleting

```bash
coolify database delete <uuid>
```

By default this also removes configurations, connected networks, and volumes, and runs docker cleanup. Each is a flag (all default **true**) you can turn off: `--delete-configurations`, `--delete-connected-networks`, `--delete-volumes`, `--docker-cleanup`. Pass `--delete-volumes=false` to keep the data.

## Environment variables

Same shape as app env vars, minus the build-time/runtime/preview split (databases have no build step).

```bash
coolify database env list <db-uuid>
coolify database env get <db-uuid> <env-uuid-or-key>
coolify database env create <db-uuid> --key FOO --value bar
coolify database env update <db-uuid> <env-uuid-or-key> --value baz
coolify database env delete <db-uuid> <env-uuid> --force
coolify database env sync <db-uuid> --file .env
```

Modifiers on create/update/sync: `--is-literal`, `--is-multiline`, `--is-shown-once`, `--comment`.

## Storage

Same model as app storage — `persistent` volumes and `file` mounts.

```bash
coolify database storage list <db-uuid>
coolify database storage create <db-uuid> --type persistent --mount-path /var/lib/data --name data-vol
coolify database storage update <db-uuid> --uuid <storage-uuid> --type persistent --mount-path /var/lib/data2
coolify database storage delete <db-uuid> <storage-uuid>
```

## Backups

Backups are **scheduled configurations** attached to a database; each run is an **execution**. The two-UUID commands take the database UUID first, then the backup-config UUID.

### Create a schedule

```bash
coolify database backup create <db-uuid> \
  --frequency "0 2 * * *" \   # cron: daily at 02:00
  --enabled \
  --save-s3
```

Key flags:

- `--frequency`: cron expression (e.g. `0 0 * * *` = daily midnight).
- `--enabled`: turn the schedule on.
- `--save-s3` + `--s3-storage-uuid`: also push to S3. `--disable-local-backup` to keep *only* S3 copies.
- `--dump-all` or `--databases-to-backup <csv>`: what to dump.
- Retention — local: `--retention-amount-locally`, `--retention-days-locally`, `--retention-max-storage-locally` (e.g. `1GB`); S3 equivalents with `-s3`.
- `--timeout`: backup timeout in seconds.

### Manage and run

```bash
coolify database backup list <db-uuid>
coolify database backup update <db-uuid> <backup-uuid> --frequency "0 3 * * *" --enabled
coolify database backup trigger <db-uuid> <backup-uuid>            # run one immediately
coolify database backup executions <db-uuid> <backup-uuid>        # list past runs
coolify database backup delete <db-uuid> <backup-uuid> --delete-s3
coolify database backup delete-execution <db-uuid> <backup-uuid> <execution-uuid> --delete-s3
```

`--delete-s3` on the delete commands also removes the files from S3 (otherwise they're left in place).
