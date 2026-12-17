# Task resolution and blueprint intake

Remove exactly one trailing lowercase `.md` from the provided identifier. Require the remainder to match `[a-z0-9]+(?:-[a-z0-9]+)*` as a full string. Reject absolute paths, slashes, backslashes, traversal, hidden names, whitespace, repeated extensions, and ambiguous partial matches. Resolve the exact case-sensitive name in the target repository's `.agents/tasks/`. Reject symlinks or resolved paths that escape that directory, including a tasks directory outside the repository. If missing, list a few likely candidates from that directory when helpful and ask for the exact ID. Never choose a different file.

Read the entire file. Check the ID, status, problem, outcome, scope and non-goals, requirements, acceptance criteria, implementation steps, affected domains, approved and deferred decisions, baseline branch and commit, and implementation branch where available. An execution footer can point to evidence or remaining work. Verify its claims independently.

If the blueprint cannot support a fair review, explain the gap and its effect. Ask whether to continue with a specified limited review, complete the blueprint with the Task skill, or use an explicit interpretation supplied by the user. Record the agreed limitation and avoid inventing requirements. Missing Git metadata alone can be resolved through separately confirmed scope.
