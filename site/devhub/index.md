# DevHub (Layer 0)

**Autheo DevHub** at [dev.autheo.com](https://dev.autheo.com) is Autheo's developer cloud: Git deployments, serverless functions, containers, static sites, databases, cron jobs, workflows, domains, logs and game servers, run on a peer-to-peer compute fabric instead of a single cloud region. Its code is [autheo-os/L0_devhub_deploy](https://github.com/autheo-os/L0_devhub_deploy) (commit `29abc9f`, 2026-10-12). The node software is called **Hive**.

This page covers what is implemented and how to use it. For step-by-step tasks, start with the [how-to guides](../how-to/index.md). The generated [DevHub API and CLI reference](./api.md) lists every endpoint and command.

## How it is built

The repository README describes these layers, top to bottom:

| Layer | What it contains |
| --- | --- |
| Developer experience | CLI, SDKs, Git, dashboard, APIs, templates, docs |
| Application runtime | Functions, containers, static apps, services, AI |
| Distributed compute | "Fluid compute", warm pools, autoscaling, microVMs |
| Compute fabric | Cloud, edge, private, community and mobile/IoT nodes |
| Data fabric | CRDTs, local state, replication, storage, databases |
| Network fabric | Iroh/QUIC peer-to-peer, relays, DNS, anycast, edge routing |
| Identity and trust | Node identity, encryption, veritas reputation, attestation |
| Resource marketplace | Compute, storage, bandwidth, hosting priced in THEO |
| Autheo network | Cosmos SDK, IBC, EVM, CometBFT |

In code these map to Rust crates such as `hive-cloud` (the node and its admin REST API), `hive-p2p`, `hive-edge`, `hive-crsql` (CRDT SQLite), `fluid-compute`, `fluid-gateway`, and the CLIs `shadw-cli`, `hivectl` and `fluidctl`; the dashboard is the Next.js app in `ui/`.

::: warning Design direction vs shipped
Post-quantum key agreement, hardware attestation, veritas reputation and on-chain settlement are described in the README as design direction. Marketplace ↔ DevHub integration has four private HMAC routes implemented; capacity holds, allocation status, usage ingestion and callbacks are documented in `docs/openapi/README.md` but **not implemented**.
:::

## What is live today

The owner states (4 December 2026) that DevHub is going live as two instances, one for testnet and one for mainnet, and already deploys projects and databases.

Checked on 10 December 2026, with a project deployed through the API:

| Surface | Result |
| --- | --- |
| API base `https://dev.autheo.com/cloud`: whoami, projects, deploy, builds (with an API key) | Worked |
| `https://couchflare.com/cloud/healthz` | 200 (the same DevHub, on the domain Autheo is testing on) |
| Deploy a Git repository (`POST /v1/git/deploy`) and read the build | Works; the build reached `ready` |
| The deployed app at `https://<project>.couchflare.app` | Served (HTTP 200, valid certificate) |
| `https://<project>.couchflare.com` | Returns the DevHub dashboard page for any name; it is not an app address |
| `https://<project>.apps.autheo.com` (the alias a build reports) | Did not connect (certificate error; a fix is pending with whoever runs the Cloudflare account) |
| Builds that run repository commands (`npm install`, build steps) | Refused with `BUILD_ISOLATION_UNAVAILABLE` unless the node has an isolated build executor; only pre-built static files deploy. A node-side fix was requested and is not confirmed |

Earlier check, anonymous, on 2026-10-12:

| Surface | Result |
| --- | --- |
| `https://dev.autheo.com/` and marketing/docs pages (`/docs`, `/features`, `/pricing`, `/status`, `/blog` …) | Served (HTTP 200) |
| Dashboard routes (`/projects`, `/deployments`, `/new`, `/settings/api-keys`, `/run-node` …) | Redirect to `/sign-in`; an account is required |
| `/api`, `/api/market/theo` on dev.autheo.com | 404 |
| `https://api.shadw.cloud/healthz` (API host) | Returned `ok` |
| `https://dev.autheo.com/llms.txt` | Served |
| `https://api.autheo.dev` (named on an older getting-started page) | Did not resolve (DNS). Not a live host: use `https://dev.autheo.com/cloud` (see 10 December check above) |

You use DevHub through the signed-in dashboard, or through the API or CLI with a key created in the dashboard. See [Status](../reference/status.md) for the wider evidence matrix.

## Authentication

Every API request carries `Authorization: Bearer <key>`, which scopes it to your team. Create keys under **Settings → API keys** in the dashboard, or with `POST /v1/apikeys` once you hold a key (see [Create an API key](../how-to/create-an-api-key.md)). Dashboard sign-in uses Clerk.

## The dashboard

Screenshots of the hosted DevHub at [couchflare.com](https://couchflare.com), captured 7 December 2026.

![The Autheo Team workspace on DevHub: projects with their preview addresses, usage and recent previews.](../assets/devhub-projects.png)

The projects page lists every project deployed from a GitHub repository, with its production address, recent previews and usage.

![Team settings: API keys, webhooks, notifications and the node the team runs on.](../assets/devhub-team-settings.png)

Team settings is where you create the API key an agent or the MCP server uses (see [Authentication](#authentication)).

![Enterprise settings: SAML single sign-on, SCIM directory sync, audit-log streaming and IP blocking.](../assets/devhub-enterprise.png)

Enterprise settings hold SAML, SCIM, audit-log streaming and IP blocking.

## Where your app is served

Deployed apps are served at `https://<project>.couchflare.app`. `couchflare.com` is the dashboard and API host, not an app address. The `*.apps.autheo.com` alias that a build may report is not the address the app answers on. A custom domain replaces it; see [Connect a custom domain](../how-to/connect-a-custom-domain.md).

## Deploy with the CLI

The DevHub CLI is built from `crates/shadw-cli`. Its binary is `shadw`.

```bash
# configure once (writes ~/.shadw/config.json), or export the variables below
shadw auth
export SHADW_API_URL=https://api.shadw.cloud   # DevHub API host; local node: http://127.0.0.1:8786
export SHADW_TOKEN=<api key>
export SHADW_TEAM=<team slug>                  # optional

shadw deploy                 # clone → build → deploy a Git repository
shadw build                  # build status and streamed logs
shadw deployments            # list, promote (rollback), delete
shadw projects               # settings, env vars, redeploy, domains
shadw observability          # overview, logs, resources, metrics, regions, nodes
shadw api                    # call any endpoint directly
```

Run `shadw <command> --help` for flags. The full command list is in the [reference](./api.md#devhub-cli-commands).

## Deploy with the API

The core flow uses four endpoints from the [reference](./api.md):

1. `POST /v1/git/deploy` starts a build from a Git repository.
2. `GET /v1/builds/{id}` polls build status and logs.
3. `POST /v1/deployments/{id}/promote` makes a deployment live (also used to roll back).
4. `POST /v1/projects/{project}/env` and `POST /v1/projects/{project}/domains` configure environment variables and domains.

## Game servers

DevHub ships game server presets (for example Team Fortress 2, Don't Starve Together and GoldenEye: Source) with a guided setup in the dashboard. Each preset pins an upstream container image; see `docs/game-server-presets.md` in the repository.

## Run a node

Operators can contribute compute by running a Hive node. The dashboard's **Run a node** page (signed in) walks through it; the general model is in the [node operator guide](../guides/node-operator.md). The repository's `RUNBOOK.md` and `docs/LIVE_INFRA_RUNBOOK.md` cover self-hosting.

## Use DevHub from an AI agent

The [Autheo MCP server](../mcp/index.md) exposes DevHub read tools (deployments, builds and logs, nodes, domains, functions, cluster and mesh status, health) when you set `AUTHEO_DEVHUB_URL` (or `AUTHEO_PROFILE=dev` for the hosted DevHub) and a DevHub key. With `AUTHEO_ENABLE_WRITES=1` it also deploys a Git repository, redeploys, promotes, sets environment variables, attaches domains and deletes projects; each change previews first and needs `confirm=true`.

## Licence

DevHub's `LICENSE.md` is restrictive (an "Open BSL"-style licence, per the repository description); it is not MIT.
