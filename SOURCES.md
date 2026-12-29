# Sources

## Contract source

The [29 December standard](https://github.com/alvarovillalbaa/afs/blob/3a7fbf4b21a507a0e05dac763d47f46ed84a7a47/skills/use-afs/references/afs-standard.md) governs the [path catalog and export](lib/vafs/afs-contract.ts). The intake rules do not change reader permissions.

The earlier AFS standard was inspected from the `alvarovillalbaa/afs` checkout at `c017346`, including its standard, cancellation guidance and validation contract. [Canonical source](https://github.com/alvarovillalbaa/afs/blob/c017346/skills/use-afs/references/afs-standard.md). The installed skill's older taxonomy yields to the user's 2026-10-10 request; its previous product status is retained here as history.

## Owner decision · 2026-12-21

The owner restored the virtual filesystem to active development as a top-priority project. This supersedes the product status in the November maintenance review. The previous technical evidence and limits remain intact. See [current scope](AGENTS.md) and [hosted gaps](GAPS.md).

## Existing prototype and template

Original repository revision: `1f243e494f14d746425192ffed77b48333ea3509`. The existing catalog, export consumer, demo fixtures, package guidance and template assets were inspected. These are historical prototype sources, not verified external integrations.

Three template moves preserved original bytes before instruction updates. [Original paths and hashes](docs/audits/2026/10-10/template-moves.json) identify the source files; [original scaffold](https://github.com/alvarovillalbaa/vafs/tree/1f243e494f14d746425192ffed77b48333ea3509/packages/skills/vafs-use/assets/agents-fs-template) retains the earlier instructions and sample log.

The removed raw README was placement guidance, not an uploaded artifact. Its source-placement obligation is consolidated into the template's AGENTS.md and SOURCES.md. No personal/company raw artifact bytes were deleted or represented as Drive uploads by this change. The embedded raw demo records remain historical mocks, as recorded in GAPS.md.

## Framework guidance

The clean clone has no installed Next package guide. [Official Server and Client Components guide](https://nextjs.org/docs/app/getting-started/server-and-client-components) was inspected on 2026-10-10 for static labels. The page reports version 16.4.0; the repository pins 16.2.6. No framework APIs or dependencies were changed, and this guide is not a version-specific runtime verification.

## 2026-11-18 correction review

The same official guide was refreshed and reports 16.4.6; the repository still
pins 16.2.6. The corrections change existing data/Markdown only and use no Next
APIs. Validation uses the [published AFS source](https://github.com/alvarovillalbaa/afs/tree/4935baf22571bae68caf4318843e4c1164a8c22d)
and records exact validator hashes and limits in the
[owner review](docs/audits/2026/11-18/migration-review/README.md).

## Owner direction · 26 December 2026

The owner requested a [completion plan](docs/plans/2026/12-26/README.md) for remote MCP, REST and agent skills without a dashboard. GitHub owns the selected `agents-fs` content. QMD provides search. The application database handles identity and connections. The plan separates these decisions from proposed implementation defaults and the optional write path.

Reviewed the [current source](https://github.com/alvarovillalbaa/vafs/tree/caf54d8132e482f837eb055ef02a4416c776fa30) and [priority update](https://github.com/alvarovillalbaa/vafs/pull/3). The [storage plan](docs/plans/2026/12-26/source-and-access.md) links the pinned QMD implementation and GitHub permission model. The [interface plan](docs/plans/2026/12-26/interfaces.md) links the selected MCP specification and OAuth guidance. These references inform proposed work. They provide no runtime acceptance evidence.
