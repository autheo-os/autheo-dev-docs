# Connectivity: identity, discovery and transport

This page describes the proposed connectivity layer: how a node or workload finds and connects to a peer without using an IP address as its identity. You get the design's four questions, its connection flow, and a way to diagnose failures by stage.

**Design (not shipped).** No transport stack is deployed. Protocol versions and fallback behavior need implementation evidence before anyone relies on them.

## Four separate questions

| Question | Design responsibility |
| --- | --- |
| Who is this peer? | Key-derived endpoint identity and an explicit key lifecycle |
| Where might it be reached? | Discovery records and reachability hints |
| Can a session be established? | Direct connection attempts, NAT traversal and relay fallback |
| May it perform this action? | Application authorization and node/workload policy |

Discovery is not authorization. A signed address record can attribute an advertisement without proving capacity, reputation, permission or safe execution.

## Proposed connection flow

1. Load endpoint identity and local policy.
2. Publish or resolve current reachability hints.
3. Attempt eligible direct paths; use NAT traversal where supported.
4. Establish an authenticated transport session and apply application authorization.
5. Observe path quality and repair or replace degraded paths.
6. Use eligible relays when a direct path cannot be established; keep this visible in diagnostics and capacity planning.

The planning discusses these technologies:

| Technology | What it is |
| --- | --- |
| Iroh / QUIC | Peer-to-peer transport built on QUIC, an encrypted transport protocol that runs over UDP |
| Pkarr / DHT | Publishing address records in a distributed hash table, a peer-to-peer lookup network |
| Local discovery | Finding peers on the same network |

Bluetooth, multipath, relay optimization and post-quantum negotiation appear only in research and design material. They are not a released capability list.

## Underlay, overlay and edge ingress

Peer sessions still depend on physical links, IP routing, internet providers and often relay infrastructure. Local communication is an intended option, but the ecosystem is not independent of the internet. DNS, BGP, anycast, PoPs (points of presence) and submarine cables are parts of that underlying environment. AUTHEO does not own them.

Edge ingress brings a conventional client request into a service. Peer transport connects participating endpoints. Neither one sets the price or settles a workload agreement.

Path locality does not establish data residency or compliance. Review artifact placement, backups, logs and relay paths separately.

## Diagnose by stage

| Symptom | What to inspect |
| --- | --- |
| Cannot resolve | Record availability, freshness and identity binding |
| Cannot connect | Local firewall/NAT policy and allowed relay paths, without exposing private topology |
| Connected but denied | Authorization, not only transport connectivity |
| Connected but slow | Whether the cause is resource saturation, loss, latency or relay transit |
| Unexpected peer or stale identity | Stop privileged actions and follow the supported revocation/rotation procedure |

These are review questions, not commands for a daemon. See [data flows](../concepts/data-flows.md) and [security boundaries](../concepts/security.md).

## Path policy and advertisement freshness

The routing design applies hard policy constraints first. It then weighs latency, loss, jitter, bandwidth, reliability, headroom, locality and cost. It proposes hysteresis or cooldown (a delay before switching paths) so traffic does not flip between similarly ranked paths. Exact thresholds are implementation decisions, not service guarantees.

Discovery records need a publication and expiry lifecycle, and a response for stale records. Cached information can help recovery, but it must not keep a revoked identity or expired eligibility alive.

Browser-mediated discovery and node participation may have different transport constraints. The design assumes no browser networking capability.
