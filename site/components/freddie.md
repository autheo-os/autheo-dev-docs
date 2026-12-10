# Freddie: delegated agent operations

This page describes Freddie, a proposed agent that carries out operational jobs for you, and the authorization rules it needs before it can run unattended.

**Design (not shipped).** Freddie is the proposed persistent agent harness (the software that runs an agent and gives it tools) for transactions, operations and upkeep. It would continue a multi-step job over time instead of answering a single prompt. No Freddie release or permission contract exists yet.

## Intended role

An agent runs inside or alongside a workload, has an addressable identity, receives events and coordinates work. Planning examples include:

- renewing a capacity lease
- restarting a degraded service
- coordinating build or AI tasks
- collecting results and reporting progress

A typical design flow is **trigger → coordinator → scoped worker tasks → result/evidence collection → requester update**. The harness must keep the task identity and completion state across retries and disconnections. A persistent process alone does not give durable task execution.

## Relationships to other components

Freddie consumes the interfaces of the other components:

| Component | Role for Freddie |
| --- | --- |
| DevHub | Presents deployment intent and operational status |
| Marketplace | Supplies offers, admission and agreement-related workflows |
| Mesh | Carries communication and executes agent/worker processes |
| L1 (the chain) | Handles supported chain transactions. An agent's report is not chain finality. |

Freddie must not silently redefine payment rules. It must not treat peer connectivity as authority to act.

## Authorization is a separate design gate

The planning leaves autonomy and spending policy unresolved. Before unattended use, a release needs answers to these questions:

| Boundary | Questions that must be answered |
| --- | --- |
| Principal | Who delegated this task, and for which project/environment? |
| Allowed actions | Which reads, deployments, purchases and administrative actions are permitted? |
| Money and signing | What caps, asset/network restrictions and confirmation requirements apply? |
| Delegation | Can a worker delegate again, and do restrictions follow every subtask? |
| Revocation | How quickly does withdrawal of authority stop queued and active work? |
| Audit | Which request, approval, tool action and outcome can be reconstructed? |
| Recovery | Which operations are safe to retry, and how are duplicate side effects prevented? |

These are requirements, not implemented controls. Never give a wallet seed or an unrestricted signing key to an unverified harness.

## Example: recover a service without exceeding authority

1. A monitoring event proposes inspecting health and logs.
2. A restart may be allowed within the existing deployment.
3. Moving to a different provider, changing data locality or raising the budget may need fresh approval.
4. The agent reports **proposed**, **authorized**, **running**, **failed** and **completed** as distinct states.
5. The agent verifies the final result. A submitted tool call is not success.

Repository indexing, hot reload and code-analysis research are possible development aids. They do not show that Freddie has any runtime feature. See [developer tooling](./devhub.md), [security boundaries](../concepts/security.md) and [capability status](../reference/status.md).

## Harness responsibilities behind an agent

The tooling research splits an agent harness into nine parts:

- the reasoning and control loop
- context handling
- model-provider adapters
- callable tools
- procedural skills
- conversation history
- machine observations
- scheduling
- observability

A model response, a tool execution and a durable task record are different objects. A CLI, browser or message channel is an entry point. It is not necessarily a required hop through every other interface.

Four rules follow:

- A procedural skill describes how to do work. It does not grant permission.
- A machine snapshot records one moment. State may have changed since.
- Context compression must not silently drop the caller's limits or unfinished obligations.
- Repository-graph integration is a research possibility, not a verified AUTHEO runtime dependency.
