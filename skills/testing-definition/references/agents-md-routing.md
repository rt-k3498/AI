# Root AGENTS.md routing

After the policy exists, read the complete root `AGENTS.md` if present. Update only its testing-guidance content. Reuse the existing testing section or add `## Testing Guidance`. Where testing shares a section with other topics, edit only the testing material. Preserve unrelated content and all engineering-document routes.

If the root file is missing, create `AGENTS.md` with `# Project Agent Instructions` and `## Testing Guidance`. Limit the new file to testing guidance.

Link to the testing policy using `.agents/testing.md` as the relative link target in the repository's root file. Tell agents to read it before planning, writing, modifying, or evaluating tests. Explain that it defines project procedures, methodology, depth, error classification, required checks, and evidence expectations. Tell agents to ask the user when a missing or unclear decision materially affects the work.

State that the policy is read-only during ordinary implementation and test execution. Updates require a user request to configure or maintain testing policy. Confirm the root link resolves and the edit preserves unrelated content.
