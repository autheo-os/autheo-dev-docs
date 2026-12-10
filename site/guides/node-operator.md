# Prepare to operate a node

This guide is a **preflight checklist** for running an Autheo chain node. It is not a production install recipe, and no node was installed or joined while writing it. You get the steps to take before you download or run anything.

## Select matching software and configuration

1. Read the chain repository's [operator instructions](https://github.com/autheo-blockchain/autheo-chain-core/blob/976ec4328d342a07e6ef7eb9ecaec222c55f29e1/docs/validator-docker.md).
2. Take configuration artifacts from the [official network repository](https://github.com/autheo-blockchain/networks/blob/a02ac6576dd3b687effc0d741a71a88b094aba21/README.md).
3. Pin a release and a matching configuration revision before you download or execute anything. Do not use an unqualified latest image as your reproducibility record.
4. Resolve build requirements from the chosen release's manifest and CI. The source [go.mod](https://github.com/autheo-blockchain/autheo-chain-core/blob/976ec4328d342a07e6ef7eb9ecaec222c55f29e1/go.mod) declares Go 1.25.8. The README still mentions Go 1.22 and Cosmos SDK v0.47, so do not copy those stale values.

## Full node versus validator

A full node and a validator are different tasks. A full node syncs and serves chain data. A validator also takes part in consensus. The upstream README describes a Sovereign license-binding prerequisite before validator creation. Confirm the current release's complete admission flow with the maintainers. This site does not grant validator eligibility and does not describe a bypass.

## Operator checklist

- Verify release provenance and checksums through the upstream distribution process.
- Match chain ID and genesis to the approved network configuration.
- Size storage, networking and host resources from release-specific requirements. No sizing numbers are supplied here.
- Separate public API access from signing and administrative access.
- Set up metrics, backup and restore testing, upgrade rehearsal and a responsible operator.
- Document rollback limits before upgrading. Restoring files is not automatically a safe chain rollback.
- Check health without exposing signing keys or private infrastructure details.

If prerequisites are unclear, stop before validator creation and ask the release owner. See [network reference](../reference/networks.md) and [security boundaries](../concepts/security.md).
