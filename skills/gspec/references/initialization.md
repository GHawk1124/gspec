# Initialize before implementing

For a new project, work through the full sequence before writing implementation code. Scale the depth to the uncertainty. A small project may need only a brief proposal. If a step needs evidence that only a prototype can supply, label it unresolved and propose that experiment as the first authorized task.

1. **Intent.** Ask who benefits, why this is worth doing, which choices matter in themselves, and what observation would constitute success. Use answers already supplied.
2. **Operating agreement.** Settle the relevant [project procedures](procedures.md), including available resources and how to request decisions. For expensive work, estimate peak disk, compute, duration, costs and effects on other users before committing resources.
3. **Landscape.** Compare existing solutions, their assumptions and observed results. Identify the remaining gap. If uncertainty could change the architecture, propose a bounded [research campaign](research.md) with a decision it will inform and a stopping condition. Existing measurements and literature may suffice.
4. **Principles and goals.** Propose decision rules with reasons. Pair each goal with an observable measure, baseline if available, target, conditions and what must remain true. Mark missing measurements as unknown.
5. **Feasibility.** Design the cheapest experiment that could change the direction. Specify both the success and failure paths. Build a [behavioral specification](specifications.md) for the first useful outcome.
6. **Architecture and layout.** Propose boundaries, data flow, repository topology, directory structure and alternatives. Identify assumptions that would reverse the recommendation. Separate current facts from intended design.
7. **Owner review.** Present the proposal, evidence, unresolved decisions and recommended first task. Obtain explicit approval before work with material user impact, substantial disk or compute demands beyond agreed limits, public actions or public interface changes. When impact is uncertain, offer a bounded alternative. Apply prior approvals within scope. Continue independent planning while waiting.
8. **Execute progressively.** After review, create the agreed structure and start the authorized task. Expand downstream tasks when evidence or approval makes them actionable. Revisit assumptions at milestones.

## New project layout

Propose this arrangement, adapting it to the project. Create documents as they acquire content. Keep each topic independently readable and link related records using relative Markdown links. The [index template](templates.md) belongs at the repository root.

```text
AGENTS.md
README.md
docs/
  purpose.md
  principles.md
  goals.md
  procedures.md
  architecture.md
  assumptions.md
  decisions/
  specifications/
  research/
  experiments/
  tasks/
src/
tests/
benchmarks/
evals/
```

Use README.md for human orientation and AGENTS.md for a brief introduction and route into the docs. Keep human explanations of behavior, design, rationale, examples and limits current with changes. Agents may maintain additional notes, logs, working diagrams or detailed references in docs/. Give humans a concise path through them. Keep canonical project records in Markdown.

## Architectural defaults to discuss

- Favor type safety for substantial systems, functional design where practical, descriptive names, strict formatting and warning-free builds. Address warning causes. Keep explanatory prose in docs and preserve required directives and notices.
- Treat execution speed as a design consideration. Identify important workloads and measure real effects. Use function boundaries that improve clarity or performance. Avoid arbitrary size limits and abstractions without a useful contract.
- Prefer one repository for cohesive systems and internal tools. Consider separate repositories when components need independent consumers, ownership, distribution or release schedules. Record the tradeoff for complex projects.
- Research and production implementations may diverge. Verify the production version independently. Early development may tolerate incompatible changes when consumers and commitments permit. Public interface changes still need explicit approval.

## Existing projects

Establish the intended scope first. Recommend focused adoption, gradual reconstruction or a broader audit based on the risks. Inspect relevant conventions, current behavior and existing evidence. Link authoritative material in place. Ask before a disruptive migration. A scoped fix need not trigger project-wide initialization.
