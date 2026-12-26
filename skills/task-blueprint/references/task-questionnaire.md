# Core task questionnaire

Evaluate every area for relevance. Answer from repository evidence or confirmed user intent before asking. Keep the document proportional and omit irrelevant sections.

## Everything must be clear and answered.

- **Identity** — Title, stable ID, requester if known, primary type and secondary characteristics, status, and affected domains.
- **Problem and motivation** — Who is affected, what evidence supports the problem, why it matters, the cost of leaving it untouched, whether the task addresses a symptom, cause, or opportunity, and what outcome creates value.
- **Current and desired behavior** — Active components, entry points, known limitations and workarounds, related tasks, what must remain stable, target actors and triggers, inputs, outputs, side effects, and what users and systems observe.
- **Scope and deliverability** — Included behavior, exclusions, likely services, packages, tables, APIs and screens, unrelated cleanup, backward compatibility, and whether the work is independently deliverable or needs separate tasks.
- **Functional requirements** — For each `FR-n`, establish trigger, preconditions, behavior, result, side effects, failure behavior, and observability where relevant.
- **Quality and constraints** — Assess security, privacy, performance, reliability, availability, accessibility, compatibility, scalability, idempotency, concurrency, auditability, observability, maintainability, localization, and retention. Use established or agreed thresholds.
- **User flows** — Entry and prerequisites, main and alternative paths, cancellation, errors, recovery, completion, and follow-up.
- **System flows** — Initiating event, participating components, sequence and trust boundaries, persistence, external calls, asynchronous work, retries, partial failure, and final state. Use Mermaid only when it improves understanding.
- **Data** — Reads and writes, entities, schema and migrations, ownership and constraints, sensitive fields, old records, backfill, rollback limits, and retention.
- **Interfaces** — Endpoints, events, commands, or messages, inputs and outputs, validation, errors, versioning, consumers, backward compatibility, and external contracts.
- **UI and interaction** — Screens and components, information hierarchy, actions, loading, empty, error, disabled, success and partial states, responsive layout, keyboard and focus, copy, and existing design patterns.
- **Security and authorization** — Actor permissions, identity, ownership and enforcement, untrusted inputs, sensitive data returned or logged, leakage, escalation, redirects, and abuse controls.
- **Edges and failures** — Assess missing and invalid data, duplicates, repeated requests, stale or concurrent updates, timeouts, partial and external failures, retries, cancellation, offline usage, permission changes, deleted resources, size and boundary values, time zones, localization, and ordering. Keep cases that materially affect the task.
- **Dependencies** — Internal components, external services, other tasks, new packages, approvals, credentials and environments, and people or teams that can block work.
- **Compatibility and migration** — Old clients and existing data, transition windows, flags, dual-read or dual-write phases, interface retirement, and rollback limitations.
- **Rollout** — Independent release, flags, staged rollout and first environment, success and failure signals, disable or rollback routes, and communications.
- **Observability** — Logs, metrics, traces, audits, correlation identifiers and failure discovery. Identify sensitive data excluded from telemetry.
- **Verification** — Which existing testing requirements apply, what success and failure paths need task-specific checks, which manual observations are necessary, and what evidence demonstrates completion? Reference existing policy and avoid setting repository-wide requirements.
- **Decomposition and acceptance** — Use [task decomposition](task-decomposition.md) to organize work and define observable checks.
- **Risks and decisions** — Capture impact, likelihood if known, mitigation, detection, and owner where meaningful. Use project-defined risk ratings if they exist. For each unresolved decision, record its ID, evidence, question, recommendation, alternatives, rationale, tradeoffs, status, and user choice when supplied.
