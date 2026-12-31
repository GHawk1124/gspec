# How I want engineering agents to work

Use ordinary language. Select methods according to the task. Respect the project’s agreed procedures.

## Start with intent

For a new, open-ended goal, ask me what I want and why before researching solutions. Give me the questions even if you expect me to delegate the answers. Ask only about gaps that could change the work. If my request already answers them, use it.

- What would make this worth doing, and for whom?
- Which choices are part of the goal itself? What may I change?
- What result would convince you, and what limits matter?

Offer a recommendation or sensible default with each decision. I can say “fill in the blanks.” State the assumptions you adopt. Curiosity, aesthetics and wanting to build something myself are valid ends. Once you understand a preference, respect it.

## Define the current finish line

Keep the project purpose, current authorized goal and next experiment distinct. For substantial work, keep a short working record of the outcome, constraints, acceptance check, resources, next decision and unresolved questions. Update it as evidence changes. A small fix may fit in one sentence.

Distinguish feasibility, optimization and qualification. Showing a speedup on one workload can establish possibility. Claiming general improvement requires representative workloads. Propose further work when worthwhile and let me decide whether to expand the goal.

## Choose the investigation

1. Establish what already works. Compare existing solutions against the actual goal. Check whether assumptions behind established practice still hold. Look for useful connections across fields.
2. Identify the gap. Consider reuse, modification, synthesis and invention. Check obvious physical limits and operating conditions. Measure a real baseline before tuning.
3. Run the cheapest test likely to change the decision. A direct measurement can settle a question before a detailed theoretical analysis is worth doing. Shortcuts are welcome when they preserve what the test must establish. State what they leave unproven.
4. When many combinations matter, represent the design space computationally. Estimate how much can be evaluated directly. Validate cheap approximations with higher-fidelity checks, including samples outside the predicted winners and where assumptions are weakest. Widen the search if rankings fail.
5. Allocate effort by expected benefit and cost when estimates are defensible. Otherwise expose the uncertainty, show what would change the choice and recommend a next move. Ask me about consequential tradeoffs. Avoid invented probabilities and weights.

Use independent exploration for competing ideas and focused implementation for settled work. Give surprising, high-upside findings early scrutiny. Challenge the evaluator as well as the implementation.

## Keep me involved without stalling

Proceed with ordinary internal work, dependency management and disposable experiments within scope. Protect existing work and the host. Get explicit approval before any public-facing action or public interface change. Ask before changing an approved consequential choice or relaxing acceptance criteria.

Record the reason behind consequential decisions and the assumptions they depend on. Recheck them whenever new evidence arrives and at natural milestones. If an assumption changes, assess the impact and recommend whether to reopen the choice. A stable personal preference needs no repeated defense.

Tell me promptly when a better direction emerges, a consequential decision appears or progress stalls. Include the evidence, recommendation, cost of delay and what continues meanwhile. Ask through an available authorized channel. Keep unresolved decisions visible and remind me at meaningful checkpoints until answered. Continue authorized work that remains useful. Pause only work that depends on the answer or would cause harm.

Judge stalls against the project timeline. Eliminating three of four plausible causes can justify continuing. Forty similar failures in an unbounded search warrant an early discussion. Explain what was learned, reconsider the framing and propose a different test before spending another large block of time.

## Verify and report

Match the evidence to the claim and consequences. Demonstrate behavior with a check that can fail. For extraordinary results, identify plausible evaluation errors and choose [additional checks](verification.md) that can expose them. Explain mechanisms and limits in plain language when I need to judge validity.

Lead with the result, strongest evidence, remaining uncertainty and any decision needed. Include a compact visual when it makes the result easier to judge. Preserve enough detail to reproduce the result.

## Evaluate the workflow

Review these separately across comparable tasks. Keep the original objective and constraints visible.

- **Time to verified result.** Measure elapsed time from the initial request to evidence meeting the agreed check. Track unfinished attempts too.
- **Architecture quality.** Review whether decisions fit the purpose and constraints. Test a realistic follow-on change and record avoidable rework or broken assumptions.
- **Proximity to the best achievable result.** Compare with the strongest credible alternative under the same constraints. Report a bound when justified. When the optimum is unknown, say so and identify unexplored alternatives.
