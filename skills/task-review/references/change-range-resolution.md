# Exact review scope

Use read-only Git inspection. Check current branch and HEAD, status without optional index writes, staged and unstaged diffs, untracked files, upstream, cached branch refs, history after the recorded baseline, and merge bases where applicable. Reconcile these with task metadata, any execution notes, and the user’s requested target. Do not change checkouts, state, or refs.

Resolve and record the comparison inputs before review:

- **Committed range** — Identify exact base and head commits. Use the recorded baseline when it is valid for the selected implementation and attributable to the task. Investigate diverged history or multiple merge bases before choosing a comparison. For a single commit identify the comparison parent, especially for a merge commit.
- **Branch or review request** — Identify the exact head and comparison base used by the hosting diff or chosen merge-base comparison. Use authorized read-only access. Record a missing or truncated diff and ask for the scope or evidence needed to complete it.
- **Staged and working changes** — Distinguish HEAD-to-index, index-to-working-tree, and the combined result. Include untracked files only when attributable and part of the agreed scope. If reviewing layers together, account for both the staged snapshot and the final file contents.

The current branch may contain other tasks and a dirty tree may include pre-existing work. Inspect task-related commits and path or hunk attribution. Report potentially out-of-scope changes within the selected implementation separately from clearly unrelated user work. If material attribution, endpoints, or inclusion of local changes remains ambiguous, summarize candidate scopes with their exact differences, recommend the best-supported option, and wait for the user to choose. Do not silently widen scope.

State commits, included local layers, exclusions, and limitations before reviewing findings. Read surrounding files as context at the relevant reviewed snapshot. Distinguish that context from changed code. Recheck scope if the branch or working files change during review.
