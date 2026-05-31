# Services (one-click stacks)

A **service** is a one-click application stack (e.g. a pre-packaged self-hosted tool, often multi-container). Aliases for the noun: `service`, `services`, `svc`.

## Discover available service types

The set of one-click types is defined by your Coolify instance — list them rather than guessing:

```bash
coolify service create --list-types
```

## Finding services and reading state

```bash
coolify service list
coolify service list --format json
coolify service get <uuid>
```

## Creating a service

Requires `--project-uuid` and `--server-uuid`. Add `--instant-deploy` to deploy on creation.

```bash
coolify service create <type> \
  --project-uuid <uuid> --server-uuid <uuid> \
  --name my-service \
  --instant-deploy
```

Other flags:

- `--docker-compose`: supply custom Docker Compose content for advanced customization.
- `--description`, `--destination-uuid`, `--environment-uuid` / `--environment-name`.

## Lifecycle

A service may run several containers; these commands act on all of them.

```bash
coolify service start <uuid>      # deploy all containers
coolify service stop <uuid>       # stop all containers
coolify service restart <uuid>    # restart all containers
```

## Deleting

```bash
coolify service delete <uuid>          # prompts unless --force
coolify service delete <uuid> --force
```

By default also removes configurations, connected networks, and volumes, and runs docker cleanup — each is a flag (default **true**) you can disable: `--delete-configurations`, `--delete-connected-networks`, `--delete-volumes`, `--docker-cleanup`.

## Environment variables

Same shape as app env vars, including the build-time/runtime split.

```bash
coolify service env list <service-uuid>
coolify service env get <service-uuid> <env-uuid-or-key>
coolify service env create <service-uuid> --key FOO --value bar
coolify service env update <service-uuid> <env-uuid-or-key> --value baz
coolify service env delete <service-uuid> <env-uuid> --force
coolify service env sync <service-uuid> --file .env --build-time
```

Modifiers: `--build-time` (default true), `--runtime` (default true), `--is-literal`, `--is-multiline`, `--comment`.

## Storage

Services have sub-resources (individual containers), so `storage create` additionally needs `--resource-uuid` to say *which* container the storage attaches to.

```bash
coolify service storage list <service-uuid>
coolify service storage create <service-uuid> \
  --resource-uuid <sub-resource-uuid> \
  --type persistent --mount-path /data --name vol
coolify service storage update <service-uuid> --uuid <storage-uuid> --type persistent --mount-path /data2
coolify service storage delete <service-uuid> <storage-uuid>
```

`file`-type storage adds `--content`, `--is-directory`, `--fs-path`, same as apps.
