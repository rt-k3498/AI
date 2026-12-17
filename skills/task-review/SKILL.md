---
name: task-review
description: Review implementation against an exact task ID in .agents/tasks/. Resolve the change range, apply available project standards and testing policy, trace requirements and acceptance evidence, and report Must Fix findings first. Read-only task review for saved blueprints.
---

# Task Review

Use for requests to verify an implementation against a saved task, including explicit Task Review requests. Planning, implementation, fixing findings, general audits, and unrelated code review are outside this skill's scope.

## Intake and authority

Require an exact task ID, optionally ending in `.md`. Use [task resolution](references/task-resolution.md) before reading the blueprint or negotiating a limited review. Accept only a safe basename under `.agents/tasks/`. Never substitute a partial match.

Review is read-only. Inspect files, Git state, diffs, and history. Run safe, authorized non-destructive checks only. Preserve code, tests, task status, project documents, Git history, and external systems. A subsequent request for fixes is a separate implementation action.

## Workflow

1. Read the complete blueprint and validate it with the intake reference. Use [change range resolution](references/change-range-resolution.md) to identify the exact review scope. State it before substantive review. Ask the user to choose when ambiguous.
2. Use [project standards routing](references/project-standards-routing.md) to read root and applicable domain instructions and testing policy. Record missing documents without inventing replacement rules.
3. Follow the [review workflow](references/review-workflow.md) for diff inspection, execution paths, traceability, and checks. Use the [review questionnaire](references/review-questionnaire.md) for applicable behavior and architecture concerns.
4. Apply the [priority model](references/priority-model.md). Report Must Fix, Should Fix, Could Fix, and Won’t Fix Now / Defer in that order. Ground each finding in evidence and explain impact, correction, and how to verify it.
5. Use the [review output schema](references/review-output-schema.md) for the verdict, reviewed scope, findings, traceability, checks, limitations, and next action. Keep unverified claims and actual failures distinct.
