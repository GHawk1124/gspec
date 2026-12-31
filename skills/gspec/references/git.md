# Git operations

Follow the project's agreed branch roles and protections. For a new project propose two permanent branches, independent research branches and releases cut from main. Inspect the current worktree, local and remote refs, upstreams and ownership before acting. Preserve uncommitted work. Do not migrate existing history implicitly.

| Operation | Contract |
| --- | --- |
| Explore | Start each independent task from the same agreed integration baseline, normally the latest committed staging revision at task start. Use a separate worktree and a flat name such as `research-feat-new-interface` or `research-fix-timeout`. Record the base. No shared research trunk. |
| Save | Commit experiments, notes, tests and implementation on the assigned research branch. Keep changes separable when practical. Push that branch under the private push rule below. |
| Nominate | Select useful changes, regression tests and durable docs. If the branch is already clean, use it directly. Otherwise build a separate `research-pr-<topic>` from current staging and apply only selected changes. Preserve the experimental source. |
| Review | Inspect the actual diff against staging, verify the integrated result, and report source, base and head revisions, exclusions, dependencies, checks and limitations. Prepare a PR targeting staging. Open it within the project's permissions. |
| Integrate | Require human PR approval before merging into staging. Recheck the tested result if staging moves. Reverify changed code and renew approval for material changes. Merge only if delegated. Never overwrite the owner's staging worktree. |
| Promote | Move verified staging work to main on the owner's decision. Keep releases on `release/<version>` cut from an identified main commit. Treat publication as a separate approval. |

## Private push rule

An agent may autonomously push its own research branch to the project's authorized private remote. Verify destination identity, push URL, repository visibility and branch ownership first. Check the outgoing history for secrets, unrelated changes and material outside the destination's permitted scope. Use a single explicit same-name branch refspec and a normal fast-forward or new-branch push. Never force, mirror, push tags or delete refs under this permission. If privacy or ownership is uncertain, keep local progress and ask with a recommendation.

This permission excludes direct pushes to staging, main and releases. Public-facing actions and public interface changes require explicit approval. Automatic small-fix integration is a possible future policy, currently disabled.

## Concurrent work

Use separate worktrees for concurrent writers. For a dependency on another research branch, record it and either coordinate the PR order or nominate the dependent changes together. If conflicts arise, resolve them in the candidate worktree and retest. Preserve the original research branches until cleanup is authorized.
