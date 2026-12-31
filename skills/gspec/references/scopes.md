# Four scopes for shared work

Look for existing records and conventions first. Reuse the project tracker or docs. For a new substantial project without a tracker, use the following relative paths as defaults. Create only records that serve the work.

| Scope | Contents | Default location |
| --- | --- | --- |
| Procedural | Repository setup, branches and reviews, language preferences, build system, formatting, test commands, resource limits, delegation, persistence, communication and responsible maintainers | docs/procedures.md |
| Domain | Reusable findings, failures, applicable conditions, confidence and evidence | docs/domains/<topic>.md |
| Project | Purpose, goals, constraints, measures, approved decisions, reasons and assumptions that could reopen them | docs/purpose.md, goals.md, principles.md, architecture.md, assumptions.md and topic files under docs/ (see [layout](initialization.md)) |
| Tasks | One record per independently resumable goal, with dependencies and decisions | docs/tasks/<id>.md |

Apply agreed team and repository procedures before individual defaults. Identify whose defaults apply. Never infer a teammate's preferences from the original owner's. For a conflict affecting authorization or a shared contract, ask the responsible owner and continue independent work.

For each substantial task, keep a stable ID, parent goal, owner, status, dependencies, affected resources, acceptance check, budget, evidence, open decisions and next action. Mark waiting work separately from work that can proceed. Resume from the relevant record and check for changed assumptions. Avoid double-counting shared budgets or concurrent edits to the same resource. Preserve every other task's state when one closes.

Workflow improvements stay in the current project, even when potentially useful elsewhere. The following applies to domain knowledge only.

Capture transferable lessons, including failed approaches, in an authorized domain store. Record the conditions and counterexamples. Recheck applicability before reuse. Keep private data, raw project records and team-specific rules inside their permitted scope. When no shared store is authorized, retain a sanitized lesson locally for later reuse.
