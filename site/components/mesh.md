# L0 Mesh: execution and node lifecycle

This page explains the L0 (Layer 0) Mesh: the network of machines that run Autheo workloads. You get the node's responsibilities, the workload lifecycle and the failure behavior the mesh must specify.

**Status: running, growing.** The L0 mesh is the current mesh. DevHub's Constellation page shows 3 nodes in 2 regions, connected over iroh QUIC, and more nodes are being added. The open multi-provider mesh, where outside providers sell capacity through the Marketplace, is **planned**. Parts of this page that describe provider admission, provider payment and Marketplace-scale placement are that planned part. See [DevHub](./devhub.md).

## What the mesh adds

The connectivity layer supplies peer identity, discovery and transport. L0 Mesh adds:

- resource advertisements
- node admission
- workload placement and execution
- health reporting
- distributed operational state

A mesh peer is a machine running the node software. It has an identity, advertised capacity, local policy and one or more workload runtimes.

In the planned multi-provider mesh, providers may be data-center, edge, home, cloud-hosted or GPU operators. A host could join only with an eligible runtime, network path, security policy and supported hardware profile.

## Control and data responsibilities

| Node control functions | Node data functions |
| --- | --- |
| Advertise available resources and supported runtime classes | Fetch artifacts and receive workload inputs |
| Apply admission, quotas and placement policy | Execute the workload and carry service traffic |
| Manage warm pools and drain decisions | Return results and stream permitted logs |
| Report health and synchronize operational state | Retain or transfer state according to recovery policy |

Marketplace matching finds commercially eligible supply, but the node still makes its own local admission decision. An advertisement is not a reservation. Stale capacity must not authorize over-allocation.

## Workload lifecycle

1. **Describe:** supply runtime/artifact, CPU/memory/storage needs, network exposure, region, budget and recovery policy.
2. **Match and admit:** select eligible providers and verify current capacity and local policy before execution.
3. **Prepare:** obtain artifacts, configure secrets and network access, and select the supported isolation profile.
4. **Execute and observe:** track start state, health, resource use, logs and completion independently.
5. **Finish or recover:** return results; preserve evidence; clean up runtime and credentials; retry only when workload semantics permit.

Each workload type has its own needs:

- A long-running service needs health and renewal policies.
- A batch task needs an unambiguous completion condition.
- A stateful service also needs a data durability and recovery contract. Rescheduling a process does not restore its data.

## Runtime choices and Fluid Compute

The principal compute plan uses Firecracker microVMs (lightweight virtual machines) on suitable Linux/KVM hosts. Other research explores containers, gVisor, Litebox and hardware-assisted confidential execution. These alternatives are not interchangeable, and this site does not declare them all supported. The released runtime profile must settle compatibility, host prerequisites, tenant boundaries and device access.

**Fluid Compute** means keeping eligible runtimes warm so repeated invocations can skip some initialization. A warm-pool hit is an optimization, not a latency guarantee. Reuse needs a defined tenant boundary, secret cleanup and a state-reset policy. When the warm pool runs out, the design needs a documented cold-start or admission response.

## Distributed state and failure behavior

The design proposes CRDT-based synchronization for operational state such as availability and workload status. A CRDT (conflict-free replicated data type) lets nodes update shared state independently and merge the results without conflicts. It does not make stale advertisements safe, and it does not make distributed telemetry authoritative financial state. Reservations, duplicate work, revocation and settlement each need explicit conflict and freshness rules.

| Failure | Required behavior to specify and test |
| --- | --- |
| Provider disappears | Distinguish never-started, failed and unknown outcome; retain evidence before retry |
| Partition | Limit new admission when global state is uncertain; reconcile on rejoin |
| Warm capacity exhausted | Expose cold-start or capacity rejection, not an unexplained timeout |
| Runtime or policy drifts | Stop new placements; drain safely and verify before readmission |
| Stateful workload moves | Restore from a tested checkpoint/replica; do not imply automatic data recovery |

## Provider state model

A node moves through these states: **Bootstrap → qualify/admit → execute → drain → retire or recover.** A draining node stops accepting new work and keeps its in-flight obligations.

Track admission failures, warm-pool hit rate, launch latency, completion rate, resource saturation, connectivity and policy freshness. No numeric target is established.

Continue with [connectivity](./connectivity.md), [provider preparation](../guides/provider-design.md), and [security](../concepts/security.md).

## Private and hybrid capacity

Enterprise planning includes owned hardware, approved provider domains and optional overflow to external capacity. Treat each as a distinct placement policy.

A private workload must stay inside its approved boundary unless the owner explicitly allows overflow. Availability pressure is not permission to move sensitive data. Offering spare capacity to other buyers also requires defined tenancy, maintenance and commercial obligations. These patterns belong to the planned multi-provider mesh.
