# Fix-oriented MoSCoW

Assign each finding one priority based on effect and evidence.

| Priority | Use when |
| --- | --- |
| **Must Fix** | Incorrect or missing required behavior, violated acceptance criteria, security or authorization defects, unsafe data changes, broken migrations or contracts, serious concurrency or retry defects, unsafe releases, or materially unsafe violations of required standards block acceptance |
| **Should Fix** | Important failure, reliability, edge case, observability, performance, maintainability, or standards issues should normally be addressed before merge |
| **Could Fix** | A grounded local simplification, clarity or consistency improvement, minor UX issue, or nonessential defensive measure benefits the change without blocking acceptance |
| **Won’t Fix Now / Defer** | A valid concern is outside scope, accepted, requires a separate decision, or belongs in follow-up work |

Fix difficulty does not reduce severity. Distinguish an observed defect from an unverified risk or a question. Do not manufacture findings or report style preferences without evidence of a standard or material consequence.

Order findings by priority, then by security and data impact, correctness, task-completion impact, reliability, compatibility, performance, maintainability, and polish.
