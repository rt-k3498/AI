# Git safety and authority

## Read-only discovery

Use operations that leave the working tree, index, refs, repository configuration, and external systems unchanged. For local reads, avoid optional index writes, such as by using `git --no-optional-locks status`. Use cached refs or authorized remote reads that do not fetch into the repository. Pulling, fetching into local refs, checkout, staging, committing, pushing, merging, rebasing, resetting, cleaning, and creating or deleting branches or tags are outside discovery. Preserve user changes, including staged, unstaged, and untracked work.

Do not create, edit, or close tasks or review requests, resolve review discussions, publish releases, trigger deployments, or change workflow settings, protection, remotes, or repository settings during discovery or policy writing. A separate user request and applicable authority are required. A written project convention does not grant that authority.

## Approval policy to establish

Use the questionnaire to establish operation, target branch or remote, potential effects, actor, approver, and exceptions for risky or irreversible work. Ask about published-history rewrites, force pushes and lease requirements, reset, discard or cleanup operations, branch and tag deletion, remote changes, external work-item changes, merges, release publishing, production deployment, and protection or settings changes. Record required inspection, contributor notification, handling of user-owned work, and when to stop and escalate.

Consider the consequences of a push for the destination ref and any triggered automation or deployment. Establish checks for the intended upstream, outgoing commits and diff, remote drift, permissions, protected branches, secrets, and production impact. Determine which checks block a push and what must be reported if the destination rejects it. Do not test a policy by carrying out a mutation.
