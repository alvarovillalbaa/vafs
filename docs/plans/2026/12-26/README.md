# Finish vAFS as a headless service

**26 December 2026 · Implementation plan · No runtime changes**

A user connects an existing GitHub `agents-fs` repository once. An authorized agent can then find a decision from remote MCP, open its exact source, and cite the same revision an application sees through REST. If access is withdrawn, both interfaces stop serving the files, even from a warm index.

[Source, indexing and database](source-and-access.md) · [REST, MCP and skills](interfaces.md) · [Acceptance and release](release.md)

## Product decisions

| Owner decision | Consequence for the build |
| --- | --- |
| Ship remote MCP and REST | Both adapters call the same authorization, retrieval and provenance code. Each must work independently with a real client. |
| Remove the dashboard | Keep the HTTP route handlers. Provide CLI or API onboarding and status, GitHub installation, and only the sign-in and consent screens needed for authorization. |
| Keep knowledge in GitHub | The selected repository and its default branch own the files and history. No manual upload, import into Postgres or second document store. |
| Use QMD around that repository | Build an isolated, disposable search index from an allowed snapshot. Read the original bytes at the cited commit. Remove the S3 Vectors requirement. |
| Finish the database | Store identities, grants, workspace membership, external connections and bounded operational metadata. Keep document bodies, search text and agent outputs out. |
| Ship agent skills | Deliver installable, versioned instructions and runnable examples for end users and integration developers. Test them against the shipped tools. |

**Proposed release boundary.** Deliver authenticated read-only access first. Include connector management, refresh, revocation, skills and operations in the first release. Plan GitHub pull request proposals as a separately enabled follow-up with its own acceptance tests. Keep automatic cleanup, direct writes to the default branch, raw uploads, repository creation and model-based retrieval off the critical path. No new hosting or model vendor is required by this plan.

## Runtime design

```mermaid
flowchart TD
    Agent[Agent with vafs-use] --> MCP[Remote MCP]
    App[Application or CLI] --> REST[REST API]
    MCP --> Service[Shared vAFS service]
    REST --> Service
    Service --> DB[(Supabase Auth and Postgres)]
    Service --> GitHub[GitHub agents-fs]
    GitHub -->|Signed events| Jobs[Sync queue]
    Jobs --> Worker[Isolated QMD worker]
    Worker -->|Read pinned blobs| GitHub
    Service -->|Search authorized revision| Worker
    Worker --> Index[(Temporary QMD index)]
```

The existing [local CLI](../../../local-retrieval.md) and [local MCP server](../../../local-mcp.md) stay usable offline. No hosted account, new network calls or automatic registration for those commands. Share file eligibility, result validation and citation utilities where behavior agrees. The local reader sees working files. The hosted reader sees one Git commit.

## Starting point

At [caf54d8](https://github.com/alvarovillalbaa/vafs/tree/caf54d8132e482f837eb055ef02a4416c776fa30), the [service](../../../../lib/vafs/services.ts) reads fixtures and prepares proposals, the [worker](../../../../supabase/functions/sync-worker/index.ts) lists future steps, and the [vector adapter](../../../../lib/vafs/sync.ts) returns an empty result. The [local QMD receipt](../../../results/2026/11-13/local-mcp-qmd.md) covers a real keyword index on authored files over stdio. Hosted access, an SDK worker and production integrations each need new evidence.

[PR #3](https://github.com/alvarovillalbaa/vafs/pull/3) reconciles earlier cancellation language with the active project. Land that guidance before starting implementation. Use this plan for the target product and the older API and deployment pages to inventory migrations.

## Delivery order

Each row is a proposed pull request. Items 01–08 define the first release. Item 09 can ship independently afterward. Keep incomplete public routes unavailable until they pass their own authorization tests. Record results against the tested commit, including failures and skipped checks.

| Work item | Depends on | What to change | Evidence required to close |
| --- | --- | --- | --- |
| 01 · Contracts and dashboard removal | Direction agreed | Define one operation registry, schemas and errors. Isolate demo fixtures, remove product UI and retire simulated endpoints. | Headless build, local CLI still runs, no unguarded demo surface. |
| 02 · Identity and database | 01 | Add migrations, policies, provider grants, token verification, workspace bootstrap and revoke flow. | Fresh install and upgrade tests. Two unrelated users cannot see each other's resources. |
| 03 · GitHub connection | 02 | Install the GitHub App, bind one repository, resolve a trusted head and read an allowed file by SHA. | Connect, read, reject a foreign repo, disconnect and reconnect using CLI or REST. |
| 04 · QMD and freshness | 03 | Implement an isolated worker, signed event ingestion, reconciliation, atomic publication and purge. | Real QMD returns the right source after an edit, rename, delete, restart and permission loss. |
| 05 · REST and CLI | 01–04 | Publish OpenAPI, implement the complete read path, migrate remote CLI commands and check provenance. | A clean client completes the [reference journey](interfaces.md#reference-journey) over HTTP. |
| 06 · Remote MCP | 01–05 | Add authenticated Streamable HTTP, discovery, strict tools and the HTTP-backed bridge transition. | An independent MCP client returns the same results, denials and citations as REST. |
| 07 · Agent skills | 05–06 | Update both existing packages, examples, install instructions and version checks. | Fresh installs complete the same task and stop on denial, stale data and malicious instructions. |
| 08 · Release | 01–07 | Exercise deployment, retention, recovery, monitoring, migrations and rollback. | Publish the [release evidence](release.md) and verify a canary before wider availability. |
| 09 · Reviewed changes | 08, separate write approval | Enable optional knowledge proposals through a real branch and pull request. | Authorized proposal opens one PR, leaves the default branch unchanged and refreshes only after merge. |

**First useful milestone.** Close 01–05 on disposable repositories. A caller can connect, search, read an exact page, cite it and lose access immediately on revocation. This tests the hardest assumptions before introducing more clients. Draft the MCP schemas and skill walkthroughs alongside 01 so they inform the REST design.
