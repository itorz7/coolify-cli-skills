# Applications

An **application** is code Coolify builds and runs: a git repo, a custom Dockerfile, or a prebuilt image. Aliases for the noun: `app`, `apps`, `application`, `applications`.

## Table of contents

- Finding apps and reading state
- Creating apps (5 modes)
- Lifecycle: start / stop / restart
- Logs
- Deployments
- Environment variables
- Storage (persistent volumes & file mounts)
- Updating and deleting
- Previews

## Finding apps and reading state

```bash
coolify app list                       # all apps (table)
coolify app list --format json         # easier to grab UUIDs from
coolify app get <uuid>                 # full detail on one app
```

## Creating apps

There are five creation modes. **Pick by where the code lives.** All modes require `--project-uuid` and `--server-uuid`. Add `--instant-deploy` to ship immediately after creation, `--name`/`--description` to label, and `--domains` to set the URL(s).

### `public` — public git repository

```bash
coolify app create public \
  --project-uuid <uuid> --server-uuid <uuid> \
  --git-repository https://github.com/user/repo \
  --git-branch main \
  --build-pack nixpacks \
  --ports-exposes 3000 \
  --instant-deploy
```

Required: `--project-uuid`, `--server-uuid`, `--git-repository`, `--git-branch`, `--build-pack`, `--ports-exposes`.

### `github` — private repo via a GitHub App

Same as `public` but with `--github-app-uuid` and a `owner/repo`-format repository. Required adds: `--github-app-uuid`. (`--git-repository` is `owner/repo`, not a URL.) Find the app UUID with `coolify github list`.

### `deploy-key` — private repo via SSH deploy key

Same as `public` but authenticated with an SSH key instead of a GitHub App. Required adds: `--private-key-uuid`. `--git-repository` is the SSH URL, e.g. `git@github.com:owner/repo.git`. List keys with `coolify private-key list`.

### `dockerfile` — build from inline Dockerfile content

```bash
coolify app create dockerfile \
  --project-uuid <uuid> --server-uuid <uuid> \
  --dockerfile "FROM node:18\nCOPY . .\nRUN npm install\nCMD [\"node\", \"index.js\"]"
```

Required: `--project-uuid`, `--server-uuid`, `--dockerfile`. `--ports-exposes` optional here.

### `dockerimage` — run a prebuilt image from a registry

```bash
coolify app create dockerimage \
  --project-uuid <uuid> --server-uuid <uuid> \
  --docker-registry-image-name nginx \
  --ports-exposes 80
```

Required: `--project-uuid`, `--server-uuid`, `--docker-registry-image-name`, `--ports-exposes`. `--docker-registry-image-tag` defaults to `latest`.

### Build-pack & build flags (shared by git-based modes)

- `--build-pack`: `nixpacks`, `static`, `dockerfile`, or `dockercompose`.
- `--build-command`, `--install-command`, `--start-command`: override the auto-detected commands.
- `--base-directory`: monorepo subdirectory to build from.
- `--publish-directory`: output dir for `static` builds.
- `--git-commit-sha`: pin to a specific commit.
- `--health-check-enabled` + `--health-check-path`: enable health checks.
- `--limits-cpus`, `--limits-memory`: resource caps.
- `--ports-mappings`: `host:container` port mappings.
- `--destination-uuid`: needed only if the server has multiple destinations.
- `--environment-uuid` / `--environment-name`: target a non-default environment.

## Lifecycle

```bash
coolify app start <uuid>                 # alias for `deploy`; initiates a deployment
coolify app start <uuid> --force         # force rebuild
coolify app start <uuid> --instant-deploy   # skip the queue
coolify app stop <uuid>
coolify app restart <uuid>
```

To deploy by name or in batch, see `deploy.md`.

## Logs

```bash
coolify app logs <uuid>                  # last 100 lines (runtime logs)
coolify app logs <uuid> -n 500           # -n / --lines: how many
coolify app logs <uuid> --follow         # stream like tail -f
```

These are the *running container* logs. For *build/deploy* logs, use the deployments commands below.

## Deployments

```bash
coolify app deployments list <app-uuid>                       # all deployments for this app
coolify app deployments logs <app-uuid>                       # logs of latest deployment (0 = all lines)
coolify app deployments logs <app-uuid> <deployment-uuid> --follow   # stream a specific deployment
coolify app deployments logs <app-uuid> --debuglogs           # include internal/hidden operations
```

Note the default line counts differ: `app logs` defaults to 100 lines, `app deployments logs` defaults to 0 (= all).

## Environment variables

```bash
coolify app env list <uuid>                 # regular vars
coolify app env list <uuid> --preview       # preview-deployment vars instead
coolify app env list <uuid> --all           # both (non-preview first, then preview)
coolify app env get <uuid> <env-uuid-or-key>
coolify app env create <uuid> --key API_KEY --value secret123
coolify app env update <uuid> <env-uuid-or-key> --value newsecret
coolify app env update <uuid> OLD_KEY --key NEW_KEY --value v   # --key renames
coolify app env delete <uuid> <env-uuid> --force
```

### Sync from a .env file

```bash
coolify app env sync <uuid> --file .env.production --build-time --preview
```

`sync` **updates existing vars and creates missing ones, but does NOT delete** vars that aren't in the file. To remove a var, `env delete` it explicitly.

### Build-time vs runtime vs preview vs literal

These flags exist on `create`, `update`, and `sync`:

- `--build-time` (default true): available during the build.
- `--runtime` (default true): available to the running container.
- `--preview` (default false): also exposed to preview deployments.
- `--is-literal`: do not interpolate `$OTHER_VAR` references — use the value verbatim.
- `--is-multiline`: value spans multiple lines.
- `--comment`: attach a note to the variable.

## Storage

Two storage types: `persistent` (a named Docker volume or host path) and `file` (a config file or directory mounted into the container).

```bash
coolify app storage list <app-uuid>

# persistent volume
coolify app storage create <app-uuid> --type persistent --mount-path /data --name my-volume

# inline config file
coolify app storage create <app-uuid> --type file --mount-path /app/config.yml --content "key: value"

coolify app storage update <app-uuid> --uuid <storage-uuid> --type persistent --mount-path /data2
coolify app storage delete <app-uuid> <storage-uuid>
```

For `file` directory mounts, set `--is-directory` and `--fs-path` (host directory). On `update`, address the storage with `--uuid` (the `--id` flag is deprecated); `--is-preview-suffix-enabled` adds a per-preview suffix.

## Updating an app's config

`coolify app update <uuid>` changes only the fields you pass. Common ones: `--name`, `--description`, `--domains` (comma-separated), `--git-branch`, `--git-repository`, `--build-command`, `--install-command`, `--start-command`, `--base-directory`, `--publish-directory`, `--ports-exposes`, `--ports-mappings`, `--docker-image`, `--docker-tag`, `--dockerfile`, `--health-check-enabled`, `--health-check-path`.

## Deleting an app

```bash
coolify app delete <uuid>          # prompts for confirmation
coolify app delete <uuid> --force  # skip the prompt — cannot be undone
```

## Previews (pull-request deployments)

```bash
coolify app previews delete <app-uuid> <pr-id> --force
```
