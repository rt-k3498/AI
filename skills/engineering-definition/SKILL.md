---
name: engineering-definition
description: Configure, audit, or update project documentation for frontend engineering, backend engineering, database engineering, and UI design. Ask the user to resolve unclear decisions and leave defaults unspecified. Excludes implementation and testing tasks.
---

# Engineering Definition

Use for requested project standards, engineering-document audits or updates, repository engineering-guidance setup, and revisiting project engineering decisions. Feature work, bug fixes, refactors, single-interface design or construction, schema changes, endpoint additions, and testing work do not trigger this skill on their own.

## Authority and ownership

The current request must authorize engineering-definition writes. Discovering or loading the skill grants no authority. A findings-only audit is read-only. For configuration or maintenance, write only the confirmed domain files below and the engineering-routing section of root `AGENTS.md`. Preserve other root content and leave all unselected domain documents untouched, including their names and existence. These are the only permitted `.agents/` outputs. Testing policy and procedures are outside scope.

| Domain | Owned document | Read after selection |
| --- | --- | --- |
| Frontend engineering | `.agents/frontend_engineering.md` | [Frontend questionnaire](references/frontend-questionnaire.md) |
| Backend engineering | `.agents/backend_engineering.md` | [Backend questionnaire](references/backend-questionnaire.md) |
| Database engineering | `.agents/database_engineering.md` | [Database questionnaire](references/database-questionnaire.md) |
| UI design | `.agents/ui_design.md` | [UI design questionnaire](references/ui-design-questionnaire.md) |

## Workflow

1. Use the [configuration workflow](references/configuration-workflow.md) for the initial repository scan and selection. For every configuration run, ask the user to confirm the domains after the scan, including when their opening request names them. Wait for the answer before writing.
2. Inspect only the selected domains in depth. Evaluate each selected questionnaire with [evidence and questioning](references/evidence-and-questioning.md). Record rules only when clear and consistent repository evidence, authoritative documentation, enforced configuration, or explicit user decisions establish them. Ask about every material uncertainty or conflict. Generic knowledge may frame options and tradeoffs. It supplies no project defaults.
3. Once decisions are resolved or explicitly deferred, use the [document schemas](references/output-document-schemas.md) to write or minimally update the selected documents. Use [root routing](references/agents-md-routing.md) to create or update the root routing section after the domain documents.
4. Use the completion checks in the configuration workflow. Report the selected scope, files changed, and remaining explicitly deferred decisions. Report incomplete work when a material decision or an evidence-backed document is still missing.
