# Deploy a project

DevHub clones a Git repository, builds it and serves it at a preview address. Pushing the production branch updates production; any other branch gives a preview.

**You need:** an [API key](./create-an-api-key.md) (for the CLI or API) or a signed-in dashboard, and a Git repository URL DevHub can clone.

## In the dashboard

Open **New project**, paste the repository URL and press **Deploy**.

![The New project screen: one box for a Git repository URL or container image, and a Deploy button.](../assets/devhub-new-project.png)

## Start a deployment from the CLI or API

With the CLI:

```bash
export SHADW_API_URL=https://api.shadw.cloud
export SHADW_TOKEN=<your key>
shadw deploy
```

With the API:

```bash
curl -s -X POST https://dev.autheo.com/cloud/v1/git/deploy \
  -H "Authorization: Bearer $AUTHEO_KEY" -H "Content-Type: application/json" \
  -d '{"repo_url":"https://github.com/<owner>/<repo>.git","project":"my-site","branch":"main"}'
```

The reply contains a build id. The app is served at `https://<project>.couchflare.app` (not `couchflare.com`, which is the dashboard, and not the `*.apps.autheo.com` alias a build may report). Useful options: `root_dir` for a monorepo subfolder, `target` to force `production` or `preview`, and `use_cache` to skip the dependency cache. Every field is listed in the [reference](../devhub/api.md#create-a-deployment).

## Watch the build

```bash
curl -s https://dev.autheo.com/cloud/v1/builds/<build-id> -H "Authorization: Bearer $AUTHEO_KEY"
```

The state is `building`, `ready` or `error`, with the log. When it is `ready`, the project appears on the **Projects** page with its production address, recent previews and usage.

![The Autheo Team workspace on DevHub: projects with their preview addresses, usage and recent previews.](../assets/devhub-projects.png)

::: warning Build commands need an isolated build executor
DevHub refuses repository-controlled commands (`npm install`, build steps) unless the node has an isolated build executor. Without one, the build fails with `BUILD_ISOLATION_UNAVAILABLE` and only pre-built static files deploy. This was the case on 10 December 2026. Commit the built site, or ask your node operator.
:::

## Deploy again

- **Project name already exists.** A new deploy with a name your team already uses can return `409`. Use `POST /v1/projects/{project}/redeploy` to rebuild the latest source with the current settings, or pick a new project name.
- **Roll back.** `POST /v1/deployments/{id}/promote` points the production address at an earlier deployment with no rebuild.

## Set environment variables

```bash
curl -s -X POST https://dev.autheo.com/cloud/v1/projects/my-site/env \
  -H "Authorization: Bearer $AUTHEO_KEY" -H "Content-Type: application/json" \
  -d '{"key":"API_URL","value":"https://example.com"}'
```

Sensitive values are encrypted at rest. Redeploy afterwards so the new build sees them.

## Check it worked

Open the production address from the Projects page (it ends in `.couchflare.app`), and confirm the build log ends in `ready`. If it does not, see [Troubleshooting](../troubleshooting/index.md).

Next: [connect a custom domain](./connect-a-custom-domain.md).
