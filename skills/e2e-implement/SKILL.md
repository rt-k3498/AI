---
name: e2e-implement
description: Carry a repository task through blueprint definition, implementation, task review, and project maintenance closeout. Use when the user requests the full workflow or asks to resume it from a saved task.
---

# End-to-end implementation

Follow the stages in order, carrying the same task ID, approved scope, acceptance criteria, and verification evidence through each stage. Resolve the sibling skill links relative to this file and follow their applicable references. When resuming, verify which stages already have evidence and start at the first incomplete stage.

## 1. Define the task

Read applicable repository instructions and locate the project's maintenance policy through root `AGENTS.md`. If it does not route to a policy, look for `project_maintainence.md` and the standard `.agents/project_maintenance.md` in the target repository. Read the policy now so intake, branching, and any prerequisites can inform the blueprint. If both files apply and materially disagree, resolve the conflict before the affected action. If no policy exists, report the gap and continue with authorized work whose requirements are established.

Use [task-blueprint](../task-blueprint/SKILL.md) to define or validate the task. Reuse a selected blueprint when it covers the request. Resolve material scope and readiness decisions using that skill and record the implementation baseline, including any pre-existing changes needed to distinguish task work during review. Save the confirmed blueprint under `.agents/tasks/`. In this combined workflow, the saved blueprint is the handoff to execution. Continue once the task is ready and any actual approval requirements are met.

## 2. Execute the task

Use [task-execute](../task-execute/SKILL.md) with the confirmed task ID. Verify the acceptance criteria and record the execution result in the same blueprint. Preserve evidence of the files, hunks, or commits attributable to this task, including applicable staged, unstaged, and untracked changes. If work is blocked, record the pending items and identify any completed scope that can still be reviewed.

## 3. Review the implementation

Use [task-review](../task-review/SKILL.md) with the exact task ID and the baseline and attributable changes from the previous stages. Keep the review itself read-only. If a Must Fix finding is within the approved implementation scope, return to execution to fix it, refresh the execution result, and re-review the updated scope. Resolve material scope changes with the user before implementing them. Carry unresolved findings and verification gaps into closeout.

## 4. Apply project maintenance policy

Return to the maintenance policy located in stage 1. Check the applicable closeout requirements against the execution evidence and review verdict. Carry out authorized actions whose policy gates are satisfied. Planning, implementation, and review authorization does not by itself authorize Git mutations, external updates, merges, releases, or deployments. Use the [maintenance authority guidance](../project-maintenance-definition/references/git-safety-and-authority.md) to check action boundaries. If the user also requests a policy definition or update, use [project-maintenance-definition](../project-maintenance-definition/SKILL.md) for that work.

Report the task document and execution status, review verdict and outstanding findings, and completed or pending maintenance actions. Identify the specific gate, missing policy, or authorization for any pending action.
