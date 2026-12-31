# Research, experimentation and continuous optimization

Start with the decision the evidence should inform. Is the goal to show possibility, improve the best known result or establish reliability across conditions? Use the lightest method that supports the claim. The practices below are defaults. Adapt them to the stakes, timeline, available evidence and project agreement.

## Establish the baseline

For substantial research, build a broad understanding of existing solutions, assumptions, failures and relevant benchmarks. Follow promising connections to other fields independently when useful. Cheap experiments can run alongside that search. Move on when further reading is unlikely to change the next decision.

Measure a representative baseline and check obvious confounders. Estimate direct evaluation capacity before investing in a proxy. Test approximations against higher-fidelity observations where assumptions are weakest and outside predicted winning regions.

## Match rigor to the claim

| Purpose | Typical practice | Supported conclusion |
| --- | --- | --- |
| Explore | Try the cheapest informative change. Informal ideas, disposable code and changing several variables together are fine. | A lead worth checking. A combined change alone cannot establish which part caused the effect. |
| Validate | State the hypothesis and what would refute it. Reproduce the result against a control, isolate likely causes, repeat noisy comparisons and report uncertainty. | A demonstrated effect under the tested conditions. |
| Qualify | Define the claim, operating envelope and failure criteria in advance. Use representative and adverse cases, reproducible evidence and targeted [verification](verification.md). | A bounded claim about performance or reliability within that envelope. |

Start at the appropriate level and stop when the question is answered. A single agent can design, run and critique a simple experiment. For stronger claims, seek independence where errors could be shared, such as a separately derived reference result, fresh test data or an independent reviewer. Choose the check that addresses the likely failure. Three agents using the same flawed evaluator can all agree.

Exploratory measures can evolve. Preserve authoritative benchmarks and investigate suspected defects separately. Compare old and proposed evaluators on known cases. Follow the [specification change process](specifications.md) before changing agreed acceptance criteria.

## Decide what to try next

- Compare each promising result with the incumbent under equivalent conditions. Check correctness and other constraints alongside speed. Keep the best verified version recoverable.
- Pursue a temporarily worse alternative when a credible mechanism explains the potential gain. Bound the next test by cost and identify what observation would justify continuing. For example, test whether a new layout reduces measured memory traffic before rewriting every kernel. Parallel alternatives are useful when their potential justifies dividing resources.
- Reconsider the approach when returns diminish. Ask whether changing the formulation, eliminating work or addressing technical debt could do more than further tuning. Alert the owner early if experiments stop narrowing the problem.
- Keep the original goal in view when proposing new tools. Compare remaining work with and without the tool, including build time, integration, validation, maintenance, avoided rework and credible reuse. Prefer a small trial when payoff is uncertain. Seek approval before expanding scope or exceeding the budget.

A three-day tool that saves ten minutes per run needs 432 runs to recover 72 hours of elapsed time if runs are serial and all savings shorten the critical path. With 40 runs left, it saves less than seven hours. With parallel runs, estimate wall time and compute cost separately. Count future reuse only when there is reason to expect it.

## Keep the learning

Preserve conclusions, negative findings, limitations and the conditions that would justify revisiting them. Distinguish failed execution from an unfavorable measurement. Summarize repetitive trials together. Keep useful parameters and measurements in a compact table or linked dataset. Use the [experiment note](templates.md#docsexperimentse-01md) when useful.

Retain the exact inputs, revisions, commands and evidence needed to reproduce significant claims. Keep irreplaceable observations and useful checkpoints. Avoid producing bulky intermediates without a reason. Expire disposable artifacts only under an agreed retention policy or explicit permission. If space runs low without a policy, propose a cleanup list and preserve existing work.

Conclude at the agreed outcome or resource limit. Report the strongest verified result, uncertainty, what failed and the next worthwhile opportunity. Distinguish the best observed result from a proven bound.
