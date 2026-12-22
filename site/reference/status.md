# Status and support boundaries

Status here means **what this documentation review established**, not the product's operational status page.

| Capability | Evidence | What remains unknown |
| --- | --- | --- |
| Cosmos SDK / CometBFT chain | Pinned dependency manifest and application source | Software actually running on each network endpoint |
| EVM integration | Ethermint EVM imports, keeper and module wiring | Enabled endpoint methods and release compatibility |
| Mainnet configuration | Official configuration artifacts | Current liveness and peer reachability |
| AUTHEO module query contracts | Protobuf source mappings | Live gateway exposure, auth, quotas, response behavior |
| Connectivity / L0 Mesh | The Layer 0 mesh is running (DevHub's Constellation page shows 3 nodes in 2 regions over iroh QUIC); more nodes are being added. The open multi-provider mesh, where outside providers sell capacity through the Marketplace, is planned | Supported runtime profiles, tested discovery/admission/recovery |
| DevHub / OpenEdge | Live by the owner's statement (22 December 2026); its testnet and mainnet instances connect to the chain in January 2027. OpenEdge GitOps is in use today and runs the live deployments | Released portal/integration, auth, schema, rollback workflow |
| Marketplace | Offering, matching, evidence and settlement-intent design; the owner states it is coming soon (4 December 2026) | Contract state/authority, metering/disputes, released terms |
| DevHub deploy API | Live-tested 10 December 2026: API key, `POST /v1/git/deploy`, build reached `ready`, app answered 200 at `couchflare.app` (see [What is live](./live-status.md)) | Rollback workflow and quotas |
| Freddie | Status: Design. Persistent workflow and delegation design | Runtime release, enforceable scopes/caps/revocation/recovery |
| Quantum-resilient transport | No AUTHEO deployment proof established in this review | Actual enabled algorithms, negotiation and key lifecycle |
| Security, performance, SLA and compliance | No certification established by this review | Applicable independent assurance and approved claims |

## Status vocabulary

- **Source-backed:** an identified revision contains the implementation or declaration.
- **Configuration-published:** an owned repository publishes a network artifact.
- **Live-tested:** a dated test against a named environment established a specific behavior. None is claimed for the chain. The DevHub deploy path was live-tested on 10 December 2026.
- **Design / planned:** intended behavior without reviewed release evidence.
- **Unknown:** required evidence has not been established; this does not mean the feature is absent.

## Move a feature to supported documentation

Provide the owner, public source or approved artifact, exact version, supported environment, successful reproducible test, known failure modes, and publication approval. Follow [contribution rules](../contributing/index.md). Record a new verification date rather than silently replacing evidence.
