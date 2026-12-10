# Go-to-market roadmap and status

Use this page to see what is live, what is source-backed and what is still planned for each box in the [platform map](./index.md). It follows the go-to-market order (1 DevHub, 2 app ecosystem, 3 compute/storage marketplace). It records **evidence**, not promises: "planned" means nobody has shown it working yet, not that it will never ship. Last updated **2026-12-10**; rows that were not re-checked carry their probe date.

## Scorecard

| Box | Live (probed) | Source-backed | Planned / gaps |
| --- | --- | --- | --- |
| **1 · DevHub IDE toolkit** | dev.autheo.com dashboard (sign-in) and API at `https://dev.autheo.com/cloud`; API deploys built and became "ready" (2026-12-10). Public site, docs and pricing checked 2026-10-12 | Deploys, previews, rollback, domains, data, logs, CLI, local node | DevHub is going live as two instances (testnet, mainnet). Remaining `shadw` identifiers in the CLI and package names; isolated build executor on the node (error `BUILD_ISOLATION_UNAVAILABLE` until then); `https://<project>.apps.autheo.com` certificate fix |
| **1 · Full-stack SDKs** | REST API | Vercel-compatible TS client, agent-trust Python/JS, MCP server | First-party typed Autheo SDKs (TS, Python, Rust) under one auth model |
| **1 · Workflow / DAG tool** | `/workflows` (sign-in) | Durable runs, graph manifest, replay/cancel/wakeup, console | Visual DAG editor; agent-authored workflows |
| **1 · Agentic OS** | MCP server live (62 tools: 52 read-only, 10 opt-in write) | JARVIS stack catalog, agent trust, GPU inference | Joined agent path: plan → policy → MCP → DevHub → receipt |
| **Layer 0 mesh** | Not shipped (design) | iroh QUIC network, Fluid compute, microVM cells, GuardianDB replication, leases, browser nodes | Public provider onboarding; published node/region map; zkauth wiring |
| **2 · App ecosystem** | None | Immutable releases with capabilities/revocation; game presets; templates | Public storefront, publisher payouts, review policy |
| **3 · Compute/storage marketplace** | Coming soon. `marketplace.autheo.dev` did not resolve on 2026-10-12 | Listings link-out, placement policy v1, private HMAC routes, browser and self-hosted nodes | Capacity holds, allocation callbacks, usage ingestion, public host |
| **Developer usage** | Pricing in THEO (2026-10-12) | Rate card metering, ledger, THEO wallet checkout | Metered marketplace usage streams |
| **THEO** | Display price feed `/api/market-reference/theo` (2026-10-12) | Fee-split settlement V2 verification | Mainnet settlement profile |
| **L1 testnet** | RPC (chain 785) and explorer answered on 2026-10-12. RPC gave an empty reply on 2026-12-10; the chain goes live again in December 2026 | Settlement profile `autheo-testnet-v1` | Testnet-to-DevHub connection (December 2026); published testnet token/contract addresses; faucet docs |
| **L1 mainnet** | Not probed | Published config `autheo_2127-1` | Verified public RPC/EVM chain ID; settlement on mainnet |

## What would move each box to "live"

- **DevHub:** a public walkthrough (sign-up → deploy → custom domain) recorded against dev.autheo.com, and the CLI published under the Autheo name.
- **App ecosystem:** one published release that a second account deploys and pays for in THEO on testnet.
- **Marketplace:** one provider listing, one buyer order, a placement-pinned deployment and a verified `Settlement` event on testnet, all on public hosts.
- **Mainnet:** an approved settlement profile, published contract addresses and an audit reference.

When one of these happens, update this page, the [live status](../reference/live-status.md) page and the [changelog](../reference/changelog.md) in the same commit.
