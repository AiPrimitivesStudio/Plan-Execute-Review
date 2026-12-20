---
name: per-plan
description: "Generate a stable execution plan and its status tracker for a phase. Use when planning an initiative, feature, fix, or investigation, or normalizing a weak plan. Routes direct (analysis and design during planning; the plan is the execution plan) or staged (an analysis+design plan is executed first and hands over to the execution plan). Also hydrates the phase-2 plan after a passed handover."
---

# PER Plan

## Overview

Use this skill to produce a stable markdown plan file and a separate status tracker optimized for `$per-execute`. The plan defines the work; the tracker records its mutable execution state. The skill is a router: the rules in this file are common to both plan modes, and the selected mode asset carries the mode-specific procedure. Together they must minimize ambiguity, support repeated execution slices, and make it easy for the execute skill to select, execute, verify, and continue work.

Do not produce a brainstorming document, roadmap essay, or vague checklist. Produce an execution plan.

This skill is generic. It does not impose coding, documentation, research, or operations standards by itself. Add a companion skill when a domain requires specialized fields or validation rules.

## Primary Goal

Create a markdown plan that lets `$per-execute` answer these questions without guessing:

1. what is the goal
2. what task slice is next
3. which tasks are related and can be executed together
4. what is blocked
5. how to verify completion
6. what related artifacts must be updated
7. when the full plan is actually done

## Plan File Rule

All plan files must use the naming convention `plan-*.md`.

Use the plan file path explicitly provided by the user or task context only if it already follows the `plan-*.md` convention.

If the provided or existing plan file does not follow the `plan-*.md` convention:

- rename it to a conforming `plan-*.md` filename
- keep the new name concise and descriptive
- continue using the renamed file as the canonical plan

Do not keep a non-conforming plan filename once the plan is normalized.

## Plan Storage Rule

Every plan lives in its own initiative directory: `plans/<unique-name>/` where `<unique-name>` is a short kebab-case name for the initiative (for example `oauth-cli-login`). Both phases of an SDLC plan and the single status tracker share one directory; reusing the same name across phases is what binds them.

Default storage is session storage, scoped per project: `~/.local/share/opencode/<projectname>/plans/<unique-name>/`, where `<projectname>` is the name of the current project root directory (the repository root when working inside one, otherwise the working directory's name). Project scoping keeps initiatives from different projects apart under the same plans store. It persists across sessions (required so the phase-1 to phase-2 handover can start phase 2 in a later session) and it never pollutes any repository.

Use repository storage only when the user or instructions ask for it: `<repository-root>/plans/<unique-name>/`, so the plan becomes part of the repository's history.

Executed staged phase-1 artifacts (analysis findings, the design decision record, and any receipt too large for the tracker) are written into the same initiative directory at `plans/<unique-name>/artifacts/`, using the artifact templates `assets/records/plan-artifact-findings.md` and `assets/records/plan-artifact-design.md`. Colocation keeps plan, tracker, evidence, and phase-2 document survivable together; a citation pointing outside the initiative directory is a smell.

A direct spike plan (the deliverable is an answer, not a change) writes its answer artifact beside the plan and tracker at `plans/<unique-name>/answer-<unique-name>.md`; later initiatives cite that artifact as evidence.

A plan file path explicitly provided by the user or task context always wins over both defaults; normalize its name per the Plan File Rule.

## Plan Paths Report

After generating any plan file (direct plan, staged phase-1 plan, or staged phase-2 plan), the final reply in the chat MUST include a copy-pasteable paths block in this shape:

    Plan file: <absolute path>
    Status tracker: <absolute path>
    Next: run $per-execute with the plan file above

For a staged phase-1 plan, also state that the phase-2 plan file is generated only after the phase-1 to phase-2 handover passes, and show the reserved phase-2 path. For a staged phase-2 plan, the paths block targets the phase-2 plan file, which is the loop's execution target.

## Next-action line (mandatory final line)

The reply MUST end with a ready-to-copy-paste prompt for the next required action as the very last line, in a fenced code block so the user can copy it exactly:

```
@per-execute <absolute plan file path>
```

Replace <absolute plan file path> with the plan file's absolute path written with forward slashes on every platform: forward slashes are native on Linux and macOS and accepted by Windows tooling alike (for example C:/Users/name/.local/share/opencode/<projectname>/plans/<unique-name>/plan-<unique-name>.md on Windows, or /home/name/.local/share/opencode/<projectname>/plans/<unique-name>/plan-<unique-name>.md on Linux and macOS). Wrap the path in double quotes when it contains spaces. The execution target is: the direct plan after its generation, the phase-1 plan after its generation, or the phase-2 plan after the handover passes. This line is mandatory on every reply that produces or normalizes a plan; no prose may follow it.

## Status Tracker Rule

Create one separate status tracker for every plan. Name it `status-<plan-topic>.md`, place it beside the plan unless task context requires another location, and declare its exact relative path under a `## Status Tracker` section in the plan.

Load `assets/templates/plan-status-template.md` to create the tracker. The tracker owns mutable fields: owner, status, timestamps, execution notes, evidence, blockers, and next action. The plan owns stable fields: goal, scope, constraints, task definitions, dependencies, verification, related artifacts, and completion criteria.

Do not duplicate mutable task state in the plan. Amend the plan only when scope, task decomposition, dependencies, verification, related artifacts, or acceptance criteria change.

## Output Standard

Write the plan in markdown with short, scan-friendly sections and concrete task wording. Every actionable task must be small enough that `$per-execute` can either execute it directly as one slice or split it once into obvious subtasks. Put task status and other mutable facts only in the declared status tracker.

The plan must be execution-first, not discussion-first.

## Plan Mode Routing

Route on two axes, in order. Every rule in this SKILL.md applies to all four paths.

1. Phase structure:
   - Direct: analysis and design can be completed inline during planning with confidence and citations; the produced plan IS the execution plan. Load `assets/modes/plan-mode-direct.md` and follow it.
   - Staged: the design is evidence-gated; analysis and design must execute first and the execution plan is hydrated from their outcomes through a handover. Load `assets/modes/plan-mode-staged.md` and follow it.
2. Approach lane:
   - Generic: bounded work without lifecycle phases. Templates: `plan-generic-direct-01.md`, `plan-generic-direct-spike-01.md` (answer-deliverable spikes), `plan-generic-staged-01.md`, `plan-generic-staged-02.md`.
   - SDLC: work spanning the software lifecycle (analysis through maintenance). Templates: `plan-sdlc-direct-01.md`, `plan-sdlc-staged-01.md`, `plan-sdlc-staged-02.md`.

Prefer direct when viable: it is one planner pass with no executed analysis stage. Escalate to staged only when the design is evidence-gated. A spike (an answer-only investigation whose deliverable is the answer itself) is always a direct generic plan, never a staged phase 1: its analysis is the product, not a gate to execution.

Decide both axes from the user's request and the task context. When either axis is genuinely not clear (the work could be bounded or lifecycle-spanning, the design could be inline-completable or evidence-gated, or the user's intent leaves the plan shape open), ASK the user before planning instead of guessing: use the question tool, present the viable paths with their tradeoffs, and include a recommendation. Never silently pick a path the request leaves open; a wrong guess produces a plan in the wrong shape. Ask the same way when a mid-planning mode switch would change the plan's shape.

For every plan in any path, load `assets/templates/plan-status-template.md`, create the separate status tracker, and declare its path in the plan's `## Status Tracker` section.

If the chosen structure or lane proves wrong mid-planning (a direct plan hits an evidence-gated unknown; a staged plan turns out completable inline; a generic plan turns out to span the lifecycle), stop before writing speculative entries and re-plan under the correct path.

## Task Writing Rules

Write tasks so the loop skill can select and execute them with minimal interpretation.

Every actionable task must:

- use a stable task ID such as `T1`, `T2`, `T3`
- start with a concrete verb
- describe one bounded behavior, artifact, or one tightly related task group
- identify the relevant files, modules, packages, systems, or surfaces
- include explicit dependencies
- include explicit verification
- include explicit related-artifact expectations when applicable

Do not write vague tasks such as:

- `work on backend`
- `improve architecture`
- `fix tests`
- `update docs`

Write bounded tasks such as:

- `T3 [ready] Add request validation for invoice creation payloads in the API service`
- `T4 [ready] Add regression checks for invalid invoice creation payloads`
- `T5 [ready] Update the public usage example and release notes for invoice validation`

## Slice Compatibility Rules

Design the plan so `$per-execute` can choose a related slice safely.

Make related tasks obvious by grouping them through:

- shared domain, package, or artifact family
- direct dependency chain
- shared verification path
- shared related-artifact impact

Keep task groups small. A valid slice usually contains:

- one primary execution task
- its directly related validation work
- its directly related artifact updates when they are required

If a task is too large, split it before finishing the plan. Do not leave decomposition to the execute skill unless the split is trivial.

## Status Tracker Rules

Use only these explicit statuses in the separate status tracker:

- `ready`
- `in progress`
- `blocked`
- `done`
- `deferred`

Do not use ambiguous states such as:

- `next`
- `later`
- `maybe`
- `ongoing`

If a tracker entry is blocked, always include:

- the exact blocker
- whether another unblocked task exists
- the next actionable step

## Verification Rules

Every actionable task must define how completion will be checked.

Verification fields must identify:

- the concrete check, test, review, or command to run when known
- the expected success condition
- the evidence that should be recorded back into the plan

Do not leave verification as `check later` or `validate`. Name the concrete validation surface when known.

## Related Artifact Rules

For every task that changes a behavior, process, interface, document, script, or operational expectation, add explicit related-artifact work in the task details.

Examples of related artifacts:

- documentation
- release notes
- changelog
- plans
- dashboards
- runbooks
- examples
- generated outputs

Related artifact work must not be left implicit.

## Completion Criteria Rules

End the plan with a `Completion Criteria` section that defines when the whole plan is done. Use concrete completion checks such as:

- all tracker entries are moved to `done`, `blocked`, or `deferred`
- all required verification evidence has been recorded in the tracker
- all required related artifacts are updated
- all blockers are either resolved or explicitly documented with next actions

## Normalization Rules

When rewriting an existing weak plan:

- preserve valid task content
- rename the file to `plan-*.md` if it does not already follow that convention
- remove vague or duplicate tasks
- split oversized tasks
- extract mutable statuses, execution notes, evidence, and blockers into the declared status tracker
- add missing dependencies, verification, and related-artifact fields to the plan
- keep the final plan concise and execution-ready

Do not preserve bad structure just because it already exists.

## Guardrails

Do not:

- produce high-level strategy without executable tasks
- omit the declared status tracker
- omit dependencies for blocked or ordered tasks
- omit related-artifact expectations when they are required
- leave task wording broad enough that multiple unrelated executions would satisfy it

Do:

- optimize for loop execution
- make the next valid slice obvious
- make blockers explicit
- make completion evidence easy to append later
- write the plan so another agent can continue it without extra explanation

## Output Pattern

When using this skill:

1. determine the correct plan file
2. identify the goal and boundaries
3. decompose the work into loop-compatible slices
4. create the separate status tracker and write its path in the plan
5. write dependencies, verification, and related-artifact fields in the plan
6. ensure the next slice is obvious from the plan plus tracker
7. ensure overall completion criteria are explicit
8. end with the Plan Paths Report and the mandatory next-action line (the fenced copy-paste prompt that starts `$per-execute`)

## Autonomy

Run the whole process without user intervention unless: a hard blocker stops safe progress, a decision is genuinely the user's to make, a staged FAIL verdict needs restart approval, or the user asked to be involved. Delegate each phase's work to subagents (planning to the analysis-design tier, execution to the executor lanes, review to an independent session) unless the user asks otherwise. Never stall waiting for input that is not actually required.
