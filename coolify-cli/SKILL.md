---
name: coolify-cli
description: Use when managing a Coolify instance (cloud or self-hosted) from the command line via the `coolify` CLI — deploying applications, creating or managing databases and one-click services, configuring servers and contexts, syncing environment variables, scheduling backups, or watching deployment logs. Trigger this whenever the user mentions Coolify, the `coolify` command, deploying an app to their Coolify server, a Coolify project/app/database/service UUID, or self-hosted PaaS deploys that go through Coolify — even if they don't name the exact subcommand.
---

# Coolify CLI

The `coolify` CLI manages Coolify instances (Coolify Cloud and self-hosted). It wraps the Coolify REST API (`/api/v1/`) and covers servers, projects, applications, databases, one-click services, deployments, environment variables, backups, private keys, and GitHub App integrations.

Everything you need is reachable through `coolify <noun> <verb>`. This file covers the mental model, auth, and the most common workflows. Detailed command-by-command reference lives in `references/` — read the relevant file when you need exact flags.

## Mental model

Coolify's object hierarchy, from outside in:

```
context (an instance: cloud or self-hosted URL + token)
  └─ server (a machine Coolify deploys onto)
       └─ project
            └─ environment (e.g. "production")
                 └─ resource  ─┬─ application  (git repo, Dockerfile, or image)
                               ├─ database     (postgres, mysql, redis, ...)
                               └─ service      (one-click stacks)
```

Key facts that save round-trips:

- **Almost everything is addressed by UUID, not name.** Run a `list` first to find the UUID, then act on it. The *one* exception is teams, which use numeric IDs.
- **You usually need both a `--project-uuid` and a `--server-uuid` to create a resource.** Get them from `coolify project list` and `coolify server list`.
- **Sensitive fields (tokens, passwords, IPs, emails) are hidden by default.** Add `-s` / `--show-sensitive` to reveal them.
- **Output is `table` by default.** Add `--format json` (compact) or `--format pretty` (indented) when you need to parse or pipe output — JSON is far easier to extract UUIDs from than the table view.

## First: confirm you can reach the instance

Before doing real work, verify auth and which instance you're pointed at. This avoids the classic mistake of deploying to the wrong environment.

```bash
coolify context list          # which instances are configured, which is default
coolify context verify        # check the current context's connection + auth
```

If nothing is configured yet, or for the full auth/multi-instance story, read **references/context.md**.

## Common workflows

These are the paths users actually ask for. Each names the reference file with the full flag list.

### Deploy an existing app and watch it

```bash
coolify app list --format json                 # find the app UUID (or name)
coolify deploy name my-application             # deploy by name (alias: app start)
coolify deploy list                            # see in-progress deployments + their UUIDs
coolify app deployments logs <app-uuid> --follow   # stream build/deploy logs live
```

`coolify app start <uuid>` is an alias for `deploy` and also takes `--force` (rebuild) and `--instant-deploy` (skip queue). To deploy several at once: `coolify deploy batch api,worker,frontend --force`. Full details: **references/deploy.md**.

### Create a new application from a git repo

```bash
coolify app create public \
  --project-uuid <uuid> --server-uuid <uuid> \
  --git-repository https://github.com/user/repo --git-branch main \
  --build-pack nixpacks --ports-exposes 3000 \
  --instant-deploy
```

There are five creation modes — `public`, `github` (private via GitHub App), `deploy-key` (private via SSH key), `dockerfile`, and `dockerimage`. Pick by where the code lives. Full flag lists and the other modes: **references/apps.md**.

### Sync environment variables from a .env file

```bash
coolify app env sync <app-uuid> --file .env.production --build-time --preview
```

`sync` updates existing vars and creates missing ones — it does **not** delete vars absent from the file. For single-var create/update/delete and the build-time vs runtime vs preview distinction, see **references/apps.md**.

### Create and deploy a database or a one-click service

```bash
coolify database create postgresql --project-uuid <uuid> --server-uuid <uuid> --instant-deploy
coolify service create --list-types          # discover available one-click service types
coolify service create <type> --project-uuid <uuid> --server-uuid <uuid> --instant-deploy
```

Supported DB types: `postgresql`, `mysql`, `mariadb`, `mongodb`, `redis`, `keydb`, `clickhouse`, `dragonfly`. Per-engine credential flags and lifecycle commands: **references/databases.md** and **references/services.md**.

### Schedule and trigger database backups

```bash
coolify database backup create <db-uuid> --frequency "0 2 * * *" --enabled --save-s3
coolify database backup trigger <db-uuid> <backup-uuid>    # run one now
```

Retention, S3, and execution management: **references/databases.md**.

### Manage servers, keys, and GitHub Apps

```bash
coolify server list
coolify server add <name> <ip> <private-key-uuid> --validate
coolify private-key list
```

Full server/key/GitHub-App reference: **references/server.md**.

## Command map → reference files

Reach for the matching file when you need exact flags, sub-commands, or edge cases:

| Domain | Commands | Reference |
|--------|----------|-----------|
| Contexts & auth | `context *` (add, use, verify, set-token, version) | `references/context.md` |
| Applications | `app *` (create, get, list, start/stop/restart, logs, env, storage, deployments, previews, update, delete) | `references/apps.md` |
| Databases | `database *` (create, lifecycle, env, storage, backup) | `references/databases.md` |
| Services | `service *` (create, lifecycle, env, storage) | `references/services.md` |
| Servers, keys, GitHub, projects | `server *`, `private-key *`, `github *`, `project *`, `resource list`, `teams *` | `references/server.md` |
| Deployments | `deploy *` (name, uuid, batch, list, get, cancel) | `references/deploy.md` |

## Global flags (work on every command)

- `--context <name>` — target a specific instance for this one command (overrides the default).
- `--token <token>` — override the context's token for this call.
- `--format table|json|pretty` — output format; default `table`.
- `-s`, `--show-sensitive` — reveal hidden secret fields.
- `--debug` — verbose debugging output.

## Install (only if `coolify` isn't found)

```bash
curl -fsSL https://raw.githubusercontent.com/coollabsio/coolify-cli/main/scripts/install.sh | bash   # Linux/macOS
brew install coollabsio/coolify-cli/coolify-cli                                                      # Homebrew
go install github.com/coollabsio/coolify-cli/coolify@latest                                          # Go
```

```powershell
irm https://raw.githubusercontent.com/coollabsio/coolify-cli/main/scripts/install.ps1 | iex          # Windows (PowerShell)
```

`coolify version` confirms the install; `coolify update` upgrades the CLI itself.

> **Full command catalog:** `references/llms-full.txt` is the upstream [`llms-full.txt`](https://github.com/coollabsio/coolify-cli/blob/v4.x/llms-full.txt) — every command, flag, and example. Reach for it when a flag isn't covered in the focused reference files.
