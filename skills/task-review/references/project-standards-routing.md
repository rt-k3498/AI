# Project standards routing

Read root `AGENTS.md` when present and applicable nested instructions for the paths in scope. Use task metadata and actual changed behavior to select all relevant documents. Read `.agents/project.md`, `.agents/architecture.md`, and `.agents/workflows.md` for scope, ownership, and operational context where applicable.

| Domain | Document and review concerns |
| --- | --- |
| Frontend | `.agents/frontend_engineering.md` for architecture, components, state, fetching, forms, routing, styling, accessibility implementation, performance, security, and prohibited patterns |
| Backend | `.agents/backend_engineering.md` for dependency direction, business logic, contracts, validation, authentication and authorization, errors, integrations, jobs, observability, and performance |
| Database | `.agents/database_engineering.md` for schemas, types, keys and relationships, migrations, transactions, concurrency, queries and indexes, security, and lifecycle |
| UI design | `.agents/ui_design.md` for product direction, hierarchy, layout, typography, color, consistency, responsive and interaction states, accessibility, motion, copy, icons, and imagery |
| Repository workflow | `.agents/project_maintenance.md` or the existing `.agents/project_management.md` for applicable branch, commit, review, or promotion rules |

Read `.agents/testing.md` whenever present. Identify applicable checks and compare tests and supplied evidence to policy. Inspect command side effects before running. Ask first for expensive checks, external infrastructure, cost, shared-state mutation, or live environments. Use a clearly identified compatible snapshot and report skipped, unavailable, or unrun checks with their reasons. Existing CI and supplied evidence must be attributed to their sources and reviewed revisions.

List documents consulted and relevant absent documents. Missing standards supply no rules and are not findings by themselves. If testing policy is absent, review representative existing tests and task-specific criteria. Continue general correctness, defensive security, and task compliance review.
