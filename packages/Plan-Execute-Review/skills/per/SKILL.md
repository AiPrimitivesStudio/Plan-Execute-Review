---
name: per
description: "Run a complete Plan-Execute-Review cycle for an initiative and take it to done without babysitting. Use when the user wants an idea, feature, fix, or investigation driven end-to-end: routes direct (one cycle) or staged (two cycles gated by the phase handover) automatically, delegates each phase to subagents, and only comes back to the user for blockers, decisions, or failures. The phase skills (per-plan, per-execute, per-review) can also be invoked individually for manual control."
---

# PER

## Overview

This skill is the proxy for the Plan-Execute-Review family. One invocation takes an initiative end to end: one Plan-Execute-Review cycle for direct work, two for staged work, without babysitting the user in between. It adds no procedure of its own: it routes, chains the three phase skills, and enforces autonomy. The phase skills (`$per-plan`, `$per-execute`, `$per-review`) also run standalone for manual control; this proxy is for when the user wants the whole chain driven.

## Routing (direct vs staged)

Route on the same two axes as `$per-plan`'s Plan Mode Routing:

1. Phase structure:
   - Direct: analysis and design can be completed inline during planning with confidence and citations; the produced plan IS the execution plan. One cycle follows.
   - Staged: the design is evidence-gated; an analysis+design plan is executed first, and the execution plan is hydrated from its outcomes through the handover. Two cycles follow.
2. Approach lane:
   - Generic: bounded work without lifecycle phases.
   - SDLC: work spanning the software lifecycle (analysis through maintenance).

Prefer direct when viable: it is one planner pass with no executed analysis stage. Escalate to staged only when the design is evidence-gated. This is an inline summary; defer to `$per-plan` for the full routing rules, including the mid-planning mode switch. Ask the user ONLY when the structure or lane is genuinely ambiguous; never silently pick a path the request leaves open. Answer-only investigations (spikes: feasibility, options analysis, brainstorm) are direct generic plans whose deliverable is the answer artifact; they close at the final review like any direct plan, and any follow-up work opens a new initiative citing that answer.

## The Chain

Run the phases in order: Plan (`$per-plan`), then Execute (`$per-execute` on the plan file), then Review (`$per-review`).

- Direct: one cycle - Plan, Execute, Review.
- Staged: Plan, Execute, Review; the phase-1 Review IS the Phase-1 to Phase-2 Handover, and on PASS the chain continues with the phase-2 Plan, Execute, Review.

When running the chain, the phase skills' next-action fences are YOUR internal dispatch instructions for the next phase, not prompts for the user: read each fence and dispatch the next phase accordingly, and do not re-prompt the user between phases. The staged FAIL branch is the exception: a failed handover escalates to the user for the restart decision per `$per-plan`'s restart policy.

Enforce review independence: the reviewer must not be the executor. Dispatch each phase's work to subagents (planning to the analysis-design tier, execution to the executor lanes, review to an independent session) unless the user asks otherwise.

## Autonomy

Run the whole process without user intervention unless: a hard blocker stops safe progress, a decision is genuinely the user's to make, a staged FAIL verdict needs restart approval, or the user asked to be involved. Delegate each phase's work to subagents (planning to the analysis-design tier, execution to the executor lanes, review to an independent session) unless the user asks otherwise. Never stall waiting for input that is not actually required.

## Completion

When the final review returns a PASS verdict, end with the fully-complete statement, outside a code block: Fully complete - no further action required. Follow it with a final report: the plan files produced (with absolute paths), the review records written (handover record for staged, review record for the final review), and the verdicts recorded at each gate. No further action is required from the user after that statement.
