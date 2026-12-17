# Repository inspection

Start at the project boundary. Use `rg` and `rg --files` where available. Read the root `AGENTS.md` and nested instructions covering likely changes. Read `.agents/project.md` and `.agents/architecture.md` for product scope and module ownership. Identify related work in `.agents/tasks/` without loading unrelated plans.

## Route by affected domain

Identify all applicable domains and record them in the blueprint. Use project documents when present and relevant.

| Domain | Evidence and instructions |
| --- | --- |
| Frontend | `.agents/frontend_engineering.md`, entry points, routes, active components and client flows |
| Backend | `.agents/backend_engineering.md`, handlers, services, API and event contracts |
| Database | `.agents/database_engineering.md`, schemas, migrations, and data ownership |
| UI design | `.agents/ui_design.md`, affected screens, components, tokens, and interaction states |
| Testing | `.agents/testing.md`, representative tests, fixtures and relevant CI gates |
| Project management | `.agents/project_maintenance.md` or existing `.agents/project_management.md`, readiness and repository rules |
| DevOps or infrastructure | `.agents/workflows.md` and applicable infrastructure guidance, build and deployment configuration |
| External integrations, security, documentation | Relevant contracts, trust boundaries, docs, decisions, and ownership guidance |

Trace representative behavior from the entry point through affected components. Check related features, release or environment constraints, build and dependency configuration, and tests when they influence the blueprint. Keep inspection targeted. Distinguish behavior directly observed, user-provided intent, and hypotheses. Treat conflicting evidence as a decision or investigation item. If guidelines are absent, label task-specific recommendations and seek approval. Avoid collecting secrets.

## Capture baseline

In a Git repository, record the repository root path, current branch or detached state, current commit, and whether the working tree was already dirty. Determine the intended baseline branch and exact commit separately from the current checkout. Inspect the remote default only through available authorized read-only evidence. Mark cached or unverified information accordingly. Use read-only Git commands and avoid checkouts, fetches that update refs, or staging. Ask when the baseline is unclear, and preserve the planning snapshot for future review. Record any authorized baseline revision separately.
