# Project operating agreement

Read existing team decisions first. Ask the owner the unresolved questions below together at onboarding. Offer the suggested starting points and accept “fill in the blanks” for ordinary choices. Save answers in the project's procedural record (see [scopes.md](scopes.md)). Reuse them across tasks. Revisit affected answers when project constraints or capabilities change.

| Ask the owner | Suggested starting point |
| --- | --- |
| Which repository conventions, tools, languages and checks should we use? | Follow the team's existing setup. For new projects propose the smallest toolchain that can verify the goal. |
| Which resources are available here, and what may we spend or run concurrently? | Use only authorized resources for this project. Record constraints and fallback permissions. Keep credentials out of records. |
| Should the strongest available model coordinate? When should we trade depth for breadth? | Prefer a state-of-the-art lead for consequential reasoning. Use capable next-tier workers for bounded investigations. Favor depth for a tightly coupled problem and breadth for independent hypotheses. |
| When may the lead delegate proactively, and how much hierarchy is useful? | Keep routine tasks local. For larger efforts, delegate independent work to research, implementation or verification leads as useful. Give each lead a share of the same project budget and concurrency limit. |
| Which tasks may run persistently, with what goal, limits and stopping rule? | Choose a verified outcome or a bounded experimental campaign. Conclude on success unless the owner authorized a further objective. |
| How should we reach you, when should we report and what should wait? | Notify at milestones, consequential decisions and early signs of a stall. Ending a chat turn with a recommendation and waiting for your reply is sufficient if preferred. |
| Which branches, private remotes and human reviewers apply? | Propose the [Git workflow](git.md). Identify the authorized destination and whether agents may open private PRs. Keep human review for staging. |

## Running the project

Let the current harness map capabilities to available models and tools. Assign each worker an outcome, constraints, resource share, ownership boundary and evidence requirement. Independent reviewers can use any qualified model. The lead reconciles disagreements against evidence. Flatten the hierarchy when coordination costs exceed the benefit.

Keep work portable. At checkpoints, record the task ID, goal, stopping condition, branch and revision, uncommitted work, reproduction commands, evidence, remaining budget, pending questions and next experiment. A successor checks current state and permissions before resuming. If the preferred worker becomes unavailable, use any authorized equivalent or leave a resumable handoff. Changing workers grants no new access to project data.

For persistent execution, check the result after each meaningful step. For persistent research, compare each trial against a stable baseline and decide whether to continue, redirect or conclude. Stop at the goal or agreed limit. Pause blocked work and continue independent work within scope. If ending the turn is the communication mechanism, checkpoint first and make clear what will resume on reply. Never imply a stopped session is still working.
