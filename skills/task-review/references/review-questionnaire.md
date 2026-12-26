# Review questionnaire

Apply relevant groups to the diff and surrounding behavior. Use evidence to test assumptions.

## Everything must be clear and answered.

- **Scope** — Is required work missing? Are non-goals violated? Can changes, refactors, dependencies, and generated artifacts be attributed and justified? Is any behavior change unapproved?
- **Correctness** — Do entry points produce the requested results and side effects? Are state transitions, ordering, calculations, absent and optional values, invalid states, retries, and repeated actions handled?
- **Failure handling** — What happens at each dependency boundary or after partial completion? Are errors surfaced at the right layer? Can state become inconsistent? Are retryability, cleanup, recovery, and observability adequate?
- **Security and authorization** — Is identity required as expected and authorization enforced at a trusted boundary? Are ownership and tenant isolation preserved? Are untrusted inputs, redirects, URLs, and paths constrained? Can sensitive data leak through responses or logs? Are repeated operations controlled?
- **Data and migrations** — Do types, constraints, transactions, and concurrency protect existing data and invariants? Are destructive changes explicit? Are queries bounded and indexes justified? Are deletion, retention, migration order, and rollback coherent?
- **APIs and integrations** — Do inputs, outputs, status codes, and errors honor contracts and consumers? Are timeouts, retries, duplicates, external responses, and partial failures handled safely?
- **Frontend** — Are state ownership, data freshness, forms, repeated submissions, navigation, input checks, responsive behavior, and accessibility mechanics correct? Are loading, empty, error, success, disabled, and partial states implemented as applicable?
- **UI design** — Does hierarchy, layout, component use, and content match intent? Are interaction states clear, focus visible, keyboard access usable, and small-screen behavior intact? Are new patterns approved where required?
- **Performance** — Is work bounded? Consider loops, reads, request fan-out, concurrency, N+1 calls, repeated expensive work, memory use, large datasets, and invalid caching or batching assumptions. Is added optimization complexity justified?
- **Maintainability** — Do boundaries and abstractions match real responsibilities? Are behavior and dependencies clear? Can duplication drift? Are names accurate, comments tied to constraints, and obsolete code removed where within scope?
- **Compatibility and rollout** — Can old clients and new code coexist as required? Are flags, migrations, environment assumptions, disable paths, and rollback practical?
- **Verification** — Does evidence cover every acceptance criterion, including meaningful negative paths? Do assertions verify behavior? Which checks actually ran, what failed or warned, and what manual, visual, migration, or environment evidence remains unavailable?
