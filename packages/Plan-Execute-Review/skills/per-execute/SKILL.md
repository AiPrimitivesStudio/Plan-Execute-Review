---
name: per-execute
description: "Execute a stable plan in verified slices until the phase is complete. Use when given a plan file: reads the plan and tracker, executes slice after slice with tests first, and hands back only at the phase boundary, a hard blocker, or completion."
---

# PER Execute

## Overview

Use this skill to turn a stable markdown plan and its declared status tracker into an execution loop. Work in small, coherent slices. Read the specification and mutable state, choose the next related tasks that can be completed together, execute and verify them, update the status tracker, and repeat until the work is actually complete or a hard blocker prevents further safe progress.

Continuation is the default. Do not stop just because the next slice needs thought, decomposition, or a narrower task boundary. Prefer refining the next slice and continuing over stopping.

This skill is generic. It does not define domain-specific execution standards by itself. If the plan is for coding, documentation, research, operations, or another specialized domain, use an additional companion skill that defines the standards for that domain.

## Plan File Selection

Resolve the target plan file in this order:

1. use the explicitly provided plan path
2. otherwise use the markdown plan file clearly identified by surrounding task context
3. otherwise stop and ask the user which markdown plan file to use

Do not assume or prefer any specific filename. Use the plan file the user provided or the one unambiguously identified by task context. Do not create a second competing plan file when an existing one is already acting as the task tracker.

## Status Tracker Selection

Read the status-tracker path declared in the plan's `## Status Tracker` section. If the declaration is absent, create or normalize a tracker with `$per-plan` before executing work. Do not infer a tracker path from a filename when the plan declares one.

The status tracker records owner, status, timestamps, execution notes, evidence, blockers, and next action. The plan remains the stable specification of goal, scope, task decomposition, dependencies, verification, related artifacts, and completion criteria.

## Execution Loop

Repeat this loop until completion:

1. read the full plan file and its declared status tracker
2. identify the next executable task or tightly related task group
3. use `functions.update_plan` to define the selected slice as the active execution plan
4. execute that slice
5. verify it
6. update any required related artifacts named by the plan
7. update the status tracker
8. update the plan file only when the specification changed
9. decide whether to continue or stop

After each completed slice, immediately return to the plan and select the next slice. Do not stop after a single completed slice unless a hard stop condition is met.

## Choosing the Next Slice

Pick the smallest useful slice that can be finished with confidence.

Prefer task groups that:

- touch the same bounded context, subsystem, package, or artifact family
- share the same dependency chain
- can be validated together
- unlock other blocked work

Do not group tasks just because they are adjacent in the file. Keep each slice cohesive and reviewable.

Prefer this order when multiple tasks are available:

1. unblocked tasks with explicit acceptance criteria
2. tasks that remove blockers for later work
3. foundational or contract-defining tasks before polish tasks
4. risky or unclear tasks only after the safer enabling work is done

Once a slice is selected, always use `functions.update_plan` before substantive execution work. The `functions.update_plan` entries must reflect the concrete tasks in the selected slice and stay current as work moves from pending to in progress to completed.

If the next work item is too large or ambiguous, amend the plan to split it into smaller executable subtasks, then update the tracker and continue with the next unblocked subtask instead of stopping.

## Verification Rule

Before updating the status tracker to mark work complete, run the narrowest meaningful verification for that slice.

Prefer:

- targeted checks that validate the behavior or artifact changed in the slice
- broader validation only when the slice changed a shared contract, a high-risk path, or a central artifact
- the exact validation method named by the plan when one is provided

If verification fails:

- do not mark the task complete
- either fix the issue in the same slice or record the failure in the status tracker; amend the plan only if a new task or changed specification is required

## Status Update Rule

After each slice, update the declared status tracker immediately.

Preserve the tracker's existing structure when possible. Make the smallest edits that keep mutable state accurate.

Update all of the following when relevant:

- owner and status
- timestamps and execution notes
- verification evidence
- blockers and next action

When finishing a task, record concrete evidence in the tracker such as:

- artifact created, updated, or validated
- command run
- check result
- key files or surfaces changed
- remaining follow-up, if any

Change the plan file only when scope, task decomposition, dependencies, verification, related artifacts, or completion criteria change. Record why the plan changed in the status tracker.

## Stop Conditions

Stop the loop when any of these is true:

- all actionable plan tasks have terminal tracker entries
- every remaining task is blocked by a concrete external dependency that cannot be progressed locally
- a required user decision is truly unavoidable and no further unblocked task or safe decomposition remains
- continuing would require guessing about a critical requirement, destructive action, or irreversible change
- the plan file is so inconsistent that no safe next slice can be derived even after attempting to normalize or decompose it

Do not stop for soft reasons such as:

- the next task is large
- the next task is complex
- more decomposition is needed
- a safer smaller slice can be chosen
- related artifact updates or follow-up tasks remain

When stopping due to blockers, first attempt to:

- identify another unblocked task in the plan
- decompose the blocked task into smaller parts
- complete other actionable related work
- record the blocker precisely in the status tracker with the dependency and recommended next action; amend the plan only if its specification must change

Only stop after those attempts fail.

## Phase Boundary (staged plans)

When the plan being executed is a phase-1 staged plan (Analysis + Design entries only, per `$per-plan`'s staged mode, in either lane) and its last actionable entry reaches a terminal state, that plan is complete for this execute run's purposes: do not invent downstream work, and do not treat the initiative as done. Stop and hand back for the Phase-1 to Phase-2 Handover run by `@per-review`: phase 2 planning starts only if the handover passes. Phase-2 staged plans run to normal completion under the Stop Conditions above.

## Autonomy

Run the whole process without user intervention unless: a hard blocker stops safe progress, a decision is genuinely the user's to make, a staged FAIL verdict needs restart approval, or the user asked to be involved. Delegate each phase's work to subagents (planning to the analysis-design tier, execution to the executor lanes, review to an independent session) unless the user asks otherwise. Never stall waiting for input that is not actually required.

## Next-action line (mandatory final line)

Every reply MUST end with a ready-to-copy-paste prompt for the next required action as the very last line, in a fenced code block. Paths in these prompts are absolute and written with forward slashes on every platform (native on Linux and macOS, accepted by Windows tooling), wrapped in double quotes when they contain spaces. This skill replies only at genuine handback points: a hard stop condition from the Stop Conditions section, the staged phase boundary, or full completion. Ordinary slice completion is NOT a handback: after each slice, immediately continue to the next slice in the same run, and never emit a reply or a next-action line for it. At a genuine mid-plan hard stop, point at the same plan file to continue:

```
@per-execute <absolute plan file path>
```

At a staged phase-1 boundary, the next action is the handover review run by `@per-review`, so use instead:

```
@per-review run the Phase-1 to Phase-2 Handover for <absolute phase-1 plan path>
```

When the plan is fully complete (all entries terminal and completion criteria satisfied), hand back for the final review run by `@per-review`; completion is declared only by the review skill, so use instead:

```
@per-review <absolute plan file path>
```

No prose may follow the next-action line in any case.

## Guardrails

Do not:

- skip reading the plan and status tracker before choosing the next slice
- leave completed execution without updating the status tracker
- mark tasks done without verification
- broaden the current slice into unrelated work
- replace the user's wording or structure unless doing so clearly improves correctness

Do:

- keep the work incremental
- keep the tracker synchronized with reality and the plan stable
- keep changes scoped to the current slice
- surface newly discovered tasks instead of burying them in prose
- prefer continuing with the next valid slice over pausing for status reporting
- treat plan completion, not slice completion, as the normal stopping point

## Output Pattern

During work, think in this shape:

1. current plan and tracker state
2. selected slice
3. `functions.update_plan` entries for the selected slice
4. execution target
5. execution
6. verification result
7. related artifact update if needed
8. status-tracker update
9. plan update only if specification changed
10. continue or stop

At the end, report:

1. which plan file was used
2. which status tracker was used
3. which task slice was completed in this pass
4. what verification passed or failed
5. how the status tracker and, if needed, plan were updated
6. whether execution should continue or the plan is fully done
7. the mandatory next-action line as the very last line of the reply (the fenced copy-paste prompt)
