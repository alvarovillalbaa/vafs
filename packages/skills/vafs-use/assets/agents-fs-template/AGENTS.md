# AGENTS.md
Last updated: 2026-12-29

This repository is an AFS-compatible agents-fs workspace.

## Operating Rules

- Search maintained knowledge and its references before consulting source artifacts.
- Preserve source identity, URLs, dates, status, and authors when available in SOURCES.md.
- Use raw/ only for transient, permitted intake. Record Slack #raw or Drive originals in SOURCES.md. Verify recoverable copies before removing original bytes.
- Keep unique generalized knowledge and perspectives in knowledge/; operations belong in cookbooks/ or runbooks/.
- Define continuous research in `research/<unit>/README.md` with ordered questions, hypotheses, reasoning, method, evidence, and status.
- Use YYYY/MM-DD/ for logs, lessons/<domain>, fixes, audits, plans, and results. Log friction in at most two lines per change. Record regressions with their fixes.
- Keep `facts/<domain>/`, decisions/, specs/, cookbooks/, knowledge/, runbooks/, and research/ living without date directories.
- Folder docs: core README.md/ARCHITECTURE.md/TESTS.md; conditional SETUP.md/CHANGELOG.md/SECURITY.md; rare OVERVIEW.md/FAQ.md/DEPENDENCIES.md. Procedures and decisions use their topic folders, with no folder-level RUNBOOK.md or DECISIONS.md.
- Link canonical Notion goals from ROADMAP.md. Separate Personal Goals from Clous Goals and Metrics. Keep templates beside generated content.
- Record problems in Notion or Linear tasks or dated audits. Cite the source near each non-obvious claim.
- REFERENCES.md catalogs links and owner guides; GAPS.md records unresolved understanding.
- Use branch and pull request writeback when authorized; never infer permission to merge or publish.
