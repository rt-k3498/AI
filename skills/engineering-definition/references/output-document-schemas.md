# Domain document schemas

Start with the domain title and a short purpose and scope. Identify sources of authority where they help resolve ownership or precedence. Group operational rules under useful domain headings. Use the applicable sections below and omit empty sections.

- **Frontend Engineering Standards** — Environment, architecture, components, state ownership, data fetching, forms, routing, styling implementation, accessibility implementation, performance, and security boundaries.
- **Backend Engineering Standards** — Environment, architecture, API contracts, validation, identity and authorization, domain behavior, error handling, integrations, asynchronous work, observability, and performance.
- **Database Engineering Standards** — Environment, schema organization, constraints, keys and relationships, migrations, transactions and concurrency, queries, indexing, access and security, and data lifecycle.
- **UI Design Standards** — Product and audience, design direction, hierarchy, layout, typography, color, components, interaction states, responsive behavior, accessibility, motion and feedback, content, and imagery.

Place applicable rules near their decision context. State who or what they apply to, what future work should do, and any established exceptions or legacy boundaries. Use compact bases such as a stable repository path, the applicable configuration, or explicit user confirmation. Include patterns to avoid only when established. Add an unresolved decisions section only for explicitly deferred items the user wants recorded.

Keep the document operational. Exclude investigation transcripts, exhaustive evidence inventories, speculative architecture, temporary implementation details, generic tutorials, and testing or verification strategies belonging to a testing skill. Cross-link a shared decision when it has a clear owner, such as a UI design requirement and its frontend implementation.

When maintaining a file, read it completely and compare it with current evidence. Preserve valid deliberate decisions and ask before replacing one unless the user supplied the replacement. Apply the smallest accurate update and preserve existing formatting where practical.
