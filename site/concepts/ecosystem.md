# The AUTHEO ecosystem

This page introduces the parts of AUTHEO and what each one does. You get a map of the components, who uses them, and how one workload moves through them.

The design connects application development, independently supplied compute, commercial coordination and a settlement chain. The intended experience has four steps: describe a workload once, choose acceptable capacity and terms, run it on the mesh (the network of provider machines), and watch both execution and accounting without confusing the two.

**Status:** DevHub is testing, moving to full live (two instances, testnet and mainnet, in December 2026), and already deploys projects and databases. OpenEdge GitOps runs the live deployments. The Layer 0 mesh is running (3 nodes in 2 regions, growing). The Marketplace is coming soon, along with the open multi-provider mesh. The Autheo MCP server is live. The chain gets a mainnet relaunch in December 2026. The connectivity layer design and Freddie are design. See [capability status](../reference/status.md).

## Components and their jobs

| Component | Intended responsibility | Does not replace |
| --- | --- | --- |
| Connectivity | Identify peers, discover addresses, establish sessions, repair routes | Workload authorization or proof of trustworthy execution |
| [L0 Mesh](../components/mesh.md) | Admit and execute workloads on provider nodes; report health and results | Chain consensus or commercial agreement policy |
| [Marketplace](../components/marketplace.md) | Describe offers, match demand, coordinate usage evidence and settlement | The execution runtime or the buyer's signing decision |
| [DevHub and OpenEdge](../components/devhub.md) | Turn source and deployment intent into observable project/build/deployment workflows | Provider capacity, marketplace rules or a transaction ledger |
| [Freddie](../components/freddie.md) | Carry out delegated, persistent operational workflows | User authorization, spending limits or settlement verification |
| [AUTHEO Chain / L1](./architecture.md) | Execute chain transactions and maintain ordered application state | General-purpose hosting and workload correctness |

Four terms have fixed meanings here:

- **AUTHEO** means the whole ecosystem.
- **Connectivity layer** means the peer-network substrate. Do not use "AUTHEO" alone for it.
- **L0** (Layer 0) is the name of the compute layer in this design. It does not mean application traffic is blockchain traffic.
- **Agentic OS** groups the developer interfaces and Freddie. It is not a separate kernel or consensus network.

## Who uses what?

- **Application developers** use DevHub to express builds, resources, environments and deployments. Start with the [application lifecycle](../guides/application-lifecycle.md).
- **Compute buyers** compare raw resources or packaged services and acceptance terms. Start with [Marketplace](../components/marketplace.md).
- **Providers** advertise eligible capacity, run workloads and produce accountable usage records. Start with [provider preparation](../guides/provider-design.md).
- **Chain integrators and validators** use versioned chain interfaces and network configuration, not a mesh installation recipe. Start with [integration](../guides/integration.md) or [node preparation](../guides/node-operator.md).
- **Security reviewers** examine permissions, provider trust, runtime isolation and signing independently. Start with [security boundaries](./security.md).

## One workload, three different flows

1. **Intent and control:** source revision → GitOps synchronization (keeping deployment config in step with a Git repository) → DevHub deployment intent → Marketplace admission and placement → node admission.
2. **Execution and data:** artifact/input transfer → isolated runtime → service traffic or result → logs and completion evidence.
3. **Agreement and accounting:** buyer-approved terms → supported chain agreement mechanism → attributable usage/completion evidence → settlement outcome → reconciliation.

These are logical design relationships, not a released API sequence. In the design, logs and large artifacts stay off-chain, and durable settlement facts may be recorded on-chain.

Keep three outcomes apart. A successful build is not a running workload. A running workload is not proof of settled payment. [Data flows](./data-flows.md) details the handoffs.

## What the design makes possible

The planning covers container services, functions, batch work, builds, AI/GPU jobs, edge APIs, storage and packaged services such as game-server hosting. It also describes developer services that combine application support with infrastructure. These are intended workload classes. They are not a tested support matrix, a catalogue, a pricing promise or a service-level agreement.

For a specific use case:

1. State the runtime, data sensitivity, recovery requirements, region and budget.
2. Find which released component can satisfy each requirement.
3. Rely on release evidence, not on the design.
