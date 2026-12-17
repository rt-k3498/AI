# Project-maintenance document schema

Write `.agents/project_maintenance.md` as operational guidance titled **Project and Repository Maintenance**. Organize confirmed decisions under applicable headings.

- **Scope, authority, topology** — repositories, remotes, rule sources, ownership, and precedence.
- **Task intake, readiness, decomposition, starting work** — where tasks live, required information and approvals, base branch, readiness and split criteria.
- **Branch roles, naming, environments, promotion** — branch and tag roles, lifetimes, environment names and access boundaries, triggers, gates, and authorized promotion.
- **Staging and commits** — scope, atomicity, size, messages, signing, and pre-commit review.
- **Synchronization and pushes** — update and conflict policy, destination, authorization, pre-push gates, remote consequences, and reporting.
- **Review, merge, and reaching main** — request format, review and checks, strategy, integration path, and exceptions.
- **Releases, hotfixes, and recovery** — versions, artifacts, approvals, back-merges, reverts, rollback authority, and evidence.
- **Repository hygiene, coordination, and safety** — dependencies, generated files, large files, package scope, parallel work, operation-specific approval, and blockers.
- **Completion and reporting** — state distinctions, required evidence at each stage, and authorized risk acceptance.

Make rules specific about when they apply, target branch, remote, environment or task system, actor, required approval, and exceptions. Cite meaningful evidence or explicit user decisions. Omit irrelevant sections once applicability is established. Include unresolved decisions only at the user's request after explicit deferral. Avoid transcripts, generic tutorials, speculative requirements, or invented numbers.

Reference `.agents/testing.md` for detailed procedures if present. Specify which checks are required at each repository stage and what their results mean. Describe promotion and rollback in repository terms and leave infrastructure procedures to their own guidance.

For updates, read the entire policy and compare it with current local and accessible remote evidence. Keep valid deliberate decisions. Ask before replacing one unless the user explicitly specified its replacement. Remove stale material only with evidence or instruction and make the smallest accurate edit.
