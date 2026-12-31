# Verification, qualification and trust

Start with the claim the owner needs to rely on. Choose the least costly observation that could expose a meaningful error. Honor agreed checks and approval boundaries. Scale additional effort to consequences, uncertainty and how easily a mistake can be reversed.

## Decide what can conclude

Use these distinctions where they clarify the result. They are independent statements, not mandatory workflow stages.

| Claim | Evidence needed |
| --- | --- |
| Implemented | Identify what changed and where. |
| Verified | An observed result meets the specified behavior under stated conditions. |
| Qualified | Evidence covers the agreed operating range, limits and failure criteria. |
| Accepted | The owner or authorized process approved the identified result within scope. |

Run the useful checks available. If evidence is unavailable, name the missing condition, its effect on the conclusion and the next decisive check. Close an implementation task when its agreed outcome is met. If the requested deliverable includes a missing check, keep that obligation open even when the current run must end. Distinguish a check that failed from one that never ran.

## Decide whether another check helps

For a routine fix, reproducing the issue and observing the corrected behavior may suffice. Favor a durable test when recurrence is likely, failure is costly or the check is cheap to maintain. A direct inspection or documented manual check can be enough for a one-off. Add infrastructure only when the expected benefit justifies its upkeep.

If evidence conflicts, the result is surprising or a shared misunderstanding would matter, identify the likely error first. Choose a check that could expose it. For example, compare a unit conversion against a known physical reference if both the code and its tests use the same formula. Seek independent review when another perspective could resolve a specific uncertainty. Agreement among people or models alone cannot establish correctness.

## Report what the evidence supports

Lead with the result and the observation supporting it. Include material regressions, contradictory findings and untested conditions even when the overall result is favorable. Use measured uncertainty when available. Avoid invented confidence scores. One sentence can suffice.

> The importer preserved solid counts on all 12 fixtures. Two exceeded the volume tolerance, so qualification remains open.

> The GPU path is implemented and the CPU regression suite passed. GPU execution remains unverified because no compatible device was available. Run the paired output check on the target device before claiming parity.
