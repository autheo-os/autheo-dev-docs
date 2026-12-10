# Getting started

::: warning New here?
Read the [platform map](../platform/index.md) first. It shows the three Autheo surfaces (DevHub, app ecosystem, compute/storage marketplace), the THEO economy and the L1 testnet and mainnet, and links each to its section. The [developer journeys](../platform/journeys.md) give a step-by-step path for app developers, agent builders, providers, publishers and chain integrators.
:::

## 1. Identify your task

Chain integration, infrastructure operation and proposed ecosystem services each need different instructions. Start with the [architecture boundaries](../concepts/architecture.md). Do not copy an unversioned command from a planning document.

## 2. Choose a verified environment

Record the network name, exact chain identifier, trusted configuration revision, endpoint operator, software release and the date you checked. The [network reference](../reference/networks.md) lists published configuration. It is not a list of tested public endpoints.

Do not infer an Ethereum JSON-RPC chain ID from a Cosmos chain-ID string. Do not send funds to test a guessed environment.

## 3. Choose your next guide

| Goal | Next step | Required input |
| --- | --- | --- |
| **Put a site on the internet** | [Build with DevHub](../platform/build.md): sign in, deploy a Git repository, get an address | A GitHub repository and an account at dev.autheo.com |
| Query or integrate with the chain | [Integration preparation](../guides/integration.md) | Operator-approved endpoint and API family |
| Run a full node or validator | [Node preparation](../guides/node-operator.md) | Approved release and network configuration |
| Test THEO payments or contracts | [L1 testnet and mainnet](../platform/l1-networks.md) | A wallet configured for the testnet. Chain 785 comes from a 12 October 2026 probe and is not settled; see [Networks](../reference/networks.md#testnet-open-question). The testnet RPC did not answer on 10 December 2026 |
| Understand L0, DevHub, Marketplace, Freddie | [Ecosystem concepts](../concepts/ecosystem.md) | Start with roles and flows; obtain release evidence before execution |
| Fix a docs problem | [Troubleshooting](../troubleshooting/index.md) | Page URL and non-sensitive error details |

## Before you run anything

Review scripts and their permissions. Keep seed phrases, private keys, access tokens and personal data out of shared terminals and issue reports. Use a sandbox and non-production credentials for integration work. [Security boundaries](../concepts/security.md) explain the limits of this documentation.

## Understand the design before selecting a product

For application hosting, follow [DevHub](../components/devhub.md) → [Marketplace](../components/marketplace.md) → [Mesh](../components/mesh.md), with [connectivity](../components/connectivity.md) beneath execution and L1 alongside accounting. For delegated operations, add [Freddie](../components/freddie.md) only after defining authority and spending limits. This reading path helps even where no supported deployment flow exists yet.
