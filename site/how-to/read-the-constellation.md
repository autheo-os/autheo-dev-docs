# Read the Constellation mesh

**Constellation** shows the nodes your team's DevHub runs on and how they connect. Nodes form a peer-to-peer mesh over iroh QUIC, and gateways reach instances by endpoint id, so instances need no public IP; NAT traversal and relay fallback are handled for you.

**You need:** a signed-in dashboard.

## Open it

Choose **Constellation** in the top navigation.

![Constellation: three nodes in two regions meshed over iroh QUIC, with the transport and state store summarised above the map.](../assets/devhub-constellation.png)

## What the page shows

| Item | Meaning |
| --- | --- |
| **Nodes** | How many nodes are part of the mesh for your team. |
| **Regions** | How many regions those nodes are in. |
| **Transport** | The mesh transport (iroh QUIC) and its protection. The page states that the transport is classical TLS/QUIC and that post-quantum protection is not yet enabled. |
| **State store** | How state is kept. `replicated` means it is copied between nodes. |
| **P2P Mesh** | A map of every node and the links between them. The legend marks normal nodes, GPU nodes, unhealthy nodes, browser nodes (named `bn-*`) and shard holders. |

Each node runs a gateway and a Fluid compute pool, fully meshed, so a gateway on one node can serve an instance on any other.

## Check it worked

- The node count matches the machines you expect, and none is marked unhealthy.
- Every node has a link to every other node.
- A node that is missing or unhealthy: open **Observability** for its logs and metrics, or see [Troubleshooting](../troubleshooting/index.md).

## From the CLI

`shadw observability` shows the same nodes, regions and metrics in the terminal. The [MCP server](../mcp/index.md) exposes cluster and mesh status as read tools, which suits an agent that watches the mesh.

To run your own node, see the [node operator guide](../guides/node-operator.md).
