# Repository inspection

## Local evidence

Find the repository root and relevant nested scopes. Read root and nested instructions, the current policy, contribution guides, and applicable project, architecture, workflow, engineering, and testing documentation. Use `rg` and `rg --files` where available.

Inspect working-tree and index state, current branch, local and cached remote-tracking refs, their upstream relationships, relevant Git configuration, configured remotes, and cached remote HEAD. Review recent representative commits, merge history, tags, and active feature, hotfix, and release branches when useful. Recorded history can show merges or linear history. It may not establish how linear history was produced or why.

Review ignore and attributes files, submodules, LFS, workspaces, commit lint, pre-commit and pre-push hooks and their managers, CI, deployment and release workflows, version and changelog tooling, environment configuration, CODEOWNERS, issue and pull-request templates, and task or board integrations. Inspect configuration without running hooks or automation. Redact credentials, tokens, and sensitive URL components.

## Remote evidence

For an established repository identity, use an authorized read-only connector, CLI, or API when available. Inspect default branch, protections and rulesets, required status checks and approvals, allowed merge methods, merge queues, environments and deployment gates, labels, relevant recent issues and pull requests, and release practices. Do not authenticate by exposing credentials or change settings to gain access.

Record what was inspected and any permission, connectivity, or tooling gaps. Distinguish cached tracking refs, local upstream settings, remote default branch, integration target, deployed source or tag, and intended promotion policy. A name, remote HEAD, CI job, or observed pull request alone does not establish these relationships or prove a check is required. Ask for unavailable material remote facts instead of inferring them from local state.
