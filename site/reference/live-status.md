# What is live (dated probes)

This page records what requests returned on two dates: **10 December 2026** (with an API key) and **2026-10-12 (about 18:20 America/Denver, anonymous)**. It is a snapshot, not a monitoring service. For which capabilities are backed by source code, see the [status matrix](./status.md).

## Checked 10 December 2026

| What | Result | Meaning |
| --- | --- | --- |
| `https://dev.autheo.com` | Sign-in page (wallets, GitHub, Google, email) | The dashboard is up |
| `https://dev.autheo.com/cloud` with an API key: whoami, projects, `POST /v1/git/deploy`, builds | All worked; a deploy reached `ready` | This is the API base to use |
| `https://couchflare.com/cloud/healthz` | 200 | Same DevHub, on its backup address |
| `https://<project>.couchflare.app` | 200, valid certificate | This is where a deployed app answers |
| `https://<project>.couchflare.com` | The DevHub dashboard page for any name | Not an app address |
| `https://api.autheo.dev` | Did not resolve | Not a live host |
| `https://api.shadw.cloud/healthz` | 200 | Also answers as an API host |
| `https://rpc.testnet.autheo.com` `eth_chainId` | `0x5316` (chain 21270) | The testnet RPC answers |
| `https://rpc.testnet.autheo.com` `eth_blockNumber` | `0x16c60f` (block 1,492,495) | The testnet is producing blocks |
| `https://faucet.testnet.autheo.com` | 200 | Testnet faucet is up |
| `https://evm-explorer.testnet.autheo.com` | 200 | EVM explorer is up |
| `https://cosmos.testnet.autheo.com` | 200 | Cosmos explorer is up |

Deploy works: a project deployed through `POST /v1/git/deploy` reached `ready` and its app answered at `https://<project>.couchflare.app`. The owner states (22 December 2026) that DevHub is live; its testnet and mainnet instances connect to the chain in January 2027. The owner states (4 December 2026) that the Marketplace is coming soon and the MCP server is live. These are statements, not probes.

## Checked 12 October 2026 (anonymous)

## dev.autheo.com (Autheo DevHub)

| URL | Result | Meaning |
| --- | --- | --- |
| `/`, `/docs`, `/docs/getting-started`, `/docs/api-reference` | 200 | Public site and docs are served |
| `/pricing`, `/status`, `/blog` | 200 | Public pages are served |
| `/llms.txt` | 200 | Served |
| `/api/market-reference/theo` | 200, JSON | THEO display price feed (see [THEO](../concepts/theo.md)) |
| `/projects`, `/deployments`, `/run-node` | 307 → `/sign-in` | Dashboard; needs an account |
| `/marketplace` | 307 → `/integrations` | Marketplace entry point moved under integrations |

## API hosts

| Host | Result |
| --- | --- |
| `https://api.shadw.cloud/healthz` | 200 (`ok`): the DevHub API host the dashboard's API reference currently uses |
| `https://api.autheo.dev` | No connection (does not resolve), although an older getting-started page named it. Still did not resolve on 10 December 2026; use `https://dev.autheo.com/cloud` |
| `https://autheo.dev` | No connection, although page metadata names it as the organisation URL |

## Legacy Autheo L1 testnet (probed about 18:45 on 2026-10-12)

| Endpoint | Result |
| --- | --- |
| `https://testnet-rpc1.autheo.com` `eth_chainId` | `0x311` (chain 785) |
| `https://testnet-rpc1.autheo.com` `eth_blockNumber` | `0x997810` (block 10,057,744) |
| `https://testnet-explorer.autheo.com` | 200 |
| `https://marketplace.autheo.dev` | No connection (the production Marketplace URL DevHub defaults to) |

This is legacy history: the old chain 785 testnet was retired. The current testnet is chain 21270 (see the 10 December table above). See [Networks](./networks.md#testnet) and [L1 testnet and mainnet](../platform/l1-networks.md).

## Related sites

| Site | Result |
| --- | --- |
| [autheo.com](https://www.autheo.com) | 308 → www.autheo.com |
| [autheo-stack.shadw.app](https://autheo-stack.shadw.app) | 200: architecture narrative |
| [autheo-mcp-site.shadw.app](https://autheo-mcp-site.shadw.app) | MCP site, rebuilt 2026-12-05 as a static Next.js export listing 62 tools; the 2026-10-12 check of its earlier Vercel address returned 200 and showed v0.2 (39 tools) |
| [This documentation](https://autheo-dev-docs.shadw.app/) | Static Next.js export; the 2026-10-12 check of its earlier GitHub Pages address returned 200 |

## Not checked

Mainnet RPC and REST endpoints and validator liveness were not tested. The Marketplace URL was not rechecked on 10 December. The [Autheo MCP](../mcp/index.md) chain and Marketplace tools were verified against local fixtures only; the DevHub tools were also exercised against the hosted DevHub on 2026-12-05.
