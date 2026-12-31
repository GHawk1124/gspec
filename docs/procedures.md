# Project procedures

Use the [project interview](../skills/gspec/references/procedures.md) to settle local choices once. The [Git interface](../skills/gspec/references/git.md) defines branch ownership, private pushes and integration. These are reusable instructions. Each project owns its answers.

## Suggested project record

Copy the fields that matter into the project's existing procedures or `docs/procedures.md`. Keep each task's live status in its own record.

- **Team conventions** — languages, build, test and review commands
- **Resources** — permitted execution environments, limits, fallback boundaries
- **Coordination** — lead capability, depth versus breadth, delegation triggers and concurrency
- **Persistence** — authorized tasks, acceptance checks, experiment limits and stopping rules
- **Communication** — contact method, checkpoints, decisions that require waiting
- **Git** — branch roles, baseline, authorized private destination, PR creation and merge authority

## Suggested branch flow

```text
research-feat-new-interface ── human-approved PR ──┐
research-fix-timeout ───────── human-approved PR ──┼─► staging ── owner decision ──► main
research-exp-layout ────────── human-approved PR ──┘                                  └─► release/<version>
```

The owner works in staging. Each research branch starts independently from a recorded baseline. A mixed branch can supply a curated PR branch while retaining disposable experiments in the original. Agents can save work to authorized private research branches. Human approval controls what enters staging.
