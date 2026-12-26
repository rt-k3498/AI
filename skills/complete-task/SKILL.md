---
name: complete-task
description: Close out a verified repository task using the project's maintenance policy, including applicable final checks, commits, and pushing the task to origin. Also use for a read-only policy preflight within e2e-implement.
---

# Complete a task

## Locate the policy

Read applicable repository instructions and follow root `AGENTS.md` routing to the project's maintenance policy. Without routing, check for `project_maintainence.md` and the standard `.agents/project_maintenance.md` in the target repository. If the policy is missing or applicable sources materially conflict, report the gap and resolve it before any affected action. Use [Git safety and authority](../project-maintenance-definition/references/git-safety-and-authority.md) when inspecting Git or determining what actions are authorized.

When called for preflight, return relevant intake, branch, and completion requirements for planning. Keep preflight read-only and leave publishing for closeout.

## Close out and push

1. Identify the completed task and its exact change scope from the caller, saved blueprint, or execution and review evidence. Inspect the current branch, HEAD, working tree, index, and outgoing commits. Reconcile them with the task baseline and any prior closeout attempts.
2. Follow the policy's applicable final steps in order. Check required acceptance evidence, tests, review findings, approvals, and branch rules against the snapshot to be pushed. Complete authorized checks and resolve recoverable failures. Preserve unrelated staged, unstaged, and untracked work. If the task cannot be isolated or a required gate remains unmet, report the blocker before publishing.
3. Stage only authorized task changes and commit them as required by the policy. Reuse an existing task commit when it already contains the verified changes. Inspect the outgoing range, the configured `origin` URL, and the destination ref. Confirm that the push would publish the intended changes to the policy-approved branch. If the policy names a different remote or the destination is ambiguous, resolve the target before pushing.
4. Push the intended ref to `origin` when the user's request authorizes publishing and project requirements are met. A request to complete a task using this skill includes the policy-required commit and push, subject to any separate operation-specific approval. When called by another skill, carry forward the parent request's authorization. If a push is rejected, diagnose the cause and retry only after an authorized resolution. A push request grants no authority to force-push, discard work, merge, release, or deploy.
5. Verify the destination ref contains the intended task commit and complete any authorized post-push steps in the policy. Report the task, checks, commit, and remote branch, or state the exact pending step and blocker.
