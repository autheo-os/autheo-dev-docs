# Prepare a compute-provider design review

**Status: Design.** The open multi-provider mesh is planned.

This guide is for prospective mesh providers (people who would offer machines to run Autheo workloads). It gives you the qualification questions to answer before you offer capacity. It is not an installation guide or a promise of earnings. A compute provider is not automatically an L1 validator; [chain node preparation](./node-operator.md) is a different path.

## Capacity and runtime

Inventory the host, its resources, the supported runtime and device profile, and the workload classes. Validate isolation prerequisites for the actual release before you offer capacity. Do not assume arbitrary OS or GPU support from a list of design technologies.

## Reachability and identity

Plan these items:

- endpoint identity
- key storage and rotation
- permitted inbound and outbound paths
- relay dependence
- how capacity advertisements expire and are revoked

Keep private topology and administrative endpoints out of public listings.

## Admission and tenancy

Define quotas, allowed workload classes, tenant isolation, secret cleanup and warm-runtime reuse (keeping a runtime ready for the next job). Admission must use current local capacity, not only replicated advertisements. Keep administration and signing credentials separate from tenant execution.

## Evidence and operations

Record dispatch identity, observed execution state, usage units and retention policy. Set up monitoring, drain (stop taking new work while finishing current work), maintenance, incident response and recovery procedures. A signed report proves who made a claim, not that it is correct. The agreement must define acceptable evidence and disputes.

## Commercial obligations

Review metering, service acceptance, price units, cancellation, timeout and settlement behavior against released terms and contracts. Include power, hardware, bandwidth, relay and operational costs in your own evaluation. Historical examples are not revenue projections or guarantees.

## Qualification outcome

A useful review produces five results:

1. a supported host and runtime profile
2. a tested workload isolation result
3. verified network paths
4. an admission and drain demonstration
5. a reconciliation test

Until you have all five, call the node a candidate, not production-ready capacity.

See [Mesh lifecycle](../components/mesh.md), [connectivity](../components/connectivity.md), [Marketplace](../components/marketplace.md) and [security](../concepts/security.md).
