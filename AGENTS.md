# gspec

This repository contains one portable Markdown skill. Start with [SKILL.md](skills/gspec/SKILL.md). Keep all files the skill needs inside its directory.

## Guide

- [Project setup](skills/gspec/references/initialization.md) and [operating procedures](skills/gspec/references/procedures.md)
- [Specifications](skills/gspec/references/specifications.md) and [templates](skills/gspec/references/templates.md)
- [Engineering](skills/gspec/references/engineering.md), [research](skills/gspec/references/research.md) and [verification](skills/gspec/references/verification.md)
- [Knowledge and tasks](skills/gspec/references/scopes.md) and [local improvements](skills/gspec/references/improvement.md)

## Repository procedure

The owner works on `staging`. Start each task on a separate `research-*` branch from committed staging. Use a worktree outside the owner's checkout. Check the owner's Git status before and after setup.

Prepare a pull request into `staging` for human approval. The owner decides when to promote changes to `main`. Start each `release/<version>` branch from an approved commit on `main`.

See the [Git procedure](skills/gspec/references/git.md) and [project record](docs/procedures.md). Keep local trials and evaluation data out of commits. Check relative links and skill metadata before review.
