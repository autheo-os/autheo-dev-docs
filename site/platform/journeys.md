# Developer journeys

Pick the journey that matches your role and see where each path stands. There are five, each mapped to the [platform map](./index.md). Every step is labelled **live**, **source-backed**, **design**, **planned** or **coming soon**, so you can see where the path currently ends. Status is as of 2026-12-10 unless a row gives another date.

## 1. App developer: build → run → pay

| Step | Do | Status |
| --- | --- | --- |
| Sign up | Create an account at [dev.autheo.com](https://dev.autheo.com/sign-up) | Live |
| Deploy | Import a Git repo, get a preview URL per push, promote to production | Live ([DevHub](../devhub/index.md)). A deploy built and became "ready" on 2026-12-10 |
| Automate | Use the [REST API](../devhub/api.md) (base `https://dev.autheo.com/cloud`), the CLI or the Vercel-compatible SDK | API live; CLI/SDK source-backed |
| Add workflows | Define durable workflows and watch runs at `/workflows` | Source-backed ([Workflow/DAG](./build.md#_3-workflow-dag-tool)) |
| Pay | Pick a plan in THEO and pay from your wallet | Pricing live (2026-10-12); checkout source-backed ([usage](./developer-usage.md)) |

## 2. Agent builder: agentic OS

| Step | Do | Status |
| --- | --- | --- |
| Connect tools | Install the [Autheo MCP server](../mcp/index.md) in your MCP client | Live (62 tools: 52 read-only, 10 opt-in write) |
| Give the agent an identity | Create a did:key identity and a scoped mandate ([agent trust](../concepts/agent-trust.md)) | Source-backed |
| Run models | Serve a model from DevHub's GPU inference pool | Source-backed |
| Act with receipts | Policy check → tool call → signed receipt | Planned as one path ([AOS](../concepts/aos-stack.md)) |

## 3. Compute or storage provider

| Step | Do | Status |
| --- | --- | --- |
| Prepare | Read [provider preparation](../guides/provider-design.md) | Guide |
| Join the mesh | Run a self-hosted node, or donate a browser node at `/run-node` | Source-backed (the mesh runs today; opening it to outside providers is planned); `/run-node` is behind sign-in |
| List capacity | Publish a compute or storage listing in the Marketplace | Coming soon. Public Marketplace host did not resolve on 2026-10-12 |
| Get paid | THEO settlement through the fee-split contract on testnet | Source-backed ([THEO economy](./theo-economy.md)) |

## 4. App publisher

| Step | Do | Status |
| --- | --- | --- |
| Cut a release | Create an immutable Marketplace release of a project | Source-backed ([app ecosystem](./app-ecosystem.md)) |
| Package it | Start from a template or game preset | Source-backed |
| Publish and earn | List in the app ecosystem | Planned |

## 5. Chain integrator or validator

| Step | Do | Status |
| --- | --- | --- |
| Connect to testnet | Chain ID 21270 at `rpc.testnet.autheo.com` | Live: answered on 2026-12-10; mainnet relaunch in December 2026 ([L1 networks](./l1-networks.md)) |
| Use chain APIs | Cosmos and EVM API families | Source-backed ([API reference](../reference/api.md)) |
| Run a node | Follow [node preparation](../guides/node-operator.md) with an approved release | Guide |
