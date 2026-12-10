# Marketplace: offers, matching and accountable outcomes

This page explains how the Marketplace is meant to match buyers with compute providers and how it records the outcome. You get the participants, the matching steps, and what an agreement must state.

**Status: coming soon (owner statement, 4 Dec 2026).** The Marketplace coordinates demand and provider supply. This page describes the intended commercial workflow only. It is not an offer, price list, payment instruction, custody determination or released contract specification.

## Participants and offerings

Three parties take part:

- A **buyer** states workload or service needs and acceptance terms.
- A **provider** advertises resources or a packaged service and accepts execution obligations.
- The **coordination layer** discovers offers, checks eligibility, matches demand, correlates evidence and prepares settlement actions.

The planning distinguishes three kinds of offering:

| Offering | What it is |
| --- | --- |
| Raw compute | CPU, memory, GPU, storage and network capacity, with units and eligibility constraints |
| Packaged services | An application plus hosting configuration, such as a game server, database or CI runner |
| Developer services | Application delivery or ongoing support, possibly bundled with infrastructure. Human-service acceptance needs different evidence from machine resource metering. |

These are intended categories, not purchasable listings. A packaged application still needs maintenance, data protection and an explicit service boundary.

## Matching is more than finding the lowest price

The proposed sequence has seven steps:

1. Validate the request.
2. Filter eligible supply.
3. Rank candidates.
4. Reserve and admit.
5. Execute.
6. Collect evidence.
7. Reconcile settlement.

Ranking weighs hardware and runtime fit, region and locality, availability, path quality, provider history and commercial terms.

A capacity advertisement may be stale. Matching must be followed by an admission and reservation mechanism with expiry and conflict handling. A private-node requirement must not silently become public placement because capacity is scarce.

## Agreement and evidence

| Information | Why it must be explicit |
| --- | --- |
| Resource unit and time basis | Prevent ambiguous usage and price comparisons |
| Completion/acceptance condition | Distinguish a successful start from delivered work |
| Usage attribution | Correlate provider records with the accepted dispatch |
| Cancellation, timeout and dispute rules | Define who may act and what evidence is required |
| Retry identity | Avoid duplicate execution and duplicate settlement |
| Recovery/data ownership | Establish what survives provider failure |

The design proposes signed or attributable usage and completion records. A provider's signature shows who made a claim. It does not prove the claim is correct. Reputation, attestation and dispute evidence serve different purposes.

## Settlement design and unresolved mechanics

The more consolidated planning prefers settlement that the buyer authorizes, paid directly between buyer and provider under chain-enforced terms. It avoids an operator-held customer balance. Older exchange drafts also explore escrow and other market models. These descriptions are **not merged into a single implemented payment protocol**.

Phrases such as "funds stay in a wallet," "contract locks a commitment" and "automatic refund" do not define the actual contract state or authority. A release must specify:

- asset location: where the asset sits
- who holds signing and approval rights
- spend restrictions
- how timeouts execute
- fees
- acceptance evidence
- dispute paths
- failure recovery

No deployed contract or verified bridge flow was established. Do not transfer funds based on this design.

## Reputation and service tiers

The proposal uses completion history, availability, latency outcomes and policy/attestation signals to inform provider selection. On-chain anchoring may record durable evidence or summaries. It does not require every raw metric on-chain. A score does not guarantee against failure.

Best-effort, standard, premium and private capacity are design categories. Before any category becomes an SLA (service-level agreement), someone must define availability targets, compensation, reserve capacity and enforcement. Historical price examples and projected savings are not current quotes or measured economics.

## Failure behavior to agree before work starts

- **Provider loss:** preserve evidence, and separate retryable work from stateful recovery.
- **Control-plane loss:** do not invent a new bill, and do not assume every in-flight workload stopped.
- **Reconciliation:** it needs dispatch identity, usage records and verified chain outcomes.
- **Retry:** a retry is not permission to charge again.

Continue with [data flows](../concepts/data-flows.md), [provider preparation](../guides/provider-design.md) and [status](../reference/status.md).
