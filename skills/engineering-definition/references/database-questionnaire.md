# Database engineering questionnaire

Evaluate these topics for each selected database or schema. Trace schema definitions, migrations, runtime access paths, and deployment ownership.

## Everything must be clear and answered.

- **Environment** — Which engines, hosted services, environments, schemas, clients, ORMs, and migration tools are active? Which applications access each database, what controls the schema, and who or what may change it?
- **Schema organization** — How are tables, views, functions, triggers, and other objects organized? What names and types apply? How are timestamps, money, identifiers, statuses, and structured values represented? When are semi-structured types appropriate and which patterns are avoided?
- **Constraints and invariants** — Which rules belong in the database or application? How are required values, uniqueness, valid ranges, and valid states enforced? When are checks, triggers, generated columns, or functions used?
- **Keys and relationships** — What key strategies and foreign-key rules apply? What update and delete behavior is expected? When may relationships be nullable? How are relationship cardinalities, ownership, and tenancy represented?
- **Migrations** — How are changes created and applied? May applied migrations be edited? What compatibility rules govern breaking changes, renames, type changes, and table replacements? How are backfills, long locks, destructive change authorization, and rollback handled?
- **Transactions and concurrency** — Which operations are transactional and where are the boundaries? What isolation is expected? How are races, lost updates, and duplicate writes prevented? When are optimistic concurrency, pessimistic concurrency, or advisory, row, and table locks used? How are retries handled?
- **Query design** — Where do queries live, and when are raw SQL, builders, ORMs, or stored logic used? How are complex queries, joins, aggregations, pagination, large results, and unbounded reads handled? Which patterns are avoided?
- **Indexing and performance** — What workloads and evidence justify current and new indexes? How are plans inspected, composite and partial indexes chosen, and write and storage costs weighed against reads? Which workload assumptions remain unclear?
- **Access and security** — Which roles and service identities exist, which clients have privileged or bypass access, and when is elevated authority required? Where are row-level security and other access rules enforced? How are user and tenant boundaries and connection credentials managed?
- **Data lifecycle** — When are records deleted, archived, anonymized, or retained? How are audit fields, sensitive-data classification, retention, backups, and recovery handled? How are seed, development, staging, and production data separated? Who owns the schema and data?
