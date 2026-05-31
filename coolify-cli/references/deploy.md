# Deployments

The `deploy` commands trigger and track deployments. You can deploy by resource **name**, by **UUID**, or several at once in a **batch**, then list/get/cancel in-progress deployments.

## Triggering a deployment

```bash
coolify deploy name my-application        # deploy a single resource by its name
coolify deploy uuid <uuid>                # deploy by UUID
coolify deploy batch api,worker,frontend  # deploy several by name (comma-separated)
```

Shared flags on all three:

- `--force`: force a rebuild even if nothing changed.
- `--docker-tag <tag>`: override the Docker image tag for this deployment.
- `--pull-request-id <n>`: deploy as a preview for that PR.

Note: `coolify app start <uuid>` is an alias that also triggers a deployment (with `--force` and `--instant-deploy`). Use `deploy name`/`deploy batch` when you're working from names or shipping many at once.

## Watching deployments

```bash
coolify deploy list           # all currently-running deployments + their UUIDs
coolify deploy get <uuid>     # detail on one deployment
```

To stream the actual build/run output, use the app deployments-logs command (see `apps.md`):

```bash
coolify app deployments logs <app-uuid> --follow
```

## Cancelling

```bash
coolify deploy cancel <uuid>        # prompts for confirmation
coolify deploy cancel <uuid> -f     # -f / --force: skip the prompt
```

Cancelling stops the deployment process and cleans up temporary resources.

## Typical flow

```bash
coolify deploy name my-application          # kick it off
coolify deploy list                         # grab the deployment UUID
coolify app deployments logs <app-uuid> -f  # watch it build/deploy
# if it's wedged:
coolify deploy cancel <deployment-uuid> -f
```
