# Review output

Title the response **Task Review** followed by the task ID. Open with the verdict and exact reviewed scope, including material limitations. Keep the task summary and standards consulted compact so findings appear early. List findings in descending priority and omit empty groups or acknowledge them briefly.

For each finding include a stable `REVIEW-n` ID, priority, concise title, relevant requirement, criterion or standard, and exact file and line when available. Describe evidence, impact and likely consequence, concrete recommended correction, and how to verify the correction within authorized checks. For missing behavior, point to the expected integration boundary or relevant task criterion. State confidence when evidence is incomplete. Keep correction suggestions defensive and avoid operational exploit instructions.

After findings, give a compact requirement traceability and acceptance-criteria summary with IDs, implementation evidence, verification evidence, and status. Include checks and results, checks not run and why, scope deviations, and any specific evidence-based positive decisions. Close with residual risks and the recommended next action. Maintain a readable report when some sections have no content.

## Verdict

- **Blocked** when a Must Fix issue makes the implementation unsafe or fundamentally incomplete. Also use for an unresolved prerequisite that prevents a meaningful review, and identify it as a review blocker.
- **Changes Required** when other material Must Fix or Should Fix findings remain.
- **Acceptable with Follow-ups** when no blocking or material findings remain and non-blocking work warrants tracking.
- **Ready Relative to Reviewed Scope** when no material findings are supported and available evidence supports readiness for the stated scope. State exclusions and residual uncertainty. Material missing evidence cannot support a readiness claim. State the exact verification needed and use a limited or blocked review as the evidence warrants.

If there are no material findings, say so. State exact scope, existing and absent applicable standards, checks run and unrun, and remaining uncertainty. Never present unrun checks as passed or absence of findings as universal approval.
