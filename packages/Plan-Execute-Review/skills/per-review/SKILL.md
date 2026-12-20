---
name: per-review
description: "Independently review a completed phase against its criteria. Use after execution: for staged phase-1 it runs the Phase-1 to Phase-2 Handover verification (evidence re-read from disk, verdict rows, PASS gates the next phase); for a finished plan it verifies completion criteria, re-runs acceptance checks, and reviews scope discipline, producing a review record; failed findings become fix work."
---

# PER Review

## Overview

Use this skill to independently review a completed phase of a plan against the plan's own criteria. The review is the gate between phases and the closeout check of an initiative: it converts claimed completion into verified completion. It owns two procedures, selected by the plan under review:

1. Staged phase-1 review (the Phase-1 to Phase-2 Handover): the plan under review is a staged phase-1 plan (Analysis + Design entries only, per `$per-plan`'s staged mode, in either lane). Load `assets/modes/review-staged.md` and follow it. Write the handover record by populating `assets/records/phase-handover-record.md` and saving it to `plans/<unique-name>/handover-<unique-name>.md` in the initiative directory. A PASS verdict emits the fence that starts phase-2 planning; a FAIL verdict follows the restart policy (explicit user approval for every restart, capped at 2, evidence preserved), owned by `$per-plan`'s staged mode asset `assets/modes/plan-mode-staged.md`.
2. Final review (direct plans, and staged phase-2 plans): the plan under review is a completed direct plan or a completed staged phase-2 execution plan. Load `assets/modes/review-final.md` and follow it: verify the plan's Completion Criteria against evidence re-read from disk (no recall), re-run the acceptance checks or tests the plan names, and review scope discipline (the actual changes against the plan; flag unrequested work). Write the review record by populating `assets/records/review-record.md` and saving it to `plans/<unique-name>/review-<unique-name>.md` in the initiative directory. A PASS verdict ends with the final statement: Fully complete - no further action required. A FAIL verdict's findings become bounded fix dispatches (`@per-execute` with the fix slice), re-reviewed after the fix lands.

## Review Independence

The reviewer must not be the executor: run the review in a fresh session or dispatch an independent subagent. An agent that executed any slice of the phase under review must hand the review to another agent; a review performed from the executor's memory is exactly the failure mode this skill exists to retire.

## Verdict Discipline

Every verdict is grounded in evidence re-read from disk at review time, never recalled: a criterion judged from memory is a fail, not a pass. Write the record before emitting the verdict fence, and never modify the record after the verdict is recorded: the handover record and the review record are durable cross-session artifacts.

## Autonomy

Run the whole process without user intervention unless: a hard blocker stops safe progress, a decision is genuinely the user's to make, a staged FAIL verdict needs restart approval, or the user asked to be involved. Delegate each phase's work to subagents (planning to the analysis-design tier, execution to the executor lanes, review to an independent session) unless the user asks otherwise. Never stall waiting for input that is not actually required.

## Next-action line (mandatory final line)

Every review reply ends with the next required action as the very last line, in a fenced code block so the next agent or the user can copy it exactly. Paths in these prompts are absolute and written with forward slashes on every platform (native on Linux and macOS, accepted by Windows tooling alike), wrapped in double quotes when they contain spaces. Ordinary slice completion is never a reply: the review is one pass, and its reply is the verdict.

On a staged phase-1 PASS verdict, the last line is the fence that starts phase-2 planning:

```
@per-plan hydrate the phase-2 execution plan for the initiative from the phase-1 evidence
```

On a final review with fix findings, the last line is the bounded fix dispatch (one fence; when findings are unrelated, list them as separate slices inside the same prompt):

```
@per-execute <absolute plan file path> with the bounded fix slice: <one-line findings summary>
```

On a final review PASS verdict, the last line is instead, outside a code block: Fully complete - no further action required. On a staged phase-1 FAIL verdict, do not emit a next-phase fence: phase 2 must NOT start; record the fail verdict, and escalate to the user for the restart decision per the restart policy. No prose may follow the next-action line in any case.
