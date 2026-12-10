# Autheo MCP server

[autheo-os/autheo-MCP](https://github.com/autheo-os/autheo-MCP) is a [Model Context Protocol](https://modelcontextprotocol.io) server that lets an AI client (Claude Desktop, Claude Code, OpenClaw or any MCP stdio host) inspect Autheo DevHub, the Marketplace, the chain and the agent trust layer. It is read-only by default (52 tools); ten opt-in tools can change DevHub, 62 tools in all. The tool list is in the generated [MCP tool reference](./tools.md).

::: warning Live server, local-fixture verification
The owner states the MCP server is live (4 December 2026). The repository README states that the implementation was verified with local contract fixtures and real MCP stdio sessions, "not proof of access to a live Autheo installation". Every tool only calls the endpoints you configure. Nothing is enabled automatically.
:::

## What it can do

From the repository README at commit `483d74e` (version `0.3.0a1`):

| Area | Read-only capability |
| --- | --- |
| Marketplace | Public listings, listing detail and capacity; with a buyer session: orders, placement policies, settlement status; with a provider session: profile, listings, node bindings, orders, reward accounting |
| DevHub (Layer 0) | Nodes, deployments and their resources, project discovery and settings, builds, log tails, domains, functions, health, overview, cluster, mesh, security and wallet reads; wait for a build to finish |
| Private bridge | HMAC-signed L0 advertisement reads, optional private CA and client certificate for the gateway's mTLS |
| Estimates | Exact-decimal listing price estimates marked `authoritative_quote: false`. No reservation, checkout, payment, allocation, purchase or deployment is created |
| Chain | CometBFT RPC reads and independently configured Cosmos REST reads |
| THEO display price | From Marketplace `/api/market/theo` or an explicit JSON feed; stale or unavailable values are not used for conversions |
| Agent trust (optional) | Five inspection tools and `autheo://agent-trust` that verify a short-lived signed summary from the [Autheo Agent Environment](https://github.com/autheo-os/autheo-agent-environment) with an operator-pinned key |

It exposes **no** private keys, wallet custody, payments, approval overrides, mandate issuance or chain transactions.

## Opt-in DevHub change tools

Set `AUTHEO_ENABLE_WRITES=1` to register ten tools that change DevHub: `autheo_devhub_deploy_git`, `autheo_devhub_redeploy_project`, `autheo_devhub_promote_deployment` (also rolls back), `autheo_devhub_set_env_var`, `autheo_devhub_delete_env_var`, `autheo_devhub_attach_domain` and `autheo_devhub_delete_project`, plus three for databases: `autheo_devhub_create_database` (postgres, redis, blob, queue, vector, pubsub, realtime, sqlite or supabase), `autheo_devhub_delete_database` and `autheo_devhub_rotate_database_credentials`. A database attaches to one project: DevHub injects its connection string into that project's environment, and the health tool checks that it arrived. Use the project name the deploy returned, since a taken name gets a suffix. Reading databases (`autheo_devhub_list_databases`, `autheo_devhub_get_database`, `autheo_devhub_database_health`) is read-only and never returns secrets.

Every one is a **preview** until you call it again with `confirm=true`. The preview shows the exact request and hides secret values. Deleting a project is permanent and also needs `confirm_name` equal to the project name. A deploy with no project name gets a readable one derived from the repository (for example `calm-heron-3fa9`), the same in the preview and the confirmed call and skipping names already in your account; the preview says if a name you gave already exists. If a name is taken a short suffix is added and the deploy retried. `wait=true` waits for the build and returns its state and url. `autheo_devhub_check_project_name` tells you whether a name is free, and `autheo_devhub_get_project` answers not-found for a project that does not exist. If the hosted redeploy route answers 404, pass the project's `build_id` and the tool deploys that repository again with `redeploy=true`.

On 5 December 2026 deploy, redeploy, name retry and delete were exercised against the hosted DevHub at couchflare.com.

Deployed apps are served at `https://<project>.couchflare.app`. `couchflare.com` is the dashboard and API host, not an app address. The `*.apps.autheo.com` alias that a build may report is not the address the app answers on. With `AUTHEO_PROFILE=dev` the deploy tools return and check the `couchflare.app` address.

## Install

Needs Python 3 and git.

```bash
git clone https://github.com/autheo-os/autheo-MCP.git
cd autheo-MCP
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
python -m pip install -e '.[dev]'      # add ,trust for the agent trust tools: '.[dev,trust]'
autheo-mcp                      # or: python -m autheo_mcp.server
```

The server speaks MCP over stdio, so you normally let your client start it rather than running it yourself.

## Configure

All configuration comes from the **process environment**. `.env.example` documents the names but is not loaded automatically. Never put credentials in tool arguments.

| Variable | Meaning / default |
| --- | --- |
| `AUTHEO_PROFILE` | `dev` points DevHub at the hosted `https://couchflare.com/cloud` and serves apps from `couchflare.app`; default `local` |
| `AUTHEO_APPS_DOMAIN` | Domain deployed apps are served from (`https://<project>.<domain>`); `couchflare.app` on the dev profile |
| `AUTHEO_DEVHUB_URL` | Private Hive admin origin; default `http://127.0.0.1:8786` |
| `AUTHEO_HIVE_JWT` / `AUTHEO_HIVE_API_KEY` | DevHub bearer identity; the JWT wins if both are set |
| `AUTHEO_HIVE_TEAM` | DevHub team; default `personal`; never forwarded to the Marketplace |
| `AUTHEO_DEVHUB_PROJECTS` | Comma-separated project names for discovery when the hosted API refuses to list deployments for an API key |
| `AUTHEO_ENABLE_WRITES` | Set to `1` to register the ten DevHub change tools; off by default |
| `AUTHEO_MARKETPLACE_API_URL` | Marketplace application origin; unset by default |
| `AUTHEO_MARKETPLACE_BEARER_TOKEN` | A valid Clerk Marketplace session for buyer/provider reads (expires; refresh through the deployment's sign-in flow) |
| `AUTHEO_MARKETPLACE_URL` | Private DevHub bridge origin (not the public Marketplace) |
| `AUTHEO_MARKETPLACE_HMAC_KEY_ID` / `AUTHEO_MARKETPLACE_HMAC_SECRET` | Private bridge signing credentials |
| `AUTHEO_MARKETPLACE_CA_FILE`, `AUTHEO_MARKETPLACE_CERT_FILE` / `AUTHEO_MARKETPLACE_KEY_FILE` | Private gateway CA and client certificate (set cert and key together) |
| `AUTHEO_RPC_URL` | CometBFT RPC; default `http://127.0.0.1:26657` |
| `AUTHEO_REST_URL` | Cosmos REST base; default `http://127.0.0.1:1317` |
| `AUTHEO_PRICE_FEED_URL` | Optional JSON feed `{price_usd, status: "live"}` |
| `AUTHEO_REQUEST_TIMEOUT` | Seconds per HTTP request; default 30 |
| `AUTHEO_NETWORK` | Display label only; default `autheo-mainnet` |

Endpoints without a public URL in this documentation (DevHub admin, private bridge) are operator-provided. See [Networks](../reference/networks.md) for published chain endpoints and [Status](../reference/status.md) for what is verified.

## Connect a client

Use the absolute path of the virtual environment's `autheo-mcp` executable and pass configuration in `env`.

### Claude Desktop

Add to `claude_desktop_config.json` (Settings → Developer → Edit Config):

```json
{
  "mcpServers": {
    "autheo": {
      "command": "/path/to/autheo-MCP/.venv/bin/autheo-mcp",
      "env": {
        "AUTHEO_RPC_URL": "https://your-rpc.example",
        "AUTHEO_MARKETPLACE_API_URL": "https://your-marketplace.example"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add autheo --env AUTHEO_RPC_URL=https://your-rpc.example -- /path/to/autheo-MCP/.venv/bin/autheo-mcp
```

### OpenClaw and other stdio hosts

Register a stdio MCP server whose command is the same `autheo-mcp` path and whose environment carries the variables above. In OpenClaw this goes in the MCP servers section of the Gateway configuration.

## First tools to try

1. `autheo_get_integration_guide` and `autheo_get_server_info`: local setup and capability map, no network.
2. `autheo_marketplace_list_listings`: commercial supply with optional type/region filters.
3. `autheo_marketplace_get_listing` and `autheo_marketplace_estimate_listing`: detail and local arithmetic.
4. `autheo_devhub_list_deployments`, `autheo_devhub_get_build_logs`, `autheo_devhub_status` (with a `health` view): infrastructure inspection.
5. With writes enabled: `autheo_devhub_deploy_git` (preview first), then `autheo_devhub_wait_for_build`.

Resources: `autheo://network`, `autheo://marketplace`, `autheo://capabilities`, `autheo://integrations` (and `autheo://agent-trust` with the trust extra).

## Verify your install

```bash
python -m pytest tests -q
python review/smoke_upgrade.py   # calls all tools against localhost fixtures over real stdio
```

## Licensing

The MCP package is MIT. Upstream repositories it was built against keep their own terms; DevHub's `LICENSE.md` is restrictive and is not MIT.
