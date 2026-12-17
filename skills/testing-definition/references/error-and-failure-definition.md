# Error and failure definition

Establish the project's terminology and the relationship between an observed condition, a check outcome, a diagnosis, and a gate decision. Determine what counts as a product error and what counts as a failed check. A failure alone does not establish a product defect. Resolve expected behavior using the agreed sources of authority. Ask when requirements, implementation, and tests diverge and authority is unclear.

## Conditions to classify

Assess applicability and ask when evidence cannot classify a material condition.

- Behavior and contracts — incorrect output, missing or unexpected behavior, invalid state, broken invariants, API contract or status mismatch, and incorrect database mutations.
- Execution and concurrency — uncaught exceptions, rejected promises, crashes, timeouts, deadlocks, races, duplicate side effects, broken transactions, resource leaks, and nondeterminism.
- Data and access — data loss, corruption, incorrect authorization, authentication bypass, and sensitive-data exposure.
- Interface and diagnostics — console errors or warnings, failed network requests, unhandled states, layout or responsive defects, inaccessible interactions, visual inconsistency, performance regressions, unexpected logs, tool warnings, and deprecations.

Record relevant errors, warnings, informational observations, and accepted limitations using the project's chosen thresholds and exceptions. A warning triggers a gate only when the project establishes that behavior.

## Classification, severity, and disposition

Check whether the project distinguishes product defects, regressions, test defects, flaky results, environment, infrastructure, dependency, or configuration failures, expected limitations, warnings, and informational observations. Confirm how to classify ambiguous failures and what evidence is required.

If the project uses or wants severity levels, establish their definitions and criteria with the user where evidence is missing. Consider user, data, security, financial, operational, availability, and reputational impact, along with frequency, scope, and recoverability. Use these as discussion dimensions without assigning levels or a severity matrix.

For each applicable category or severity, establish consequences for task completion, merge, and release, escalation requirements, and whether deferral is permitted. Establish who may approve an exception and how accepted known failures and their evidence are recorded. Distinguish what the tooling enforces from what the user expects agents to report or escalate.
