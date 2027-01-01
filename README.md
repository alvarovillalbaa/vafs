# vAFS

<!-- project-family:start -->
> **Project family:** [Agent Infrastructure](https://github.com/alvarovillalbaa#agent-infrastructure) · **Area:** Local context reader
<!-- project-family:end -->

**Where did the agent get that answer?** Trace a sentence to a file, line range and revision in a sample workspace.

[Interactive example](docs/launch/index.html) · [Watch 30 seconds](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Implementation notes](docs/local-retrieval.md) · [Contribute](CONTRIBUTING.md) · [License](LICENSE)

[![vAFS offline example showing review a release](docs/launch/preview.png)](docs/launch/demo.mp4)

### Try the example

Download [index.html](docs/launch/index.html) with **Download raw file** and open it locally. Select **Review a release**, then set **Evidence** to **Provenance**. The release rule travels with its source range. Save the example as JSON to inspect the inputs and result. The film shows this standalone example. No login, installation or API key is required.

This read-only teaching example uses invented text. It reads no files and exercises neither MCP nor hosted access controls.

### Get started

Use the source checkout and Node.js with npm to install the locked dependencies. The [local reader guide](docs/local-retrieval.md) explains how to select an authorized test root for the CLI. The example runs without Node.

```sh
npm ci
```

## Project reference

Last updated: 2026-12-21

**Active · top priority.** vAFS is the Virtual Agentic FileSystem for [AFS](https://github.com/alvarovillalbaa/afs) workspaces. The project includes the local file reader, its read-only MCP entrypoint and a hosted layer under development. The hosted contracts are prototypes. The next milestone is an isolated, read-only retrieval path for one authorized workspace, with source revisions and access checks verified before adding writeback.

Start with [AGENTS.md](AGENTS.md), [REFERENCES.md](REFERENCES.md), [SOURCES.md](SOURCES.md), and [GAPS.md](GAPS.md). Hosted runtime surfaces remain prototype contracts; the local reader/MCP evidence and its limits are documented below.

## Hosted delivery plan

[Build the headless service](docs/plans/2026/12-26/README.md) · [REST, remote MCP and agent skills](docs/plans/2026/12-26/interfaces.md) · [GitHub, QMD and Postgres](docs/plans/2026/12-26/source-and-access.md)

The December plan supersedes the earlier hosted design. [PR #3](https://github.com/alvarovillalbaa/vafs/pull/3) tracks the project status update. The routes and dashboard below describe the current prototype. The plan does not enable hosted access.

## What This Repo Implements

- Next.js 16 app and route handlers for the VAFS console and public API.
- Existing AFS catalog and exported templates in `lib/vafs/afs-contract.ts`, aligned with the canonical standard.
- Supabase-first metadata model for users, workspaces, memberships, OAuth grants, repo connections, jobs, and audit events.
- GitHub `agents-fs` source-of-truth model with branch-and-PR writeback.
- Hosted retrieval contracts for metadata, keyword/vector adapters and reranking hooks; their external integration remains unfinished.
- A file-based local CLI bridge with explicit-root metadata, real `rg`, optional configured QMD keyword retrieval, fresh content hashes and line/byte provenance. See [local retrieval](docs/local-retrieval.md).
- A separate read-only local MCP stdio entrypoint for that reader, without a hosted API. See [local MCP](docs/local-mcp.md) for separate protocol/reader evidence and the first accepted configured Inspector CLI journey.
- OpenAI Agents SDK cleanup-agent contract in `lib/vafs/cleanup-agent.ts`.
- CLI and MCP bridge in `bin/vafs.mjs` and `bin/vafs-mcp.mjs`.
- Exportable skills in `packages/skills/vafs-use` and `packages/skills/vafs-devs`.

The hosted prototype uses Supabase for metadata. The current AFS contract keeps maintained instructions, unique knowledge, and work history in `agents-fs`, raw artifacts in private Drive, goals in Notion, references in REFERENCES.md, and provenance in SOURCES.md. The prototype's legacy raw routes remain documented in [GAPS.md](GAPS.md).

## Commands

```bash
npm run dev
npm run lint
npm run typecheck
npm run test
```

CLI examples:

```bash
node bin/vafs.mjs health
node bin/vafs.mjs workspaces
node bin/vafs.mjs search "hybrid retrieval" --workspace ws_personal_alvaro
node bin/vafs.mjs get ws_personal_alvaro PRODUCT.md
node bin/vafs.mjs sync ws_personal_alvaro
```

Local checkout commands require installed Node and `rg`, with no application
dependency installation. Supply the checkout explicitly:

```bash
node bin/vafs.mjs local index --root /path/to/agents-fs
node bin/vafs.mjs local search "hybrid retrieval" --root /path/to/agents-fs
node bin/vafs.mjs local get knowledge/retrieval.md --root /path/to/agents-fs
```

Local retrieval reads literal files and reports each signal's availability.
It does not upload a checkout, create a hosted workspace or manufacture search
results from the demo catalogue. Raw intake is excluded unless requested.
QMD collection setup remains an operator-owned prerequisite. The
[first real QMD keyword journey](docs/results/2026/11-07/local-qmd-keyword-attempt-1.md)
passed on six disposable authored files with QMD 2.8.3, current-byte provenance,
stale-index candidates and raw/foreign/missing exclusions. It does not establish
private-corpus, semantic/model or hosted integration acceptance.
The [63-case Linux reader receipt](docs/results/2026/10-31/local-reader-ci-checks.md)
records actual authored file, rg and CLI checks. The earlier macOS process-inspection
permission failure and private-corpus acceptance remain separate.

MCP stdio bridge:

```bash
VAFS_API_URL=http://127.0.0.1:3000 node bin/vafs-mcp.mjs
```

For a trusted local checkout, select the separate local server explicitly:

```bash
node bin/vafs-local-mcp.mjs --root /path/to/agents-fs
```

It exposes metadata index, literal search and exact page reads. Raw intake is
excluded and QMD is disabled by default. An operator with an existing QMD
collection can explicitly enable its keyword candidates for this session:

```bash
node bin/vafs-local-mcp.mjs --root /path/to/agents-fs --qmd-collection personal
```

Only startup chooses that collection; tool requests cannot change it or expand
the root. Current eligible files still own returned content/hashes even when
index ranking is stale. This profile's [eight contracts and real Q02 journey](docs/results/2026/11-13/local-mcp-qmd.md)
passed on authored files; the earlier Q01 result covers the CLI only.
The local MCP server does not connect to the hosted API, change
account access or implement sync/write tools. The
[first Inspector CLI result](docs/results/2026/11-07/local-inspector-client-attempt-1.md)
accepts one authored-file legacy interoperability journey across five separate
sessions. It does not establish native-client registration or hosted access.

## API

The API is implemented with Next route handlers:

- `GET /api/v1/workspaces`
- `GET|POST /api/v1/search`
- `GET|PUT /api/v1/files`
- `POST /api/v1/raw`
- `POST /api/v1/sync`
- `GET|POST /api/v1/cleanup-runs`
- `GET|POST /api/v1/github/repos`
- `GET /api/v1/oauth/authorize`
- `POST /api/v1/oauth/token`
- `GET /api/v1/health`
- `GET|POST /api/mcp`

`VAFS_AUTH_REQUIRED` controls the initial header-based scope check. That interim
`x-vafs-scopes` behavior does not establish verified OAuth identity or workspace
ownership. It has not been changed by the local reader. Hosted Auth/access and
external-service acceptance remain unfinished.

## Environment

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_JWT_SECRET=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_APP_ID=
GITHUB_APP_PRIVATE_KEY=
GITHUB_WEBHOOK_SECRET=

AWS_REGION=
AWS_S3_VECTOR_BUCKET=
AWS_S3_VECTOR_INDEX=

OPENAI_API_KEY=
VAFS_CLEANUP_MODEL=gpt-5.5
VAFS_AUTH_REQUIRED=false
```

## Repository Layout

- `app/` - Next app, docs, and API route handlers.
- `lib/vafs/` - AFS contract, demo repository, service layer, hybrid search, sync, and cleanup agent contracts.
- `bin/` - CLI and MCP stdio bridge.
- `supabase/` - migrations and Edge Function worker entrypoints.
- `packages/skills/` - exportable `vafs-use` and `vafs-devs` skills.
- `docs/` - architecture, API, deployment, and test documentation.

## Current Integration State

The hosted implementation exposes contracts, route handlers, HTTP-backed CLI
and MCP, schema and worker boundaries. Its inspected search remains
fixture-backed; credentialed Supabase/GitHub/AWS/OpenAI behavior and production
access enforcement are unverified. Do not treat these surfaces as completed
integrations. The local file bridge has an independent explicit-root contract
with separate accepted reader, protocol and configured CLI evidence in the
[testing guide](docs/testing.md). Those scopes do not complete the hosted integrations.
