# Configuration workflow

Determine whether the user requests findings or a project policy change. Identify the repositories and workflow areas in scope. Scan before asking detailed questions. Summarize repository topology, authoritative remote, remote default, integration and production roles, environments, naming and commit patterns, review flow, required checks, releases, and the task system. Give short evidence for observed findings. Label unknowns and unavailable remote configuration.

Evaluate all questionnaire topics against the agreed scope. Confirm ambiguous scope after the scan. For audits, provide grounded findings, discrepancies, and suggested decisions or edits. Obtain authorization before moving from findings to policy edits.

## Completion checks

- Confirm local inspection, available authorized remote inspection, questionnaire evaluation, and focused questions for every material unknown or conflict. Unavailable material remote facts require a question. Verify that remaining uncertainty is explicitly deferred and no preferences were invented.
- Check that workflow guidance establishes task intake and readiness, feature starting point, main integration and production roles, environment names and mappings, commit scope and specificity, any grounded size limits, push authority and pre-push checks, review and merge requirements, and required approvals. Make confirmed absence explicit where it affects the workflow.
- Distinguish implemented, committed, pushed, ready for review, merged, released, deployed, and fully complete. Check the required evidence and blockers for each applicable state.
- Read the final policy for operational specificity and accuracy. Report incomplete requirements if a deferral leaves a necessary workflow undefined. File existence alone is insufficient.
- Compare only the changes made by this run with the pre-edit state. Confirm root `AGENTS.md` links to the existing policy, unrelated root content is preserved, and the only writes are to the policy and authorized root section. Report the result, remote inspection limits, and material deferrals.
