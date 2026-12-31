# Markdown templates

Copy the relevant block to its destination. Replace examples and retain only links to existing files. Keep each decision or task in one authoritative place.

## AGENTS.md

```markdown
# Project name

One sentence on the purpose and current stage. Start with the assigned task and follow the relevant links.

- [Purpose](docs/purpose.md) and [goals](docs/goals.md) explain success.
- [Principles](docs/principles.md) and [procedures](docs/procedures.md) guide decisions, checks and approvals.
- [Architecture](docs/architecture.md), [assumptions](docs/assumptions.md) and [decisions](docs/decisions/) explain the design.
- [Specifications](docs/specifications/) define required behavior. [Tasks](docs/tasks/) identify current work.
- [Research](docs/research/) and [experiments](docs/experiments/) hold findings and evidence.
```

## docs/specifications/S-01.md

```markdown
# S-01 · Outcome

Draft revision 1 · [Goal](../goals.md) · Approval pending

Describe the user, observable change, conditions, exclusions and invariants.

| Requirement | Input and environment | Expected result | Check and failure condition |
| --- | --- | --- | --- |
| R1 | Fixture or workload | Observable result and tolerance | Command or procedure |

## Decisions

List unresolved choices with recommendations. Include binding implementation constraints only when justified.

## Verification

[Task](../tasks/T-01.md) · [Experiment](../experiments/E-01.md)

Record the tested revision, actual results, limitations and outstanding checks.
```

## docs/tasks/T-01.md

```markdown
# T-01 · Working goal

[Goal](../goals.md) · [Spec and revision](../specifications/S-01.md) · R1

- Owner, status, dependencies and affected resources
- Acceptance check and stopping condition
- Authorized resources and remaining budget
- Working branch, revision and uncommitted work
- Evidence, reproduction steps and limits
- Pending owner decisions, recommendation and next action
```

## docs/experiments/E-01.md

Use one note for a meaningful result or a batch of related trials. Omit irrelevant fields.

```markdown
# E-01 · Question under investigation

[Task](../tasks/T-01.md) · [Spec and requirement](../specifications/S-01.md) · Evidence level

## Finding

State the conclusion, where it applies, what remains uncertain and what decision follows.

## Evidence

Give the baseline, workload, environment, implementation and evaluator revisions, reproduction commands and relevant cost. For a hypothesis test, state the prediction and what would disprove it.

| Trial or batch | Change | Result and uncertainty | Interpretation |
| --- | --- | --- | --- |
| Baseline | Original configuration | Measurement | Reference |

## Follow-up

Record failed attempts, what could change the conclusion, retained evidence locations and the next useful check or reason to stop.
```
