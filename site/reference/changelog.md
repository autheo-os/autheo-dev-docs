# Documentation changelog

Changes to this documentation site. Product release notes live in each product repository.

## 2026-12-22

- **Mainnet date moved.** The owner moved the mainnet relaunch from December 2026 to January 2027. DevHub's testnet and mainnet instances connect to the chain then.
- **DevHub is live.** Its status changes from "Testing, moving to full live" to "Live", by the owner's statement.

## 2026-12-10

- **Clarity pass and status update, all pages.** Plain-language rewrite of every guide and concept page; status wording now follows the owner statement of 4 December 2026 and the checks of 10 December 2026 (DevHub deploys, apps at `<project>.couchflare.app`, MCP 62 tools, Marketplace coming soon). `api.autheo.dev` is documented as not resolving. Open questions are listed in the planning repository's reconciliation record.
- **Owner decisions applied (10 December 2026).** The testnet is chain ID 21270 (`autheo_21270-1`, `rpc.testnet.autheo.com`, forked from mainnet); the retired 785 testnet is history only. Apps are served at `<project>.couchflare.app`. DevHub's main address is dev.autheo.com with couchflare.com as backup, and its status is "Testing, moving to full live". OpenEdge GitOps is in use today. The Layer 0 mesh is running; only the multi-provider marketplace mesh is planned, and Freddie stays design.
- **New: [How-to guides](../how-to/index.md).** Task guides with DevHub dashboard screenshots: create an API key, deploy a project, connect a custom domain and read the Constellation mesh.

## 2026-10-12 (layered stack)

- **Restructured around the layered stack:** the Autheo L1 underlies everything; the marketplace sells Layer 0 capacity; DevHub deploys to the L0 mesh; the app ecosystem sits on top. New diagram, new pages [The Autheo stack](../platform/stack.md) (layers plus one deployment from push to settlement) and [Layer 0 mesh](../platform/l0-mesh.md) (network, compute, data, identity fabrics from L0_devhub_deploy `29abc9f`).

## 2026-10-12 (platform map)

- **New: Platform section** organised around the go-to-market vision: [platform map](../platform/index.md) with diagram, [Build with DevHub](../platform/build.md) (IDE toolkit, full-stack SDKs, workflow/DAG engine, agentic OS), [compute and storage marketplace](../platform/compute-marketplace.md), [developer usage and billing](../platform/developer-usage.md), [app ecosystem](../platform/app-ecosystem.md), [THEO economy](../platform/theo-economy.md), [L1 testnet and mainnet](../platform/l1-networks.md), [developer journeys](../platform/journeys.md) and a [roadmap scorecard](../platform/roadmap.md). Evidence: L0_devhub_deploy `29abc9f`, dev.autheo.com and testnet RPC probes.
- **Live probe:** Autheo testnet RPC answered `eth_chainId` = `0x311` (785) at block 10,057,744; explorer HTTP 200.
- **Navigation** regrouped by surface: Build, Run, Ship, Settle. Home, getting started and glossary link into the platform section.

## 2026-10-12

- **Naming:** DevHub pages use Autheo DevHub / dev.autheo.com throughout and cite autheo-os/L0_devhub_deploy (now synced to `29abc9f`).
- **Updated 6 December 2026: MCP server.** 62 tools: database tools for DevHub (list, get, health, create, delete and rotate credentials for Postgres, Redis and the other kinds), a deployment listing that works with API keys, and a redeploy that no longer needs a build id for projects deployed through the MCP. Secrets are never returned.
- **Updated 5 December 2026: MCP server.** 56 tools: new DevHub read tools (logs, domains, functions, wait for build, health view, project name check) and seven opt-in write tools, with a dev profile for the hosted DevHub. See the [tool reference](../mcp/tools.md).
- **New: MCP server section.** Install, configuration and client setup for [Autheo MCP](../mcp/index.md), plus a [tool reference](../mcp/tools.md) generated from autheo-MCP `6634165` (44 tools, 5 resources).
- **New: DevHub (Layer 0) section.** [Overview](../devhub/index.md) with dated live-status probes of dev.autheo.com, authentication, CLI and API deploy flow, and an [API and CLI reference](../devhub/api.md) generated from L0_devhub_deploy `29abc9f` (34 endpoints, 14 `shadw` commands).
- **New concept pages:** [Identity and agent trust](../concepts/agent-trust.md) (DIDs, delegation chains, receipts, local trust service) and [The Autheo agent operating stack](../concepts/aos-stack.md).
- **New:** [FAQ](./faq.md) and this changelog.
- **Build:** page counts come from `publication.json`; `provenance.json` records sources for added pages; CI verifies the build, internal links, provenance, and that both generated references match their data.

## 2026-10-09

- Initial 23-page review published as plain HTML with local search.
