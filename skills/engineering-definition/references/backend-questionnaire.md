# Backend engineering questionnaire

Evaluate these topics per selected backend service. Follow active transport entry points through business logic to persistence and integration boundaries.

## Everything must be clear and answered.

- **Environment** — Which services, languages, runtimes, frameworks, deployment models, and protocols exist? Is the architecture monolithic, modular, service-oriented, serverless, event-driven, or mixed? Which modules exemplify the current approach?
- **Architecture** — Where do transport, application, domain, and infrastructure concerns belong? What dependency directions and access to persistence or SDKs are allowed? When are services, repositories, adapters, use cases, and domain models used? How are dependencies provided? Which patterns are current, legacy, or prohibited?
- **API design** — Which API styles and contract sources are authoritative? How are routes, operations, inputs, outputs, filtering, sorting, and pagination structured? What status codes, envelopes, and external errors apply? How are versioning, compatibility, uploads, streaming, and long-running operations handled?
- **Validation** — Which inputs are untrusted and where are requests, environment values, and external responses validated? Which schema systems apply? What invariants may downstream modules assume and how are failures represented?
- **Identity and access** — Where are authentication and authorization performed? How are user and service identities, ownership, roles, scopes, and permissions represented? What operations need explicit checks and which authorization rules are centralized?
- **Domain behavior** — Where are invariants enforced and expected failures represented? How are operations and state transitions divided? What must be atomic, how are duplicates handled, and which operations require idempotency?
- **Error handling** — How are domain, validation, infrastructure, and unexpected errors distinguished? Where are errors caught and translated, how are causes retained, what may be exposed, and how are retryable errors and partial failures represented?
- **External integrations** — How are third-party clients isolated and configured? What rules govern timeouts, retries, rate limits, partial failures, webhook authentication and deduplication, integration identifiers and metadata, recovery, and reconciliation?
- **Asynchronous work** — How are jobs, queues, events, and schedules represented? What delivery, ordering, retry, and duplicate-execution guarantees apply? Where is state tracked and how are poison messages and failed workflows handled?
- **Observability** — Which logging, tracing, metrics, and audit systems apply? Which operations emit structured events? How are identifiers propagated, where are errors logged, what data is excluded, and how are business events distinguished from diagnostics?
- **Performance** — Which latency, throughput, concurrency, and resource requirements exist? How are unbounded work, N+1 calls, and concurrency controlled? When are batching and caching appropriate, and which optimizations need measurement?
