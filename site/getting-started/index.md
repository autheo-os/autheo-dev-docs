# Getting started

::: warning New here?
Read the [platform map](../platform/index.md) first. It shows the three Autheo surfaces (DevHub, app ecosystem, compute/storage marketplace), the THEO economy and the L1 testnet and mainnet, and links each to its section. The [developer journeys](../platform/journeys.md) give a step-by-step path for app developers, agent builders, providers, publishers and chain integrators.
:::

## 1. Identify your task

Chain integration, infrastructure operation and proposed ecosystem services each need different instructions. Start with the [architecture boundaries](../concepts/architecture.md). Do not copy an unversioned command from a planning document.

## 2. Choose a verified environment

Record the network name, exact chain identifier, trusted configuration revision, endpoint operator, software release and the date you checked. The [network reference](../reference/networks.md) lists published configuration. It is not a list of tested public endpoints.

Mainnet uses EVM chain ID 2127 (Cosmos `autheo_2127-1`). The testnet uses EVM chain ID 21270 (Cosmos `autheo_21270-1`). Do not send funds to test a guessed environment.

## 3. Choose your next guide

| Goal | Next step | Required input |
| --- | --- | --- |
| **Put a site on the internet** | [Build with DevHub](../platform/build.md): sign in, deploy a Git repository, get an address | A GitHub repository and an account at dev.autheo.com |
| Query or integrate with the chain | [Integration preparation](../guides/integration.md) | Operator-approved endpoint and API family |
| Run a full node or validator | [Node preparation](../guides/node-operator.md) | Approved release and network configuration |
| Test THEO payments or contracts | [L1 testnet and mainnet](../platform/l1-networks.md) | A wallet configured for the testnet: chain ID 21270, RPC `https://rpc.testnet.autheo.com`, faucet `https://faucet.testnet.autheo.com`. See [Networks](../reference/networks.md#testnet) |
| Understand L0, DevHub, Marketplace, Freddie | [Ecosystem concepts](../concepts/ecosystem.md) | Start with roles and flows; obtain release evidence before execution |
| Fix a docs problem | [Troubleshooting](../troubleshooting/index.md) | Page URL and non-sensitive error details |

## Before you run anything

Review scripts and their permissions. Keep seed phrases, private keys, access tokens and personal data out of shared terminals and issue reports. Use a sandbox and non-production credentials for integration work. [Security boundaries](../concepts/security.md) explain the limits of this documentation.

## Understand the platform before selecting a product

For application hosting, follow [DevHub](../components/devhub.md) → [Marketplace](../components/marketplace.md) → [Mesh](../components/mesh.md), with [connectivity](../components/connectivity.md) beneath execution and L1 alongside accounting. DevHub and the Layer 0 mesh run today; the Marketplace is coming soon. For delegated operations, add [Freddie](../components/freddie.md) (design) only after defining authority and spending limits.
