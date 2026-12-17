# Configuration workflow

## Establish scope

Identify whether the user wants an audit or a policy change. Start with a repository scan in both modes. Inspect representative current tests and the path that invokes them. Record evidence by package or application so settings from one subproject do not become repository-wide policy.

Summarize unit, integration, frontend/component, backend/API, database, contract, end-to-end, visual, accessibility, performance, and security evidence. Use brief paths or entry points and say “not detected” where appropriate. Detection establishes presence, while intended future scope requires confirmation. Undetected areas may still be wanted.

For a configuration run, ask the user to confirm which parts of the project and which testing areas the policy should cover. Reflect any scope named in the opening request, then confirm it after the scan. For an audit, report findings for the requested scope and clarify material ambiguities. Obtain scope confirmation before any transition from audit to configuration.

## Complete the work

- Confirm repository inspection, user-confirmed scope for configuration, and evaluation of the full questionnaire. Track why a topic is out of scope when its applicability could affect policy.
- Confirm all material gaps and conflicts were asked and then resolved or explicitly deferred. Include deferred items in the policy only if requested. Identify any deferrals that prevent an actionable policy and report the affected requirements as incomplete.
- Check that applicable error and failure definitions, required levels and depth, procedures, gates, and completion evidence are actionable. Confirm every documented command is verified in the applicable context or clearly marked unverified.
- Review the final diff or compare with the pre-edit content. Confirm that root `AGENTS.md` links to the existing policy, unrelated sections are intact, and no other files were changed by this run.
- Report scope, files created or updated, verification results, and explicit deferrals. For an audit, report supported findings with the relevant evidence and proposed decisions or corrections. File existence alone does not establish completion.
