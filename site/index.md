# AUTHEO documentation

AUTHEO is a settlement chain plus a developer cloud, with designs for peer connectivity, distributed compute, a capacity marketplace and agent-assisted operations. These docs explain each part, how the parts exchange intent and evidence, and which claims have implementation support.

::: warning Publication candidate
Chain, network and source pages were reviewed on **9 October 2026**. DevHub pages were checked against the live service on **10 December 2026**. Source-backed does not mean deployment-tested. This site does not certify network availability, launch status, security guarantees or regulatory approval.
:::

## Deploy something first

The fastest way to see Autheo work is DevHub at [dev.autheo.com](https://dev.autheo.com) (backup address: [couchflare.com](https://couchflare.com)). Sign in, point it at a Git repository and get a live address.

1. [Create an API key](./how-to/create-an-api-key.md), or skip this and use the dashboard.
2. [Deploy a project](./how-to/deploy-a-project.md).
3. [Connect a custom domain](./how-to/connect-a-custom-domain.md) when you want your own address.

[Build with DevHub](./platform/build.md) shows each step with screenshots.

## Start with the platform map

Autheo is a layered platform. The **Autheo L1** chain sits underneath, the **Layer 0 mesh** runs workloads, and DevHub deploys to it ([The Autheo stack](./platform/stack.md), [Layer 0 mesh](./platform/l0-mesh.md)). It has three surfaces priced and settled in THEO: **(1) DevHub**, the Autheo Labs IDE toolkit with full-stack SDKs, a workflow/DAG engine and the agentic OS; **(2) the Autheo app ecosystem**; and **(3) the compute and storage marketplace**. The [platform map](./platform/index.md) explains how they connect, the [developer journeys](./platform/journeys.md) give a path per role, and the [roadmap](./platform/roadmap.md) records what is live, source-backed or planned as of 12 October 2026.

| Surface | Read |
| --- | --- |
| 1 · Build | [Build with DevHub](./platform/build.md), [How-to guides](./how-to/index.md), [DevHub overview](./devhub/index.md), [API and CLI](./devhub/api.md), [MCP server](./mcp/index.md) |
| 2 · Ship | [App ecosystem](./platform/app-ecosystem.md) |
| 3 · Run | [Compute and storage marketplace](./platform/compute-marketplace.md), [Developer usage](./platform/developer-usage.md) |
| Settle | [THEO economy](./platform/theo-economy.md), [L1 testnet and mainnet](./platform/l1-networks.md) |

## Choose your path

- **Want to deploy a site?** [Build with DevHub](./platform/build.md), then the [how-to guides](./how-to/index.md).
- **New to AUTHEO?** Start with [the orientation](./getting-started/index.md) and [architecture](./concepts/architecture.md).
- **Application developer?** Read [integration preparation](./guides/integration.md), then the [source-backed API reference](./reference/api.md).
- **Node operator?** Follow [node preparation](./guides/node-operator.md) and [network reference](./reference/networks.md).
- **Looking for mesh, DevHub, or marketplace instructions?** Read the [ecosystem map](./concepts/ecosystem.md), then [Mesh](./components/mesh.md), [DevHub](./components/devhub.md), [Marketplace](./components/marketplace.md) or [Freddie](./components/freddie.md). The Marketplace is coming soon and Freddie is design; neither is interchangeable with the implemented chain.
- **Maintaining these docs?** Use [contribution rules](./contributing/index.md) and [standalone deployment](./deployment/index.md).

## Understand the whole workflow

Start with [who does what](./concepts/ecosystem.md), follow [control, data and accounting flows](./concepts/data-flows.md), then prepare an [application brief](./guides/application-lifecycle.md) or [provider review](./guides/provider-design.md). Intended capabilities are explained without presenting planning examples as shipped commands.

## What is verified here?

The public chain repository contains Cosmos SDK, CometBFT and Ethermint/EVM application code. The official network repository publishes a mainnet configuration. [Evidence and limits](./reference/sources.md) name the exact revisions. The 9 October review ran no live transaction, validator operation or RPC test. Later dated probes, including the 10 December 2026 results, are on [What is live](./reference/live-status.md).

Use the [status matrix](./reference/status.md) whenever a capability claim affects your implementation.
