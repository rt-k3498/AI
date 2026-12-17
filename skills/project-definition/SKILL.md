---
name: project-definition
description: Define, audit, or maintain a project's purpose, deliverables, system structure, and module responsibilities in root AGENTS.md and project, architecture, and decision docs. Use for explicit project-definition work. Excludes ordinary implementation and specialist policy setup.
---

# Project Definition

Establish what the project makes, who or what it serves, what the repository contains, how the system is divided, and where each capability and responsibility belongs. Use for requested project setup, documentation audits, or maintenance of the project definition.

## Authority and ownership

Use root `AGENTS.md` as the project-level entry point. This skill owns its project-definition content and the documentation below. Preserve existing specialist guidance and unrelated root sections.

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Project overview, stack, system map, key invariants, essential commands, and routing |
| `.agents/project.md` | Purpose, audiences, deliverables, capability scope, and domain language |
| `.agents/architecture.md` | System boundaries, module responsibilities, capability placement, and representative flows |
| `.agents/decisions/` | Durable records of actual architectural decisions when useful |

`AGENTS.md` and `.agents/**` are read-only during ordinary development. Write only when the current user request authorizes changes to those files or includes project-definition maintenance. Loading the skill, finding stale guidance, or doing implementation work grants no write authority. A findings-only audit is read-only. During ordinary work, report discrepancies and recommend the specific documentation correction. Include this policy in the root instructions.

Keep `.agents/` documentation-only. Create useful Markdown files within the owned scope and omit placeholders, empty files, unnecessary directories, scripts, and code templates. Read and link existing specialist guidance where applicable. Engineering standards, testing policy, and repository-management policy belong to their own documents.

## Workflow

1. Identify the project and repository boundary. Read [evidence and verification](references/evidence.md) for the initial scan and command verification. Inspect before drafting conclusions or asking detailed questions.
2. Evaluate the [project and architecture questionnaire](references/project-questionnaire.md). Classify claims as observed, user-provided, or inferred. Ask focused questions only when evidence cannot resolve a material gap or conflict. Separate current implementation from confirmed intent and report remaining uncertainty.
3. Use [document schemas](references/documents.md) to draft or update the root and detail documents. Read [decision records](references/decisions.md) when deciding whether to preserve or update an architectural decision. Verify essential commands where safe and practical and mark unverified commands with their reasons. Never record secrets or secret values.
4. Validate the result against the schemas and the final diff. Confirm that readers can locate a capability's entry point, responsible module, and relevant boundary, that routes resolve, and that only authorized content changed. Report documents created or updated, command verification, and material unknowns with the evidence or decision needed to resolve them.
