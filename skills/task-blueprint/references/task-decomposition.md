# Decomposition and acceptance

Give functional requirements stable `FR-n` IDs. When revising, retain IDs for surviving requirements and avoid reusing retired IDs for unrelated behavior. Link decisions and evidence to the requirements they affect.

Sequence work into reviewable outcomes with `STEP-n` IDs. For each step, record purpose, affected domain, likely components, dependencies or predecessor steps, requirements addressed, expected output, and completion condition. Favor behavior and boundary changes over one step per file. Put prerequisite work, compatible migration stages, checks and handoffs where they actually belong. Mark unsupported component choices as provisional, and expose cross-repo or approval dependencies before dependent work. For discovery, sequence evidence-gathering and decision deliverables instead of prescribing a solution.

Use stable `AC-n` IDs and observable criteria. State relevant preconditions, action or event, and observable result using Given, When, and Then where useful. Cover the main outcome, material failures, permissions, data and interface effects, compatibility and relevant UI states. For research, acceptance can describe the quality and coverage of the evidence artifact and its exit criteria.

Trace each requirement to one or more steps and acceptance criteria, and each criterion to task-specific verification evidence. Consult existing testing guidance for method and gates. Flag criteria that cannot yet be verified or steps that depend on unresolved decisions. Preserve accepted criteria until the user approves material changes.
