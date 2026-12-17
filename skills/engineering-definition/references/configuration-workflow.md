# Configuration workflow

## Identify scope and confirm selection

Find the repository root, read root and applicable nested instructions, and note existing domain documents and working-tree edits. Use a lightweight path and manifest scan with `rg --files` where available. Look for application entry points, service manifests, schema or migration paths, and design-system or token paths. Treat this scan as evidence of relevance only.

For each configuration run, give one short evidence line per area or say “not detected.” Ask the user which areas to define or update:

1. Frontend engineering
2. Backend engineering
3. Database engineering
4. UI design
5. All relevant areas

Accept names, numbers, and exclusions. For “all relevant areas,” identify the exact detected set in the question so the user can confirm it or correct omissions. Confirm any ambiguous answer. Even when the initial request implies a scope, get confirmation after the scan. Do not choose an area for the user. For a findings-only audit, inspect the requested scope and report findings. Obtain selection confirmation before any transition to configuration.

## Complete the configuration

- Confirm the user selected the domains, only those domains received in-depth inspection, and every selected questionnaire was evaluated.
- Confirm every material unclear or conflicting decision was asked and resolved or explicitly deferred. If a user declines to decide, include the unresolved item only at their request. Otherwise omit it.
- Confirm each selected domain has a meaningful, grounded document. If a selected document already satisfies the task, report that it was verified and preserve its content. If evidence and decisions cannot support substantive content, report the domain as incomplete and skip empty or filler output.
- Review the resulting diff or compare with the pre-edit snapshot. Confirm the only changes are the selected domain files and root engineering routing, with unselected files and unrelated root content preserved. Confirm the root exists and its engineering routes cover exactly the existing domain files.
- Read the resulting guidance for invented preferences, generic filler, and testing content. Reporting files alone does not establish completion. Summarize changes, explicit deferrals, and any remaining blocker.
