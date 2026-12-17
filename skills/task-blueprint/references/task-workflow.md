# Task workflow

Summarize the request and classify a primary type and any secondary characteristics. Supported types include feature, bug fix, chore, refactor, technical debt, research, investigation, idea, concept, migration, operational or maintenance change, and documentation change. Ask when classification changes what the user expects to receive. For an immature idea, recommend a bounded discovery, prototype, exploration, or experiment and ask which deliverable the user wants.

Inspect the repository and any existing task before questions. Resolve scope, behavior, constraints, and sequencing through evidence and user decisions. Create a new file or revise the confirmed existing task only after the user confirms the ID. If material decisions are pending and the user wants an interim document, use the appropriate incomplete status and state what remains outstanding.

## Existing task protection

Read the file completely. Preserve its ID, creation date, confirmed decisions, completed implementation notes, and review references. Ask before materially changing accepted scope or criteria. Record explicitly replaced decisions as superseded and connect them to the replacement. Update the `updated` date when making changes. Preserve existing IDs and make the smallest accurate edit.

## Readiness and reporting

- **Planned** means the intended task can be executed. The problem and outcome are clear, scope and non-goals are explicit, affected domains and standards are captured, and material execution decisions are resolved. Requirements, ordered work, and observable acceptance criteria have stable IDs and traceable links.
- **Discovery** means the deliverable is evidence or a decision aid. State the question, method, scope boundary, output, and exit criteria. An implementation design may remain unknown.
- **Draft** means the plan is still being shaped. **Blocked** means a named prerequisite or decision prevents progress. Mark the affected requirements or steps and state who or what can unblock them.

Before marking planned, validate coverage of applicable flows, failure cases, data, interfaces, authorization, compatibility, rollout, risks, and verification. Confirm baseline information where available, file identity, and that any remaining questions were explicitly deferred by the user and do not impede execution. Re-read the saved file and check its IDs, references, and status. Report actual counts and the recommended next action appropriate to the status. Do not begin implementation.

Before marking planned, confirm testing scope is resolved by the applicable policy or the user's decision. Check that required test cases trace to acceptance criteria, that test authoring and execution appear in the ordered work where applicable, and that the blueprint identifies the gates and completion evidence. If the user chose to exclude tests, check that the decision and acceptance verification are recorded.
