# Evidence and questioning

## Inspect before asking

Use `rg` and `rg --files` where available. Read root and applicable nested instructions, existing testing policy, related project guidance, development docs, and pull request templates. Inspect package and workspace manifests, runner scripts, runner and coverage configuration, setup files, test naming and placement, and representative tests across active packages.

Trace how suites are invoked by local tools, Git hooks, CI workflows, and release gates. Inspect browser and component setup, API, database and contract suites, snapshots, visual and accessibility tooling, load or performance checks, and defensive security scans when present. Review mock servers, fixtures, factories, seeds, test databases, containers, and example environment variables. Use Git history when it helps establish adoption or retirement. Exclude secrets and secret values from documentation and reports.

An unused dependency, isolated test, generated or cached report, abandoned directory, obsolete configuration or script, or unrelated subproject cannot alone establish policy. Check current entry points and enforcement. Distinguish an active CI job from a required merge check and a runner's observed behavior from an intended policy.

## Classify material conclusions

| Status       | Meaning                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Established  | Clear and consistent current evidence, authoritative policy, or enforced project or CI configuration establishes the rule |
| User-decided | The user explicitly supplied or confirmed the rule                                                                        |
| Unclear      | Evidence is missing, ambiguous, or too weak to establish the rule                                                         |
| Conflicting  | Current sources point to incompatible rules                                                                               |

Investigate conflicts for recency, prevalence, enforcement, documented authority, active use, package and environment scope, legacy or generated usage, abandoned work, and deliberate replacement. Different settings may be valid for different suites. If intended applicability or precedence remains uncertain, ask the user.

## Ask and verify

Batch related material decisions. For each question, name the decision, give the concrete evidence and gap, and explain what changes based on the answer. Offer concise, unselected options when helpful, allow a different answer or explicit deferral, and follow any new evidence the user provides. Skip questions answered by strong evidence. Determine irrelevance from evidence or scope confirmation, including for a missing test level or a disputed warning. Keep unsupported rules out of the policy.

Derive commands from current entry points or user-confirmed workflows. Check the working directory, toolchain, arguments, required services, and side effects. Run safe local commands only when relevant and practical. Avoid commands that could affect production or require destructive operations, privileged access, or unavailable prerequisites. Mark a command **unverified** beside it if it could not be run successfully in the documented context and give the reason. Static inspection and help output support only the behavior they actually establish.

## Everything must be clear and answered.
