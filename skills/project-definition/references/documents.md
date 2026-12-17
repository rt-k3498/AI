# Project definition document schemas

## Root AGENTS.md

Read the full file before editing. Keep useful instructions and specialist sections intact. If absent, create it as the project entry point. Cover the following at repository level.

- **Project purpose** — What the project makes, what problem it solves, who or what uses it, and the boundary of this repository.
- **Stack and system overview** — Core languages, frameworks, runtimes, stores, and tooling. Name the actual apps, services, jobs, libraries, or modules and summarize their relationships, including whether they share a deployable.
- **Repository map** — Key paths, their responsibilities, and where to start for common changes. Point to nested instructions where present.
- **Invariants** — The rules that cross module boundaries, such as ownership of writes, access checks, or dependency direction. Name where each consequential rule is enforced.
- **Commands and verification** — Essential entry points, working directories, prerequisites, and baseline checks. Link detailed specialist policies when available. Mark unverified commands with the reason.
- **Documentation routing and protection** — Link only existing documents and give each link a task cue. Include the protection policy from the skill entrypoint.

Keep the root summary useful without loading every file. Put the detailed product model and architecture map in the corresponding documents.

## .agents/project.md

Define the project or product independently of framework names.

- **Purpose and deliverables** — Problem, audience or consuming systems, outcomes, and artifacts the repository produces or operates.
- **Capabilities and journeys** — Supported behaviors and their users or callers. Describe representative journeys from trigger to outcome and link to the architecture map for where they run.
- **Scope and lifecycle** — What the repository owns, meaningful exclusions or external ownership, and the difference between implemented, deprecated, and confirmed planned behavior where relevant.
- **Domain language and constraints** — Important entities, terms, roles, business rules, and confirmed operational or product constraints that change implementation decisions.

## .agents/architecture.md

Describe the topology the evidence supports. A monolith can still have strong module and data boundaries. For a distributed system, distinguish source packages, runtime processes, deployables, stores, and external services.

- **System context** — Actors and external systems, major interfaces, entry points, and deployable units. Add a small diagram only if it clarifies relationships.
- **Responsibility map** — For each meaningful component, record its path or entry point, capability or responsibility, data or contract it owns, and important dependencies or callers. Explain boundaries and cross-cutting responsibilities. Map by operational responsibility, with folder names as navigation aids.
- **Capability placement** — Map major capabilities to their entry point, owning module, collaborators, and system of record when applicable. Where ownership is shared, name the primary owner and explain the handoff.
- **Representative flows** — Trace the flows needed to understand the system from trigger through processing to persistence or output. Mark synchronous and asynchronous transitions, access and trust boundaries, and failure or retry ownership when material.
- **Invariants and change routing** — Locate enforcement, explain where a new behavior or change belongs, and point to applicable architectural decision records.

## Final review

For a full definition, produce useful project and architecture documents where the evidence supports each. For targeted updates, touch only the affected documents. Create decision records only when the criteria in [decision records](decisions.md) apply.

Check for duplicate policy, invented claims, stale routes, and commands lacking verification status. Spot-check representative capabilities from the product description through the architecture map to real paths. Confirm purpose, deliverables, component responsibilities, and known boundaries are clear. Explain any material gap that prevents a complete definition.
