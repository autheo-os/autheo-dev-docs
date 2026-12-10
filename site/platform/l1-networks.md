# Autheo L1: testnet and mainnet

Use this page to connect a wallet or app to the Autheo testnet and to find the published mainnet configuration. The Autheo L1 is the foundation of the [Autheo stack](./stack.md): every layer above it (marketplace, Layer 0 mesh, DevHub, app ecosystem) is priced in THEO and settles here. L0 does not run consensus. It sends payment and settlement facts to the L1 and keeps logs and bulk data off-chain.

The L1 is an EVM-capable Cosmos SDK chain (CometBFT consensus, Ethermint EVM; see [architecture](../concepts/architecture.md)). It has a **testnet**, which DevHub's marketplace settlement targets, and a published **mainnet** configuration.

::: warning Status on 2026-12-10
The current testnet uses EVM chain ID `21270` and answered on 2026-12-10 at `https://rpc.testnet.autheo.com`. Mainnet (EVM chain ID `2127`) gets a relaunch in December 2026, and the testnet-to-DevHub connection follows in December 2026. An older testnet used chain ID 785; it is retired (see the history note below).
:::

## Testnet (probed 2026-12-10)

| Item | Value | Evidence |
| --- | --- | --- |
| Network name | Autheo Testnet | DevHub settlement profile `autheo-testnet-v1` |
| EVM chain ID | `21270` (`0x5316`) | Autheo's testnet page and docs; `eth_chainId` returned `0x5316` on 2026-12-10 |
| Cosmos chain ID | `autheo_21270-1` | Same. The testnet was forked from mainnet |
| JSON-RPC | `https://rpc.testnet.autheo.com` | `eth_blockNumber` returned `0x16c60f` (1,492,495) on 2026-12-10 |
| Faucet | `https://faucet.testnet.autheo.com` | HTTP 200 on 2026-12-10 |
| EVM explorer | `https://evm-explorer.testnet.autheo.com` | HTTP 200 on 2026-12-10 |
| Cosmos explorer | `https://cosmos.testnet.autheo.com` | HTTP 200 on 2026-12-10 |
| Currency symbol | THEO | Same |

A plain `GET` to the RPC returns 405, which is expected for a JSON-RPC endpoint. The probe shows the endpoint answered on that date; it is not an uptime guarantee.

**History:** the first testnet used chain ID 785 (`0x311`). It drifted from mainnet and was retired, and its public faucet and RPC (`testnet-rpc1.autheo.com`, `testnet-explorer.autheo.com`) are offline. Its final figures were published as of 21 September 2026; a probe on 12 October 2026 had returned block 10,057,744. Do not use 785.

### Add testnet to a wallet

In MetaMask, Coinbase Wallet or Keplr (EVM mode), add a custom network with these values (verified 2026-12-10):

- Network name: *Autheo Testnet*
- RPC URL: `https://rpc.testnet.autheo.com`
- Chain ID: `21270`
- Currency symbol: `THEO`
- Explorer: `https://evm-explorer.testnet.autheo.com`
- Faucet (test THEO): `https://faucet.testnet.autheo.com`

To check the endpoint yourself, run:

```sh
curl -s -X POST https://rpc.testnet.autheo.com \
  -H 'content-type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
# on 2026-12-10 this returned {"jsonrpc":"2.0","id":1,"result":"0x5316"}
```

The testnet THEO token and fee-split contract addresses are operator configuration and are not published in these docs.

## Mainnet (configuration published)

| Item | Value |
| --- | --- |
| Cosmos chain ID | `autheo_2127-1` |
| EVM chain ID | `2127` |
| Native denomination | `aauth` (1 THEO = 10^18 aauth) |
| Binary | `autheod` |
| Bech32 prefix | `autheo` |

Source and full table: [network reference](../reference/networks.md). The mainnet public RPC and explorer were **not** probed for this documentation; mainnet gets a relaunch in December 2026, so obtain endpoints from an official source before connecting a wallet.

## Which network should I use?

| You are… | Use |
| --- | --- |
| Building or testing marketplace settlement, THEO payments, contracts | **Testnet** |
| Running a validator or full node | The network your operator approved; start with [node preparation](../guides/node-operator.md) |
| Reading chain state for an app | Testnet for development; mainnet only with a verified endpoint ([integration preparation](../guides/integration.md)) |

## Next

[THEO economy](./theo-economy.md) · [Network reference](../reference/networks.md) · [API families](../reference/api.md)
