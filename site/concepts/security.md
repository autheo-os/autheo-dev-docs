# Security boundaries

This page lists what to protect in an Autheo deployment, what to do when something goes wrong, and where each security control stops. You can use it as a checklist when you review a design or a release.

## No blanket security claims

This documentation is not an audit certificate, and it claims no enabled cryptographic suite. It does not establish any of these:

- All AUTHEO traffic uses post-quantum cryptography (PQC, cryptography designed to resist quantum computers).
- A workload is isolated on every host.
- Keys never leave hardware.
- The whole ecosystem is non-custodial (the user always holds the keys).

Treat each claim as a versioned assertion. It needs implementation evidence and a deployment configuration. A library's capabilities do not prove AUTHEO integrated or enabled them.

## Protect the right assets

- **Wallet and validator keys:** separate signing authority from ordinary application access; follow the supported signer procedure for your chosen release.
- **API credentials:** use the endpoint operator's documented scopes and storage requirements. Never put credentials in browser-delivered documentation or examples.
- **Node data:** test restore and upgrade procedures in an isolated environment before production changes.
- **Agent actions:** require clear authorization boundaries and a way to revoke delegated access.
- **Workload secrets:** do not assume an execution provider is trusted merely because transport is encrypted.

## When something goes wrong

1. Stop the affected operation.
2. Keep the non-sensitive logs.
3. Record versions and times.
4. Contact the operator through an independently verified channel.

Do not paste secret material into public issues. No dedicated AUTHEO vulnerability-reporting address is verified, so none is listed here.

[Sources](../reference/sources.md) and [troubleshooting](../troubleshooting/index.md) describe the scope of verification.

## Design threat boundaries

| Boundary | Intended control to evaluate | What it does not establish |
| --- | --- | --- |
| Peer session | Identity binding, authenticated transport, authorization | An honest provider or permission to run any workload |
| Tenant runtime | Supported isolation profile, quotas and cleanup | Immunity to host compromise or device-side exposure |
| Workload supply chain | Artifact provenance and controlled deployment inputs | Correctness of arbitrary application code |
| Provider evidence | Attributable dispatch, usage and outcome records | Independent proof that every reported result is true |
| Agent delegation | Explicit action scope, caps, confirmation and revocation | Unlimited authority inherited from a connected account |
| Payment | Verified network, contract and signer authority | Legal classification or automatic refunds from prose |

## Reconcile security vocabulary

The design discusses three isolation approaches: microVMs (lightweight virtual machines), software sandboxes, and hardware-assisted confidential execution. Each protects a different boundary. Naming several of them does not prove the combination is secure. Specify the host, runtime and device profile, and test the actual tenant boundary. Warm-pool reuse (keeping runtimes ready for the next job) also needs cleanup and tenant-state rules.

Post-quantum key exchange and post-quantum signatures are separate requirements. A transport proposal does not protect wallet signing, software updates, stored data or every fallback path.

For sensitive workloads, require all of these:

- a documented threat model
- supported versions and deployment configuration
- a key lifecycle and revocation behavior
- independent review where appropriate
- reproducible failure tests

Reject absolute claims such as "a tenant cannot affect another tenant" unless a scoped assurance case backs them.

See [Freddie permission boundaries](../components/freddie.md), [Mesh runtime choices](../components/mesh.md), and [data ownership](./data-flows.md).
