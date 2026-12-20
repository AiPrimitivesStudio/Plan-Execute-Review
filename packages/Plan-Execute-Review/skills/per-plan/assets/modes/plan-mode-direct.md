# Direct plan mode

Use this mode when analysis and design can be completed inline during planning with confidence: the work is bounded, the planner can investigate directly (read, grep, cite evidence), and every design decision can be made and cited at planning time. All common rules in SKILL.md apply unchanged; this asset adds the inline-investigation procedure and the lane template selection.

## Procedure

1. Investigate inline: read the relevant code and docs with your own tools; gather the evidence each design decision needs and cite it (file paths, measurements, receipts from earlier work). Do not delegate investigation tasks - complete the analysis and design during planning yourself.
2. Make the design decisions during planning and record them under Planning Outcomes with their citations. No recall-based conclusions: a design decision without a citation is rejected.
3. Write the execution plan directly: this document IS the execution plan. Every task entry must cite at least one Planning Outcome; an uncited entry is rejected and removed.
4. End the reply with the Plan Paths Report from SKILL.md.

## Template selection (approach lane)

- Generic lane (bounded work, no lifecycle phases): load `assets/templates/plan-generic-direct-01.md`, or `assets/templates/plan-generic-direct-spike-01.md` when the deliverable is an answer or decision (see Spike plans below). Both contain Goal, Scope, Constraints, Planning Outcomes, Status Tracker, Task Details, and Completion Criteria; analysis and design live only in Planning Outcomes.
- SDLC lane (work spanning the software lifecycle): load `assets/templates/plan-sdlc-direct-01.md`. It contains only execution phases (Execute, Test, Deploy, Maintain) grounded in cited Planning Outcomes; there are no executable Analysis or Design sections, and no spike variant (a terminal analysis spans no lifecycle phases).

## Spike plans (direct generic variant)

A spike is a direct generic plan whose deliverable is an answer or decision, not a change: investigations, feasibility studies, options analyses, brainstorm syntheses. Load `assets/templates/plan-generic-direct-spike-01.md` instead of the standard generic direct template; the procedure above is unchanged.

- The template adds the question framing, a budget, decision criteria stated before options are assessed, an evidence standard, and the answer artifact at `plans/<unique-name>/answer-<unique-name>.md`.
- Budget exhaustion is a valid terminal state: deliver the partial answer with its open questions recorded, never guess.
- The spike closes at the final review like any direct plan. If the answer calls for work, that work opens a new initiative citing the answer artifact as evidence; never mutate a spike plan into an execution plan.
- For divergent (brainstorm) spikes, add option-generation tasks before assessment, give the decision criteria an option floor, and keep ranking in the synthesis task.

## Mode switch

If investigation reveals the design is evidence-gated (verification requires executed probes producing artifacts, or the design depends on outcomes that must be executed rather than read), stop before writing speculative entries and re-plan under the staged mode.
