# Project and architecture questionnaire

Evaluate these prompts against repository evidence before asking the user. Batch material gaps and cite what is already known and what the answer would change. Use this as a discovery guide and keep the output focused on confirmed project information.

## Everything must be clear and answered.

## What the project makes

1. **Identity and purpose** — What is the project, what problem does it solve, and what outcome does it provide? Is the repository the complete system or one part of a larger product?
2. **Audiences and roles** — Who uses, operates, or consumes its outputs? Which roles and upstream or downstream systems matter?
3. **Deliverables** — What is built, published, or operated? Identify the actual applications, APIs, packages, jobs, tools, or artifacts.
4. **Capabilities and scope** — What can users or consumers do today? Which journeys define the product? Which responsibilities are external, intentionally excluded, retired, or confirmed future work?
5. **Domain model** — What concepts, entities, ownership rules, lifecycle states, and business invariants are important for understanding behavior?

## How the system is organized

6. **Topology and stack** — What runs in each process or deployable? Which packages are libraries or shared tooling? Is it one deployable, several, or a mix? Which manifests and entry points establish that?
7. **Ownership** — Which module owns each major capability, contract, data model, write path, or background workflow? Which modules call it? When responsibility spans modules, where is the handoff and where is authoritative state held?
8. **Boundaries and flows** — How do representative requests, events, jobs, or build inputs move through the system? Which boundaries are in-process, networked, or asynchronous? Where are identity, validation, persistence, integration, and failure handling enforced?
9. **Repository navigation** — Where do an agent's common changes begin? Which directories are generated, legacy, or governed by nested instructions? Which cross-cutting modules are easy to overlook?
10. **Project-level operations** — Which existing commands serve normal setup, running, building, and baseline verification? What are the working directories and prerequisites? Which details belong in linked specialist guidance?
11. **Architectural decisions** — Which actual choices explain a non-obvious boundary or invariant? Where is the rationale documented or who confirmed it? Which records remain authoritative?
