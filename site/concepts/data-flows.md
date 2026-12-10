# Architecture handoffs and data flows

This page shows how a workload, its data and its payment move between Autheo components, and who owns each step. You can use it to find which component to ask when something fails.

**Design.** The flows below are the target model. The exceptions are the source-backed chain references and DevHub deploys, which work today. The Marketplace is coming soon, and the mesh runtime is not shipped. The page does not specify released endpoints or message schemas.

## Deployment and execution

~~~text
Source revision → GitOps synchronization → DevHub intent
                                            ↓
                         Marketplace eligibility and matching
                                            ↓
                              Provider/node admission
                                            ↓
Artifact and inputs → Mesh runtime → Service traffic / results
                              ↓
                    Logs, usage and outcome evidence
~~~

Two traceability rules apply. The build artifact must trace back to the selected revision. The accepted workload must trace back to its request and provider.

Logs help operations, but they may contain sensitive inputs. Do not treat them as public or as fit for permanent chain storage.

## Commercial and chain state

~~~text
Buyer reviews terms → Authorized agreement action
                               ↓
                     Supported chain mechanism
                               ↑
Dispatch + usage + acceptance evidence → Reconciliation
                               ↓
                 Verified settlement state / unresolved dispute
~~~

The exact agreement mechanism is unresolved. Keep "settlement pending" separate from "execution failed."

A client timeout does not prove the action had no effect. Before you retry, check whether the original request was accepted or settled.

## What belongs where?

| Data | Intended authority/location | Important limit |
| --- | --- | --- |
| Source and build inputs | Developer-controlled source/build system | A branch name alone is not immutable provenance |
| Deployment intent | Developer control plane | Desired state is not observed runtime state |
| Capacity and health | Provider advertisements and mesh observations | Freshness and reservation are required |
| Workload secrets and application data | Approved runtime/storage boundary | Never infer confidentiality from encrypted transport alone |
| Usage and completion evidence | Attributable records correlated with dispatch | Signature attribution is not independent correctness proof |
| Payment outcome | Chosen chain/contract state | Confirm against the selected release and network |
| Reputation | Evidence-derived provider assessment | Scoring and appeals need a defined policy |

## Identity boundaries

Six identities serve different purposes: repository, developer account, mesh endpoint, provider, agent, and wallet or validator signer. The design needs explicit bindings and revocation rules between them. If you reuse a key or treat two identifiers as equal without a contract, authority becomes unclear and incident recovery gets harder.

## Failure ownership

Each component owns a set of failures:

| Component | Failures it should explain |
| --- | --- |
| DevHub | Invalid configuration and build failure |
| Marketplace | Admission, terms and reconciliation failures |
| Mesh | No-start, running, failed and unknown execution outcomes |
| Chain integration | Submission versus verified transaction outcome |
| Freddie | The state of the whole task across these systems, while preserving the caller's authority |

See [ecosystem roles](./ecosystem.md), [Marketplace](../components/marketplace.md) and [security](./security.md).
