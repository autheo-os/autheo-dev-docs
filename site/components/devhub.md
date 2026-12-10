# DevHub and OpenEdge: from source to deployment

This page explains what DevHub does and how it fits with OpenEdge, the GitOps bridge (GitOps means deployment config lives in a Git repository and is synced from there). You get the control-plane model, the objects you will meet, and the developer workflow.

**Status: Testing, moving to full live.** DevHub runs as two instances, one for testnet and one for mainnet, going fully live in December 2026. It already deploys projects and databases. OpenEdge GitOps runs the live deployments. The main address is `https://dev.autheo.com` (API base `https://dev.autheo.com/cloud`); `couchflare.com` is the backup address of the same DevHub. A deploy through the DevHub API (`POST /v1/git/deploy`) built and reached "ready" on 10 Dec 2026; the app answered over HTTPS at `https://<project>.couchflare.app`. For hands-on use, see the [DevHub page](../devhub/index.md).

The parts that are **planned** are Marketplace placement and the open multi-provider mesh. The L0 (Layer 0) mesh itself is running. Sample manifests and CLI verbs in the planning material are sketches.

## Responsibility boundary

The path is **GitHub → OpenEdge GitOps → DevHub → L0 Mesh**. Marketplace admission and placement, and chain settlement, run alongside the execution path. This path describes the developer experience. It does not bypass commercial or security checks.

- **Source repository:** application code, versioned build inputs and review history.
- **OpenEdge:** associate repository/branch with a project and synchronize desired deployment configuration.
- **DevHub:** expose projects, builds, environments, resource requirements, deployment control, logs, domains and status.
- **Marketplace:** match permitted demand with eligible capacity and agreed terms.
- **Mesh:** admit and execute the selected workload.

DevHub should show the decisions underneath, not hide failures behind one green deployment badge.

## Objects readers should distinguish

| Object | Meaning in the design |
| --- | --- |
| Project | Application identity and its source/configuration relationships |
| Build | Attempt to produce an artifact from a particular source revision |
| Environment | Runtime configuration and separately controlled secrets/policy |
| Deployment | Desired artifact/configuration placed into an execution environment |
| Workload instance | A specific execution attempt on admitted capacity |
| Domain | User-facing ingress configuration, separate from endpoint identity |

## Intended developer workflow

1. Choose a source revision and reproducible build inputs.
2. Connect a project. Deploy through OpenEdge GitOps, the DevHub API or the dashboard.
3. Specify artifact/runtime, resources, region, exposure, secret references, budget and recovery requirements.
4. Review build output and admission/placement decisions before enabling traffic.
5. Observe execution health and logs separately from settlement state.
6. Update through a new revision; validate rollback and data compatibility rather than assuming a reverse Git change undoes every effect.

The planning contains sample deployment manifests and CLI verbs. They are sketches, not stable schemas or installable packages. This page promises no registry hostname, CLI package, SDK language support, IDE extension or infrastructure-as-code provider.

## Failure states that matter

| State | Meaning |
| --- | --- |
| Build failure | The build failed. It happens before placement. |
| Admission rejection | Budget, policy or unavailable capacity blocked the workload. |
| Execution failure | A specific attempt failed after admission. |
| Settlement delay | An accounting outcome, separate from execution. Never display it as if the workload never ran. |

## Before using a released integration

Verify each of these:

- owner and version
- authentication and scopes
- repository permissions
- webhook validation
- artifact provenance
- secret delivery
- cancellation and rollback
- log retention and support

Use [application lifecycle preparation](../guides/application-lifecycle.md) to assemble these requirements. [Freddie](./freddie.md) adds delegated operations, not a replacement for these controls.
