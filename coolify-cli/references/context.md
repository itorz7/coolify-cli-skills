# Contexts & Authentication

A **context** is one Coolify instance: a name, a URL, and an API token. You can configure several (e.g. `prod`, `staging`) and switch between them. The "default" context is used when you don't pass `--context`.

## Getting a token

1. In the Coolify dashboard, go to `/security/api-tokens`.
2. Create a token and copy it.

## Setting up auth

**Coolify Cloud** has a built-in `cloud` context — just set its token:

```bash
coolify context set-token cloud <token>
```

**Self-hosted** — add a context pointing at your instance URL:

```bash
coolify context add prod https://coolify.example.com <token>
coolify context add -d prod https://coolify.example.com <token>   # -d / --default: also make it the default
```

## Multi-instance workflow

```bash
coolify context add prod    https://prod.coolify.io    <token>
coolify context add staging https://staging.coolify.io <token>
coolify context use prod                 # set prod as default
coolify --context=staging server list    # one-off against staging without changing the default
```

## Command reference

| Command | What it does |
|---------|--------------|
| `coolify context list` | List all configured contexts and show which is default |
| `coolify context add <name> <url> <token>` | Add a context. `-d`/`--default` to set as default, `-f`/`--force` to overwrite an existing one |
| `coolify context get <name>` | Show one context's details |
| `coolify context use <name>` | Switch the default to `<name>` (alias for set-default) |
| `coolify context set-default <name>` | Set a context as the default |
| `coolify context set-token <name> <token>` | Update just the token |
| `coolify context update <name>` | Update properties: `-n`/`--name`, `-u`/`--url`, `-t`/`--token` |
| `coolify context delete <name>` | Remove a context |
| `coolify context verify` | Verify the current context's connection + authentication — run this first when something's off |
| `coolify context version` | Show the Coolify version of the current context's instance |

## Config file location

- Linux/macOS: `~/.config/coolify/config.json`
- Windows: `%APPDATA%\coolify\config.json`

`coolify config` prints the path. Supports multiple contexts.

## Tips

- `coolify context verify` is the fastest way to diagnose "is it me or the server?" — auth failures, wrong URL, and network issues all surface here.
- Per-command overrides (`--context`, `--token`) never mutate the stored config — they apply to that single invocation only. Use them for safe one-offs against another instance.
