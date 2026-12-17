---
name: project-maintenance-definition
description: Define, audit, or update project-specific task, Git, review, promotion, and release policy. Inspect local and available remote evidence read-only, then ask about unclear decisions without assuming defaults. Authorized updates cover .agents/project_maintenance.md and root AGENTS.md routing. Excludes ordinary Git operations and remote mutations.
---

# Project Maintenance Definition

Use for requested definitions, audits, or updates to project work intake, task readiness, feature initiation, branching, commits, pushes, reviews, merging, environments, promotion, and releases. Requests to implement, review code, run tests, commit, push, open a pull request, merge, or deploy do not activate this skill on their own.

## Authority

Automatic selection or loading grants no permission. An explicit request to define or update policy authorizes edits only to `.agents/project_maintenance.md` and the project-maintenance section of root `AGENTS.md`, creating them if needed. A findings-only audit is read-only. Preserve unrelated root content and every other `.agents/` file. Read applicable project, architecture, workflow, engineering, and testing documents for context.

Policy discovery is read-only locally and remotely. Any actual repository, task system, or deployment mutation requires a separate user request and the authority appropriate to the action. Read [Git safety and authority](references/git-safety-and-authority.md) before using Git or remote tooling and when documenting approval boundaries. Document when checks must run and route to existing testing policy for procedure. Cover promotion rules and leave technical deployment procedures to infrastructure guidance.

## Workflow

1. Read [configuration workflow](references/configuration-workflow.md) to establish audit or configuration scope. Use [repository inspection](references/repository-inspection.md) to inspect local and available authorized remote evidence before asking questions, then summarize observed findings.
2. Evaluate the full [project-maintenance questionnaire](references/project-maintenance-questionnaire.md). Use [evidence and questioning](references/evidence-and-questioning.md) to classify material conclusions as established, user-decided, unclear, or conflicting. Write rules only from clear and consistent evidence, authoritative project documentation, enforced configuration, or an explicit user decision. Ask about every material gap or remaining conflict, including unavailable remote facts. Generic knowledge can explain options and risks. It supplies no defaults.
3. Once decisions are resolved or explicitly deferred, use the [policy schema](references/project-maintenance-document-schema.md) to write or minimally update the policy, then use [root routing](references/agents-md-routing.md) to maintain its root entry. Include unresolved decisions only at the user's request.
4. Apply the completion checks in the configuration workflow. Report changed files or audit findings, remote evidence limitations, and explicitly deferred decisions. Identify incomplete work when missing decisions prevent actionable guidance.
