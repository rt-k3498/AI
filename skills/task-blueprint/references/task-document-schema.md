# Saved task document

## Stable ID and destination

Propose an ID in the form `<type>-<short-kebab-case-title>`. The filename is the confirmed ID plus `.md`. Verify that the ID is descriptive, reasonably short, and consists of lowercase letters, numbers and single hyphen separators only. Reject separators for directories, traversal, hidden names, and unsafe paths. Check the destination under `.agents/tasks/` for conflicts, including case-insensitive collisions where applicable, and confirm the directory and target resolve within that location. Do not follow symlinks outside the authorized directory.

If the file exists, ask whether to update it, use a more specific ID, or use a stable numeric suffix. Obtain explicit confirmation before any write and recheck the destination at write time. Create a new file without overwriting an existing one. For an update, preserve the ID and check for concurrent edits before saving.

## Frontmatter and body

Use valid YAML frontmatter. Include known values for `id`, `title`, `type`, `status`, `created`, `updated`, and `affected_domains`. Use calendar dates in ISO format and retain the creation date on updates. Include `baseline_branch`, `baseline_commit`, and `implementation_branch` only when established. Do not conflate a planning checkout with an approved baseline or implementation branch.

Use a `# Task` title with the task name. Organize applicable sections in this order:

1. **Summary, problem and motivation, current behavior, desired outcome**
2. **Scope**, with included and excluded work, and **users and actors**
3. **Requirements**, with stable IDs, and **user flows** and **system flows**
4. **Data changes, interfaces and contracts, UI and interaction, security and authorization**
5. **Edge cases and failure behavior, dependencies, compatibility and migration, rollout, observability**
6. **Testing and verification, implementation blueprint, acceptance criteria**
7. **Risks, decision log, open questions**
8. **Review baseline**

Capture the repository path, planning branch and commit, established baseline branch and commit, and pre-existing dirty state in Review Baseline when available. State missing material baseline information explicitly. Keep existing implementation notes and review references during updates.

Always include Testing and verification. Cite the applicable testing policy or user decision. Document the test cases and linked acceptance criteria, the steps to add, update, or run tests, and the commands, gates, and completion evidence. If testing is excluded or undecided, record the reason or pending decision and any applicable acceptance checks.

In the decision log, use `DEC-n` IDs and include the question, basis, recommendation, alternatives and tradeoffs, decision status, final user choice when supplied, and supersession links where applicable. Distinguish pending from explicitly deferred questions. Omit irrelevant sections and unknown metadata values.
