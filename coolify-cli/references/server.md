# Servers, Projects, Private Keys, GitHub Apps, Teams

The supporting infrastructure that apps/databases/services live on. Most resource creation needs a `--server-uuid` and `--project-uuid`, so this is where you go to find those.

## Servers

A **server** is a machine Coolify deploys onto. Aliases: `server`, `servers`.

```bash
coolify server list                              # all servers + status
coolify server get <uuid>                        # one server's detail
coolify server get <uuid> --resources            # include the resources running on it
coolify server add <name> <ip> <private-key-uuid>   # register a server
coolify server add <name> <ip> <key-uuid> -u root -p 22 --validate
coolify server validate <uuid>                   # re-run validation (connectivity, docker, etc.)
coolify server remove <uuid>
coolify server domains <uuid>                    # domains configured on this server
```

`server add` flags: `-u`/`--user` (default `root`), `-p`/`--port` (default `22`), `--validate` (validate right after adding). The third positional arg is the UUID of a private key Coolify uses to SSH in — see Private keys below.

## Projects

A **project** groups resources. Aliases: `project`, `projects`.

```bash
coolify project list                 # all projects (get UUIDs here for resource creation)
coolify project get <uuid>
coolify project create --name "My Project" --description "optional"
```

## Resources

```bash
coolify resource list                # every resource (apps, dbs, services) across the instance
```

Handy for a quick inventory or to find a resource's name for `deploy name`.

## Private keys

SSH keys Coolify uses to reach servers and private git repos. Aliases: `private-key`, `private-keys`, `key`, `keys`.

```bash
coolify private-key list
coolify private-key add <name> <private-key-or-file>   # paste the key text, or a path to the key file
coolify private-key remove <uuid>
```

The UUID from `private-key list` is what you feed to `server add` and to `app create deploy-key --private-key-uuid`.

## GitHub Apps

Integrations for deploying private repos. Aliases: `github`, `gh`, `github-app`, `github-apps`.

```bash
coolify github list                              # configured GitHub Apps + their UUIDs
coolify github get <app-uuid>
coolify github repos <app-uuid>                  # repos this app can access
coolify github branches <app-uuid> owner/repo    # branches in a repo
coolify github delete <app-uuid> --force
```

Creating one requires values from the GitHub App's settings page:

```bash
coolify github create \
  --name "My GH App" \
  --app-id <id> --installation-id <id> \
  --client-id <id> --client-secret <secret> \
  --html-url https://github.com --api-url https://api.github.com \
  --private-key-uuid <uuid>
```

Optional: `--organization`, `--webhook-secret`, `--custom-port`, `--custom-user`, `--system-wide` (cloud only). `coolify github update <app-uuid>` updates any of these fields. The app's UUID is then passed to `app create github --github-app-uuid`.

## Teams

The **only** resource addressed by a numeric **ID**, not a UUID. Aliases: `teams`, `team`.

```bash
coolify teams list                  # teams you can access
coolify teams current               # the team tied to your current token
coolify teams get <team-id>
coolify teams members list          # members of the current team
coolify teams members list <team-id>
```
