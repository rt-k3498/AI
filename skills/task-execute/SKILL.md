---
name: task-execute
description: Execute or resume a user-selected task blueprint from .agents/tasks/ and record a concise Done or Pending table at the bottom of that same file. Use for requests to carry out saved tasks. Excludes task planning and ordinary coding requests without a saved blueprint.
---

# Execute a saved task

## Locate and read the task

- Resolve the user-selected Markdown file by path or task ID under the target repository's `.agents/tasks/`. Confirm the resolved file stays in that directory. Ask which task to run if the selection is missing or ambiguous.
- Read the entire blueprint, including approved decisions, open questions, requirements, steps, acceptance criteria, verification, review baseline, and any prior execution result. Read root and applicable nested `AGENTS.md` files and the project guidance relevant to the affected domains.
- Inspect the current repository and any existing changes against the task's baseline. Preserve user work. Treat recorded branches and commits as evidence for inspection and review. Branch changes and other Git operations still require the applicable authorization.

## Execute and verify

- Follow the task's ordered steps, scope, and confirmed decisions. Carry out routine in-scope work autonomously, including resolving implementation details, diagnosing failures, and safely retrying where useful. On a resumed task, verify what is already complete before repeating work.
- For a discovery task, carry out the agreed investigation and deliver its stated evidence. For draft or blocked work, proceed on clearly authorized independent steps and ask only when a missing decision, authority, or prerequisite blocks dependent work. Do not reinterpret pending proposals as acceptance criteria or expand accepted scope.
- Use project testing guidance and the blueprint's verification requirements. Check observable acceptance criteria, including applicable failure cases, and inspect the final changes for unrelated edits. Continue until the deliverable is verified or a concrete blocker prevents further progress.
- The request to execute authorizes in-scope work and the execution footer in the selected task file, subject to project instructions and workspace permissions. The blueprint itself grants no additional authority for destructive operations, external mutations, commits, pushes, or deployments. Preserve unrelated task files and protected project documentation.

## Record the result

At the very bottom of the same task file, add or refresh a single `## Execution result` table. Re-read the file before writing to preserve concurrent edits and keep the blueprint, metadata, decisions, and prior review notes intact. Use the footer as the execution status.

| Status | Summary |
| --- | --- |
| Done | Brief deliverable and verification evidence |

Use **Done** only when all required work and checks are complete. Otherwise use **Pending** and name the remaining item or blocker. Include the affected step or acceptance criterion ID when useful. Use one short row per distinct pending item and omit routine logs. If task-file permissions prevent recording the result, report that explicitly along with the result.
