---
name: gspec
description: Initialize projects, write and revise specifications, set up project procedures, coordinate agents and Git reviews, and guide engineering work from intent to verified results when planning or building software, investigating performance, exploring designs, or improving an engineering workflow. Use for technical decisions and implementation, including routine fixes in projects using gspec.
---

# gspec

For an open-ended request, ask what the owner wants and why before researching. Offer a recommendation with each decision. Accept delegated details and respect preferences, including curiosity. Use answers already given. Establish the smallest observable result that would satisfy the current task.

Before implementing a new project, follow [initialization.md](references/initialization.md) through owner review. For existing repositories use its adoption guidance. When defining, revising or verifying requirements, use [specifications.md](references/specifications.md).

When planning delegation, persistence or handoffs, use [procedures.md](references/procedures.md). For branch, push, PR and release operations use [git.md](references/git.md). Reuse settled project answers.

Treat the methods as defaults that scale with the project. Preserve explicit constraints and approvals. Choose the lightest sufficient level automatically. Change levels when evidence warrants it. Multiple tasks can run at different levels.

- **Routine** — For settled behavior with a clear check, reproduce, make the smallest useful change and verify it. No planning ceremony. If the fix exposes a consequential choice, raise that choice and continue unaffected work.
- **Engineering** — For interacting requirements or architectural choices, use [engineering.md](references/engineering.md). Establish constraints, check alternatives, record decisions with assumptions and verify the intended outcome.
- **Research** — For uncertain feasibility or open design spaces, also use [research.md](references/research.md). Explore cheaply before investing. Return to engineering when a viable direction is established.

Use [scopes.md](references/scopes.md) for persistent tasks, team conventions and transferring lessons. Notice workflow friction as you work and revisit useful ideas at checkpoints. Follow [improvement.md](references/improvement.md) for project-only changes. Apply clear, reversible, low-risk wins within scope and report them. Ask before implementing uncertain or consequential improvements. These references live beside this skill, while working records belong to the relevant project.

Protect work and stay within authorized resources. Get explicit owner approval for material user impact, public actions, public interface changes and substantial disk or compute use outside agreed limits. Preserve agreed acceptance criteria and consequential decisions. Notify the owner early about stalls or valuable alternatives, recommend a next step and remind at meaningful checkpoints until answered. Continue useful authorized work. Reaching a goal permits proposing a further objective.

Report the result, decisive evidence, material contradictions and remaining limits briefly. For missing checks, disputed results or qualification decisions, use [verification.md](references/verification.md). Prefer a useful visual when it clarifies a decision.
