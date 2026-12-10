# Architecture and execution boundaries

This page splits Autheo into five planes and says which one owns which job. You get a way to decide where a feature, a failure or a claim belongs.

## Implemented chain: source-backed

The public application is an EVM-capable Cosmos SDK chain. (EVM is the Ethereum Virtual Machine, which runs smart contracts.) The facts below come from source code at the reviewed revision. They do not describe the binary running on any endpoint.

- The [application wiring](https://github.com/autheo-blockchain/autheo-chain-core/blob/976ec4328d342a07e6ef7eb9ecaec222c55f29e1/app/app.go) includes Ethermint EVM and fee-market modules.
- The [dependency manifest](https://github.com/autheo-blockchain/autheo-chain-core/blob/976ec4328d342a07e6ef7eb9ecaec222c55f29e1/go.mod) declares Cosmos SDK v0.53.4 and CometBFT v0.38.17.

Older descriptions say the chain is not EVM-compatible. Do not use them as an integration guide.

Containers and mesh workloads are not smart-contract execution. EVM execution is part of the chain application. Off-chain workloads have their own runtime and trust boundary.

## Separate the planes

| Plane | Responsibility | Documentation status |
| --- | --- | --- |
| Chain | Ordered state, transaction execution, application modules | Public implementation sources inspected |
| Connectivity | Peer identity, discovery, transport, routing | Ecosystem design context; AUTHEO runtime not verified |
| Compute | Scheduling and executing general workloads | L0 mesh is running (3 nodes, growing); the open multi-provider mesh is planned |
| Commercial services | Capacity offers, metering, agreements, settlement integration | Do not assume a released marketplace contract |
| Developer and agent tools | Application lifecycle and delegated operations | Product-specific release evidence required |

## What this boundary prevents

Keeping the planes apart prevents three common mistakes:

- A successful chain transaction does not prove an off-chain workload ran correctly.
- A transport connection does not authorize a workload.
- A configuration file labelled mainnet does not prove the network is healthy.

Every security or accounting claim should name the component, the version and the evidence.

Continue with [ecosystem concepts](./ecosystem.md), [API families](../reference/api.md), or [the status matrix](../reference/status.md).
