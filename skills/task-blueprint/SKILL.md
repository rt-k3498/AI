---
name: task-blueprint
description: Plan or revise repository-aware task blueprints for features, bugs, chores, ideas, refactors, maintenance, migrations, or research. Inspect project standards, recommend options for open decisions, let the user decide, and save confirmed task documents under .agents/tasks/. Excludes implementation and code review.
---

# Task

Use when the user asks to plan, scope, decompose, or prepare a task, formalize an idea, create or revisit a task document, or use the Task skill. Immediate fixes, implementation of an existing plan, quick explanations, review, test execution, commits, and pushes do not activate it on their own.

## Authority

An explicit request to plan or update a task permits writing Markdown only under `.agents/tasks/`, including creating that directory when needed. Inspect everything else read-only. Preserve root `AGENTS.md`, other project guidance, code, tests, configuration, infrastructure, Git state, external issues and pull requests, and remote systems. Automatic selection grants no write authority.

## Workflow

1. Read [task workflow](references/task-workflow.md) to establish the task type and scope, select a status, and handle existing tasks. Follow [repository inspection](references/repository-inspection.md) before asking detailed questions. Read applicable project instructions and capture the Git baseline when available.
2. Read the project's `testing.md` during repository inspection and derive task-specific test coverage from it. If the file is absent, ask the user whether testing should be included and, if so, how to approach it. Follow [repository inspection](references/repository-inspection.md) for locating the policy and handling gaps.
3. Evaluate the [core questionnaire](references/task-questionnaire.md) and read only the relevant parts of [type-specific questions](references/task-type-questionnaires.md). Identify affected domains, established constraints, changes, and gaps. Missing project guidance supplies no standards. Propose task-specific choices for user approval.
4. For every material unresolved decision, use [questioning and recommendations](references/questioning-and-recommendations.md) to present a grounded recommendation, rationale, alternatives and tradeoffs, and a direct question. Batch related decisions and let the user choose. Confirm a safe, unique task ID before saving. Preserve the ID on updates.
5. Use [task decomposition](references/task-decomposition.md) to produce ordered steps and observable acceptance criteria with stable IDs. Include concrete test cases and steps to add, update, or run the applicable tests. Use [task document schema](references/task-document-schema.md) to save `.agents/tasks/<task-id>.md` and preserve prior decisions and review history. Mark only implementation-ready work as `planned`. Use `discovery`, `draft`, or `blocked` as appropriate.
6. Check the saved blueprint against the readiness criteria in the workflow. Report the ID, type, path, status, domains, requirement, acceptance criterion and step counts, testing scope and gates, deferred decisions, and recommended next action. End with the blueprint.
