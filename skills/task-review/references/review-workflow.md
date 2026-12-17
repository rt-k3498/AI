# Review workflow

After intake, exact scope resolution, and standards routing, inspect the complete selected diff, including renames, deletions, configuration, generated and dependency changes, and test changes. Follow changed behavior through adjacent code, real entry points, callers, data and trust boundaries, integrations, and consumers. Inspect old and new paths when compatibility or regressions matter. Report unavailable artifacts or views as limitations.

Map each requirement and acceptance criterion to concrete implementation evidence and verification evidence. Exercise the applicable questionnaire, challenge consequential ownership, abstraction, state, validation, authorization, atomicity, retries, migrations, compatibility, and requirement interpretation. Explain the expected consequence of a concern. Avoid speculative defects and preferences unsupported by impact or project standards.

Use an internal matrix with item ID, implementation location or behavior, verification evidence, and status. Use **Satisfied**, **Partial**, **Missing**, or **Unclear**. Evaluate every criterion, including negative cases. Code existence alone proves neither correct behavior nor verification. Retain enough detail in the report to identify each requirement and criterion, even when grouping entries that share evidence.

Inspect tests and evidence, then run applicable checks under the authority and standards rules. Record command, reviewed snapshot or environment, and result, or explain why it was not run. Distinguish evidence you observed from evidence the author supplied. A material unverified criterion may limit the verdict without proving an implementation defect.

Check whether additional changes enable safe implementation, are adjacent cleanup, or introduce risky refactors, separate features, or unapproved behavior. Report material scope deviations with their consequences and appropriate priority. Separate missing work from genuine deferrals. End with a scoped verdict and residual risks.
