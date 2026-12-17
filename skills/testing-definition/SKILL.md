---
name: testing-definition
description: Define, audit, or update repository testing policy. Inspect project evidence and ask about unclear decisions without assuming defaults. For authorized updates, maintain .agents/testing.md and root AGENTS.md testing guidance. Excludes ordinary test execution, debugging, and implementation.
---

# Testing Definition

Use when asked to establish or revisit what to test, testing goals, procedures, methodology, depth, error and failure definitions, gates, or completion evidence. Also use for audits and maintenance of existing project testing policy. Feature work, bug fixes, writing or debugging individual tests, running suites, and ordinary pull request reviews do not activate this skill on their own.

## Authority

Automatic selection or loading grants no write authority. An explicit request to define or update testing policy permits changes only to `.agents/testing.md` and the testing-guidance section of root `AGENTS.md`, creating those files if needed. A findings-only audit is read-only. Preserve unrelated root content and all other `.agents/` files, including engineering-domain documents. Read relevant project and engineering guidance for context. Leave architecture, UI standards, production deployment, repository management, and general coding style outside the policy.

## Workflow

1. Read [configuration workflow](references/configuration-workflow.md) to select audit or configuration mode. Use [evidence and questioning](references/evidence-and-questioning.md) for the initial repository scan. Inspect before asking. Summarize detected testing evidence and confirm intended project and testing scope for configuration.
2. Evaluate the full [testing questionnaire](references/testing-questionnaire.md) against that scope. Read [error and failure definition](references/error-and-failure-definition.md) when evaluating what counts as an error, interpreting failures, or establishing severity and gates. Classify every material conclusion as established, user-decided, unclear, or conflicting.
3. Ground rules in clear, consistent repository evidence, authoritative project documentation, enforced configuration or CI, or explicit user decisions. Investigate ambiguities and batch questions about every remaining material gap or conflict. Generic testing knowledge can explain options and risks. It supplies no project defaults. Wait for resolution or explicit deferral before writing. Include deferred decisions only at the user's request.
4. For authorized edits, use the [testing document schema](references/testing-document-schema.md) to create or update the policy, then [root routing](references/agents-md-routing.md) to maintain its entry in `AGENTS.md`. Verify documented commands when safe and mark unverified commands with a reason.
5. Apply the completion checks in the configuration workflow. Report the scope, changes or audit findings, command verification status, and explicit deferrals. Identify incomplete work when evidence or decisions still prevent an actionable policy.
