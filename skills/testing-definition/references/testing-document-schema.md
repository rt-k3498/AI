# Testing document schema

Write `.agents/testing.md` as an operational policy titled **Project Testing Standards**. Organize the confirmed rules where agents can find them during planning, execution, and reporting.

- **Purpose, scope, goals, expected behavior** — covered packages and workflows, priorities, sources of authority, and how to resolve disagreements.
- **Risk, required depth, change-to-test requirements** — what changes require which tests, edge cases, manual checks, and exceptions.
- **Error definition and failure classification** — applicable conditions, warnings, severity, blocking criteria, escalation, and deferral authority.
- **Test levels and design** — purposes, boundaries, required behavior, methodology, style, assertions, and any applicable component, API, database, contract, end-to-end, visual, accessibility, performance, or security sections.
- **Doubles, data, environments, and determinism** — dependencies, inputs, isolation, setup, cleanup, and conditions for execution.
- **Commands, CI, coverage, and manual testing** — exact invocations with scope and prerequisites, verification status, gate and artifact requirements, thresholds if established, and manual procedures if required.
- **Reporting, flakiness, maintenance, and completion** — expected evidence, handling failures and skips, ownership and exceptions, and conditions for claiming completion.

State when each rule applies, what it requires, and any confirmed exceptions. Where helpful, cite a stable project path, enforced setting, or the user's decision as a compact basis. Omit irrelevant sections once their applicability is established. Add unresolved decisions only for explicit deferrals the user wants recorded.

Exclude investigation transcripts, exhaustive evidence inventories, generic tutorials, speculative rules, invented thresholds, and architecture or design standards. Record testing requirements at those boundaries without defining the underlying architecture. If the evidence and decisions cannot support meaningful guidance, report the blocker instead of creating filler.

For an update, read the existing file completely and compare it against current evidence. Preserve valid user decisions and still-valid sections. Ask before replacing a deliberate decision unless the user supplied its replacement. Remove obsolete rules only with evidence or user instruction. Make the smallest accurate edit and preserve formatting where practical.
