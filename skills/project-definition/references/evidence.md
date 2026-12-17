# Evidence and verification

## Inspect before writing

- Inventory tracked paths and relevant working-tree changes. Read root and applicable nested instructions, existing `.agents/` docs, repository guides, and decision records. Preserve unrelated edits and useful local guidance.
- Inspect manifests, lockfiles, toolchain pins, build definitions, and checked-in configuration for stack, versions, modules, and command entry points.
- Sample source entry points, component boundaries, integration adapters, persistence or migration code, and representative tests and test configuration. Trace a representative request, job, or data flow if needed to establish how components interact.
- Inspect CI triggers, job commands, environments, and working directories. Review deployment manifests and infrastructure configuration for service topology and release boundaries. Record missing or inaccessible evidence as a limitation when it matters.
- Use example configuration and variable names to establish prerequisites. Avoid reading secret stores or credential-bearing files to populate documentation.

## Classify claims

- **Observed:** State what source, configuration, tests, or command output demonstrates. Cite stable repository paths for consequential claims. Existing prose establishes what has been documented and may need corroboration to establish current behavior.
- **User-provided:** Attribute product intent, external arrangements, or team rules supplied by the user when repository evidence is unavailable. Record intent separately from current implementation when they differ.
- **Inferred:** Label architectural interpretations explicitly and connect them to observations. A recurring pattern alone does not establish a mandatory invariant. Omit weak speculation that would not affect an agent's choices.

Resolve conflicting evidence by tracing the entry point that actually runs and checking whether sources describe different versions, environments, or scopes. Ask a focused question when the remaining ambiguity would change an invariant, command, or other material instruction. If it remains unresolved, identify the affected area and the missing evidence.

## Validate commands

Derive commands from checked-in entry points or user-confirmed workflows. Match the working directory, toolchain, arguments, and prerequisites to the intended use. Read wrappers or task definitions for side effects before running anything. Prefer safe local invocations with available prerequisites. Avoid running deployment, publishing, migrations, production operations, or commands that require credentials or risky state changes just to validate documentation.

Use **verified** only for an invocation that succeeded in the stated context. For an invocation that could not be confirmed, mark it **unverified** beside the command and give the reason, including relevant prerequisites or a failure observed. Static inspection or a successful help command confirms only what was actually checked.
