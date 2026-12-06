# What is live (dated probes)

This page records what anonymous HTTP requests returned on **2026-10-12 (about 18:20 America/Denver)**. It is a snapshot, not a monitoring service. For which capabilities are backed by source code, see the [status matrix](./status.md).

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
| `https://api.autheo.dev` | No connection (does not resolve), although the live getting-started page names it |
| `https://autheo.dev` | No connection, although page metadata names it as the organisation URL |

## Autheo L1 testnet (probed about 18:45)

| Endpoint | Result |
| --- | --- |
| `https://testnet-rpc1.autheo.com` `eth_chainId` | `0x311` (chain 785) |
| `https://testnet-rpc1.autheo.com` `eth_blockNumber` | `0x997810` (block 10,057,744) |
| `https://testnet-explorer.autheo.com` | 200 |
| `https://marketplace.autheo.dev` | No connection (the production Marketplace URL DevHub defaults to) |

See [L1 testnet and mainnet](../platform/l1-networks.md).

## Related sites

| Site | Result |
| --- | --- |
| [autheo.com](https://www.autheo.com) | 308 → www.autheo.com |
| [autheo-stack.shadw.app](https://autheo-stack.shadw.app) | 200: architecture narrative |
| [autheo-mcp-site.shadw.app](https://autheo-mcp-site.shadw.app) | MCP site, rebuilt 2026-12-05 as a static Next.js export listing 62 tools; the 2026-10-12 check of its earlier Vercel address returned 200 and showed v0.2 (39 tools) |
| [This documentation](https://autheo-dev-docs.shadw.app/) | Static Next.js export; the 2026-10-12 check of its earlier GitHub Pages address returned 200 |

## Not checked

Mainnet RPC/REST endpoints, validator liveness and anything behind sign-in were not tested. The [Autheo MCP](../mcp/index.md) chain and Marketplace tools were verified against local fixtures only; the DevHub tools were also exercised against the hosted DevHub on 2026-12-05.
