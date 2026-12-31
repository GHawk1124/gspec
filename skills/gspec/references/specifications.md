# Specify outcomes and evidence

Use [the Markdown templates](templates.md) for substantial work. A small fix can use one issue containing the same essential information.

## Write the contract

1. Link the goal. Describe the observable behavior, affected users, operating conditions and exclusions. Preserve the reason behind each consequential constraint.
2. Pair each requirement with a concrete input or workload, expected result, tolerance where relevant and a reproducible check, manual or automated as appropriate. Explain how the check can fail. If it cannot run yet, label it planned and identify missing evidence.
3. Leave implementation open unless the owner or a real constraint requires a technique, dependency or interface. Record a suggested design in architecture or a decision note. Ask when a suggestion could be a binding requirement.
4. Record status, revision, open questions and approval scope. Tie approval to an identifiable revision. Link the tested implementation revision and actual observations when available.

## Expand only the next useful work

Use ordinary Markdown links from goals to specifications, specifications to tasks and tasks to evidence. Link back to parent goals. A shared experiment can support several requirements. Reference it from each and explain the scope of each claim. Keep speculative downstream ideas as options until they inform a decision. Separate blocked tasks from independent ones.

## Change an approved requirement

Keep the approved revision in force. Explain the conflict with intent, show the evidence under both criteria and recommend exact replacement wording. List affected tasks, tests, decisions, users and results. Seek owner approval before changing meaning or acceptance, including thresholds, supported inputs and exclusions. Correct spelling, formatting and broken links directly when meaning stays identical.

On approval, preserve the prior revision, record the decision and update affected links, docs, tasks and evaluations. Recheck the current spec before implementation and integration. Rerun affected checks and mark stale evidence until replaced. If approval is pending, continue independent work and report results against the original criterion.

For example, a solver at 20 iterations per second fails an approved minimum of 60 even if it needs one tenth as many iterations. Measure elapsed time to the same residual and solution accuracy on matched hardware and workloads. Propose a time-to-solution target if that better reflects the purpose. Retain the original failure until the owner decides.
