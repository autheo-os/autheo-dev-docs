# FAQ

**What is Autheo?**
A Cosmos SDK / CometBFT blockchain with EVM support, plus a developer cloud ([DevHub](../devhub/index.md)) that runs workloads on a peer-to-peer compute fabric, a resource [Marketplace](../components/marketplace.md) priced in THEO, agent tooling ([Autheo MCP](../mcp/index.md)) and an agent trust layer ([Identity and agent trust](../concepts/agent-trust.md)). The [ecosystem overview](../concepts/ecosystem.md) shows how they relate.

**Is dev.autheo.com live?**
Yes. On 10 December 2026 the sign-in page loaded and a project deployed through the API reached `ready` and answered at `https://<project>.couchflare.app`. DevHub status is testing, moving to full live, as two instances (testnet and mainnet) in December 2026. The main address is dev.autheo.com; couchflare.com is the backup address of the same DevHub. Details: [DevHub → What is live today](../devhub/index.md#what-is-live-today).

**What is the API base URL?**
Use `https://dev.autheo.com/cloud`. Sign in at [dev.autheo.com](https://dev.autheo.com) and [create an API key](../how-to/create-an-api-key.md) first. This base worked on 10 December 2026. `https://api.shadw.cloud` also answered `/healthz`. `https://api.autheo.dev`, named on an older getting-started page, did not resolve on 2026-10-12 or on 10 December 2026, so do not use it. A self-hosted node serves the API on `http://127.0.0.1:8786`.

**Why do I sometimes see "shadw"?**
It is the name of the DevHub CLI binary (`shadw`), its config in `~/.shadw/`, the `SHADW_*` environment variables and the API host `api.shadw.cloud`. The product is Autheo DevHub at dev.autheo.com; the node software is called Hive.

**How do I deploy something?**
Follow [Deploy a project](../how-to/deploy-a-project.md). In short: sign in at dev.autheo.com, create an API key, then use `shadw deploy` or `POST /v1/git/deploy`. See also [DevHub](../devhub/index.md#deploy-with-the-cli).

**Can I host a game server?**
Yes, DevHub has game server presets (for example Team Fortress 2, Don't Starve Together, GoldenEye: Source) with a guided setup in the dashboard.

**Can my AI agent use Autheo?**
Yes, through the [Autheo MCP server](../mcp/index.md), which the owner states is live: 62 tools covering Marketplace, DevHub, chain reads, THEO display price and agent-trust inspection. 52 are read-only. Ten more can change DevHub (deploy, redeploy, promote, environment variables, domains, delete project, and database create, delete and rotate credentials); they are off unless you set `AUTHEO_ENABLE_WRITES=1`, and each previews first and needs `confirm=true`. It sends no chain transactions. The DevHub tools were exercised against the hosted DevHub on 2026-12-05; chain and Marketplace tools were verified against local fixtures.

**Can an agent spend money or sign transactions?**
No. Neither the MCP server nor the agent trust prototype holds wallet keys, makes payments or executes transactions. Agent trust budgets are simulated DEMO units.

**Do I need to register an identity for my agent?**
No. Agent identities are `did:key` DIDs you create offline. Authority comes from a signed delegation chain back to a root DID the verifier trusts. See [Identity and agent trust](../concepts/agent-trust.md).

**Where is THEO priced?**
DevHub/Marketplace expose a THEO reference price (`/api/market-reference/theo` on dev.autheo.com returned JSON on 2026-10-12). The MCP tools refuse to convert with stale or unavailable prices.

**Is the code open source?**
It varies: Autheo MCP and the Agent Environment are MIT. DevHub's `LICENSE.md` is restrictive and is not MIT. Check each repository.

**Something here is wrong or out of date.**
Every page lists its sources in `provenance.json`. Open an issue or pull request on [autheo-os/autheo-dev-docs](https://github.com/autheo-os/autheo-dev-docs); see [Contributing](../contributing/index.md).
