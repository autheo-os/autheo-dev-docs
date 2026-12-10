# Plan an application deployment

This guide walks application developers through six steps that produce a reviewable deployment brief. It does not deploy anything. To deploy now, use [DevHub](../devhub/index.md). The mesh and Marketplace steps below describe the design target.

## 1. Describe the application

Record these items:

- source revision and build inputs
- artifact format and runtime
- exposed services
- workload type: long-running service, batch job, function or agent

For AI/GPU work, record the device, runtime and model requirements. Do not assume generic GPU compatibility.

## 2. State placement and trust constraints

Specify region or locality, data sensitivity, approved provider types, isolation requirements and network exposure. Mark which constraints are mandatory. A lower price must not silently override them.

## 3. Separate compute from persistent data

1. List ephemeral state, durable data, backups and restore prerequisites.
2. Define acceptable loss and recovery behavior.
3. Decide whether a retry can repeat side effects. If it can, you need a checkpoint or operation identifier.

## 4. Define commercial acceptance

Record units, budget cap, expected duration, cancellation and timeout behavior, completion evidence, and who may approve spending. Keep these as requirements. Do not copy illustrative prices from planning as a quote.

## 5. Define observation and rollback

Track build, admission, execution health and settlement separately. Identify where logs are kept and who can read them. A rollback needs compatible artifacts and configuration, plus a data migration strategy. Reverting the source alone is not enough.

## 6. Establish release evidence before connecting

Obtain these items:

- the supported product version
- an authenticated interface
- the manifest schema
- installation provenance
- a tested sample
- a support route

Start with a non-production workload and non-sensitive data. No mesh deploy command is supplied because the mesh runtime is not shipped. For DevHub deploys, see the [DevHub API reference](../devhub/api.md).

## Review checklist

The brief is complete when another reviewer can identify **what runs, where it may run, what it may access, what it may spend, how success is recognized, and what happens on failure**. Use [DevHub](../components/devhub.md), [Mesh](../components/mesh.md), [Marketplace](../components/marketplace.md) and [data flows](../concepts/data-flows.md) to assign ownership.
