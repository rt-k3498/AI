# Decomposition and acceptance

Give functional requirements stable `FR-n` IDs. When revising, retain IDs for surviving requirements and avoid reusing retired IDs for unrelated behavior. Link decisions and evidence to the requirements they affect.

Sequence work into reviewable outcomes with `STEP-n` IDs. For each step, record purpose, affected domain, likely components, dependencies or predecessor steps, requirements addressed, expected output, and completion condition. Favor behavior and boundary changes over one step per file. Put prerequisite work, compatible migration stages, checks and handoffs where they actually belong. Mark unsupported component choices as provisional, and expose cross-repo or approval dependencies before dependent work. For discovery, sequence evidence-gathering and decision deliverables instead of prescribing a solution.

Use stable `AC-n` IDs and observable criteria. State relevant preconditions, action or event, and observable result using Given, When, and Then where useful. Cover the main outcome, material failures, permissions, data and interface effects, compatibility and relevant UI states. For research, acceptance can describe the quality and coverage of the evidence artifact and its exit criteria.

Trace each requirement to one or more steps and acceptance criteria, and each criterion to task-specific verification evidence. Flag criteria that cannot yet be verified or steps that depend on unresolved decisions. Preserve accepted criteria until the user approves material changes.

## Design task-specific tests

Use the applicable `testing.md` or the user's confirmed approach to choose test levels and required checks. Map concrete cases to their acceptance criteria. Cover the primary flow, relevant edge cases and failure paths, and behavior that must stay stable. For bug fixes, plan a regression case that fails with the current behavior and passes after the fix.

For each case, specify whether to add, update, or reuse a test, the likely suite or file where supported by evidence, setup and fixtures, the action or input, and the expected observable result. Include manual checks where applicable. Record relevant commands, environments, CI gates, and the evidence required for completion. Flag evidence gaps and unverified commands.

Place test work in the ordered implementation steps alongside the behavior it covers, including prerequisites and the final verification runs. If the user confirms testing is out of scope, record that decision and document how acceptance will be verified.
