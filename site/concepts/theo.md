# THEO

THEO is the token Autheo uses to price Marketplace resources (compute, storage, bandwidth, hosting). This page shows the price feed you can read today, where THEO trades, and how DevHub verifies THEO payments. It is not investment information.

## Display price feed

dev.autheo.com publishes a reference price at `https://dev.autheo.com/api/market-reference/theo`. On 2026-10-12 it returned JSON with these fields:


| Field | Meaning |
| --- | --- |
| `available` | Whether a price could be fetched |
| `price_usd` | Reference price in USD |
| `change_24h_pct` | 24-hour change, percent |
| `liquidity_usd` | Reported liquidity of the source pool |
| `source`, `source_url` | Where the price came from (that day: Dexscreener, Base / Hydrex pool) |
| `fetched_at_ms` | Retrieval time (not proof of a recent trade) |
| `stale` | True when the value is too old to use |
| `display_only` | Always true: for display, not for settlement or quotes |

The [Autheo MCP server](../mcp/index.md) reads this feed (or an operator-supplied feed) and refuses to convert amounts when the price is stale or unavailable. Marketplace amounts stay exact decimal strings.

## Where THEO trades

[autheo-os/theo-atlas](https://github.com/autheo-os/theo-atlas) (commit `0294acd`) is a local read-only market monitor. It covers these markets:

- MEXC THEO/USDT
- the Hydrex THEO/USDC pool on Base
- Uniswap v3 THEO/USDG and THEO/NVDA pools on Robinhood Chain

The Robinhood Chain pools do not mean the Robinhood brokerage lists THEO. The monitor deliberately omits market cap and cross-chain FDV (fully diluted value). It treats pool reserves as reported liquidity, not as a guaranteed sell quote.

## Settlement

DevHub source contains THEO settlement verification in two forms:

- **Plan checkout:** an exact ERC-20 transfer to a treasury.
- **Marketplace settlement:** a payment through the MarketplaceAtomicFeeSplit V2 contract on the Autheo testnet.

The current testnet uses EVM chain ID 21270 (0x5316), Cosmos chain id `autheo_21270-1`, with RPC `https://rpc.testnet.autheo.com`; see [networks](../reference/networks.md). The old testnet used chain ID 785 (0x311). It was retired, and its public RPC and faucet are offline. DevHub verifies payments. It never sends or signs them. Mainnet settlement is planned. See [THEO economy](../platform/theo-economy.md).
