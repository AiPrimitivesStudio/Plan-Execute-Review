# [Project or Initiative Name] SDLC Plan - Phase 1: Analysis + Design

> This document plans and gates ONLY the Analysis and Design phases. Execute, Test, Deploy, and Maintain entries are planned in the phase-2 document, hydrated strictly from this phase's executed outcomes. Do not write downstream task entries here.

## Goal
- [one concise statement of the intended outcome]

## Scope
- In scope: [...]
- Out of scope: [...]

## Constraints
- [...]

## Status Tracker
- File: [path to `plans/<unique-name>/status-<unique-name>.md`]
- This single tracker records mutable state for BOTH phases (phase-1 and phase-2 entries); do not create a second tracker in the phase-2 document.
- Mutable state is recorded only in this tracker.

## Phase-1 Exit Criteria (verified at the Phase-1 to Phase-2 Handover)
- [Concrete evidence check, e.g. every Analysis and Design entry is done or explicitly deferred in the tracker]
- [Concrete evidence check, e.g. verification evidence for each entry is recorded in the tracker]
- [Concrete evidence check, e.g. key findings are recorded in `plans/<unique-name>/artifacts/findings-<unique-name>.md` and the design decision in `plans/<unique-name>/artifacts/design-<unique-name>.md`]
- These criteria are what the Phase-1 to Phase-2 Handover verifies against recorded evidence. The phase-2 plan file may not be generated until the handover passes or the user records an explicit exception here.

## Analysis Phase

### [ID] [short task title]
- Goal: [...]
- Scope: [...]
- Files, surfaces, or areas: [...]
- Dependencies: [...]
- Verification: [...]
- Related artifacts: [...]

## Design Phase

### [ID] [short task title]
- Goal: [...]
- Scope: [...]
- Files, surfaces, or areas: [...]
- Dependencies: [...]
- Verification: [...]
- Related artifacts: [...]

## Downstream Planning
- Phase-2 plan file: [reserved path: `plans/<unique-name>/plan-<unique-name>-02-execution.md`, generated only after the handover passes]
- The phase-2 document opens with a P1 Outcomes section citing this phase's receipts and artifacts. Until the gate passes, downstream entries must not exist anywhere.
