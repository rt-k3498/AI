---
name: e2e-implement
description: Carry a repository task through blueprint definition, implementation, task review, and project maintenance closeout. Use when the user requests the full workflow or asks to resume it from a saved task.
---

# End-to-end implementation

Follow the stages in order, carrying the same task ID, approved scope, acceptance criteria, and verification evidence through each stage. Resolve the sibling skill links relative to this file and follow their applicable references. When resuming, verify which stages already have evidence and start at the first incomplete stage.

## 1. Define the task

Use [complete-task](../complete-task/SKILL.md) in read-only preflight mode to identify project requirements that affect planning, branching, and closeout.

Use [task-blueprint](../task-blueprint/SKILL.md) to define or validate the task. Reuse a selected blueprint when it covers the request. Resolve material scope and readiness decisions using that skill and record the implementation baseline, including any pre-existing changes needed to distinguish task work during review. Save the confirmed blueprint under `.agents/tasks/`. In this combined workflow, the saved blueprint is the handoff to execution. Continue once the task is ready and any actual approval requirements are met.

## 2. Execute the task

Use [task-execute](../task-execute/SKILL.md) with the confirmed task ID. Verify the acceptance criteria and record the execution result in the same blueprint. Preserve evidence of the files, hunks, or commits attributable to this task, including applicable staged, unstaged, and untracked changes. If work is blocked, record the pending items and identify any completed scope that can still be reviewed.

## 3. Review the implementation

Use [task-review](../task-review/SKILL.md) with the exact task ID and the baseline and attributable changes from the previous stages. Keep the review itself read-only. If a Must Fix finding is within the approved implementation scope, return to execution to fix it, refresh the execution result, and re-review the updated scope. Resolve material scope changes with the user before implementing them. Carry unresolved findings and verification gaps into closeout.

## 4. Complete the task

Use [complete-task](../complete-task/SKILL.md) in closeout mode. Pass the task ID, reviewed scope, execution evidence, review verdict, and any blockers. Carry out the final steps through the push to origin when the request authorizes publishing and all gates are met.

Report the task document, execution status, review verdict, and closeout result, including any pending step and its blocker.
