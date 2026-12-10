# Go-to-market roadmap and status

Use this page to see what is live, what is source-backed and what is still planned for each box in the [platform map](./index.md). It follows the go-to-market order (1 DevHub, 2 app ecosystem, 3 compute/storage marketplace). It records **evidence**, not promises: "planned" means nobody has shown it working yet, not that it will never ship. Last updated **2026-12-10**; rows that were not re-checked carry their probe date.

## Scorecard

| Box | Live (probed) | Source-backed | Planned / gaps |
| --- | --- | --- | --- |
| **1 · DevHub IDE toolkit** | dev.autheo.com dashboard (sign-in) and API at `https://dev.autheo.com/cloud`; API deploys built and became "ready" (2026-12-10). Public site, docs and pricing checked 2026-10-12 | Deploys, previews, rollback, domains, data, logs, CLI, local node | Testing, moving to full live: two instances (testnet, mainnet) in December 2026. Remaining `shadw` identifiers in the CLI and package names |
| **1 · Full-stack SDKs** | REST API | Vercel-compatible TS client, agent-trust Python/JS, MCP server | First-party typed Autheo SDKs (TS, Python, Rust) under one auth model |
| **1 · Workflow / DAG tool** | `/workflows` (sign-in) | Durable runs, graph manifest, replay/cancel/wakeup, console | Visual DAG editor; agent-authored workflows |
| **1 · Agentic OS** | MCP server live (62 tools: 52 read-only, 10 opt-in write) | JARVIS stack catalog, agent trust, GPU inference | Joined agent path: plan → policy → MCP → DevHub → receipt |
| **Layer 0 mesh** | Running: 3 nodes in 2 regions on DevHub's Constellation page (more being added) | iroh QUIC network, Fluid compute, microVM cells, GuardianDB replication, leases, browser nodes | Open multi-provider mesh (outside providers sell capacity through the Marketplace); public provider onboarding; zkauth wiring |
| **2 · App ecosystem** | None | Immutable releases with capabilities/revocation; game presets; templates | Public storefront, publisher payouts, review policy |
| **3 · Compute/storage marketplace** | Coming soon. `marketplace.autheo.dev` did not resolve on 2026-10-12 | Listings link-out, placement policy v1, private HMAC routes, browser and self-hosted nodes | Capacity holds, allocation callbacks, usage ingestion, public host |
| **Developer usage** | Pricing in THEO (2026-10-12) | Rate card metering, ledger, THEO wallet checkout | Metered marketplace usage streams |
| **THEO** | Display price feed `/api/market-reference/theo` (2026-10-12) | Fee-split settlement V2 verification | Mainnet settlement profile |
| **L1 testnet** | Testnet chain ID 21270: RPC `https://rpc.testnet.autheo.com` answered on 2026-12-10 (block 1,492,495); faucet and explorers answered 200 | Settlement profile `autheo-testnet-v1` | Testnet-to-DevHub connection (December 2026); published testnet token/contract addresses |
| **L1 mainnet** | Not probed | Published config `autheo_2127-1` (EVM chain ID 2127) | Mainnet relaunch in December 2026; settlement on mainnet |

## What would move each box to "live"

- **DevHub:** a public walkthrough (sign-up → deploy → custom domain) recorded against dev.autheo.com, and the CLI published under the Autheo name.
- **App ecosystem:** one published release that a second account deploys and pays for in THEO on testnet.
- **Marketplace:** one provider listing, one buyer order, a placement-pinned deployment and a verified `Settlement` event on testnet, all on public hosts.
- **Mainnet:** an approved settlement profile, published contract addresses and an audit reference.

When one of these happens, update this page, the [live status](../reference/live-status.md) page and the [changelog](../reference/changelog.md) in the same commit.
