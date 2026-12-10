# Network configuration reference

**Checked:** 9 October 2026 (mainnet configuration); testnet endpoints probed 10 December 2026. **Not checked:** validator membership, transaction execution, or endpoint ownership.

The public [network repository](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/README.md) identifies itself as the official configuration source. Its inspected tree contains mainnet artifacts. A README reference to testnet in the chain repo does not supply a verified testnet configuration in this snapshot.

| Item | Published value or artifact | Evidence |
| --- | --- | --- |
| Cosmos chain ID in mainnet configuration | autheo_2127-1 | [chain-id](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/mainnet/chain-id) |
| Native denomination | aauth | [network README](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/README.md) |
| Published display conversion | 1 THEO = 10^18 aauth | [network README](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/README.md) |
| Binary name | autheod | [network README](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/README.md) |
| Bech32 prefix | autheo | [network README](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/README.md) |
| Genesis | mainnet/genesis.json | [source file](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/mainnet/genesis.json) |
| Peer and seed configuration | mainnet/persistent_peers.txt, mainnet/seeds.txt | [configuration tree](https://github.com/autheo-blockchain/networks/tree/a02ac6576dd3b687effc0d741a71a88b094aba21/mainnet) |

These are published configuration values, not financial guidance or a guarantee that a particular service is available. Mainnet uses EVM chain ID 2127 with Cosmos chain ID `autheo_2127-1`. Do not infer an explorer URL, faucet URL, or bridge address from the table.

## Testnet

The testnet was forked from mainnet. Use these values in a wallet:

| Item | Value |
| --- | --- |
| EVM chain ID | 21270 (`0x5316`) |
| Cosmos chain ID | `autheo_21270-1` |
| RPC | `https://rpc.testnet.autheo.com` |
| Faucet | `https://faucet.testnet.autheo.com` |
| EVM explorer | `https://evm-explorer.testnet.autheo.com` |
| Cosmos explorer | `https://cosmos.testnet.autheo.com` |
| Currency | THEO |

On 10 December 2026 the RPC returned `eth_chainId` `0x5316` and `eth_blockNumber` `0x16c60f` (1,492,495). The faucet and both explorers answered HTTP 200. Sources: autheo.com/testnet and docs.autheo.com.

### Retired testnet (history)

The earlier testnet used chain ID 785 (`0x311`). It drifted from mainnet and was retired, and its public faucet and RPC (`testnet-rpc1.autheo.com`, `testnet-explorer.autheo.com`) are offline. Final legacy figures were published as of 21 September 2026, and a probe on 12 October 2026 read block 10,057,744. Chain ID 785 is not the current testnet.

Continue with [node preparation](../guides/node-operator.md) or [integration preparation](../guides/integration.md).
