# [Project or Initiative Name] Spike Plan

> Direct spike plan: the deliverable is an answer or decision, not a change. Analysis and design happen during planning, and this document IS the execution plan. Every task entry must cite a Planning Outcome; an entry with no citation is rejected. Nothing in this initiative executes a follow-up: if the answer calls for work, that work opens a new initiative that cites the answer artifact as evidence.

## Goal
- Answer: [the exact question this spike answers]
- Informs: [the decision or next step this answer supports]

## Scope
- In scope: [the investigation, options analysis, or brainstorm to run]
- Out of scope: [any implementation or follow-up work; candidates are listed, never executed here]

## Constraints
- Budget: [time box or maximum probe count; exhausting the budget is a valid terminal state that produces a partial answer]
- Decision criteria: [stated before any options are assessed; what a good answer must satisfy]
- Evidence standard: [what counts as support for a claim; citations to re-readable sources required]

## Planning Outcomes
- [Framing conclusion, cited: how the question decomposes, known facts, source paths]
- [Chosen investigation method and its basis, cited]
- Produced during planning; every task entry below cites at least one of these outcomes. An entry with no citation is rejected.

## Status Tracker
- File: [path to `plans/<unique-name>/status-<unique-name>.md`]
- Mutable state is recorded only in this tracker.

## Task Details

### [ID] [evidence task title]
- Goal: [the specific evidence this task collects or the probe it runs]
- Scope: [...]
- Files, surfaces, or areas: [...]
- Dependencies: [...]
- Cited Planning Outcome: [outcome this entry is based on]
- Verification: [the evidence produced, where it is recorded, and the claim it supports]
- Related artifacts: [the answer artifact section it feeds]

### [ID] Synthesize the answer artifact
- Goal: write `answer-<unique-name>.md` in the initiative directory: the answer, the options assessed against the decision criteria, the recommendation, what would change it, and the residual uncertainty.
- Files, surfaces, or areas: `plans/<unique-name>/answer-<unique-name>.md`
- Dependencies: [every evidence task that feeds the answer]
- Cited Planning Outcome: [the framing outcome that defines the answer shape]
- Verification: every claim cites a re-readable source; the recommendation maps to the decision criteria; open questions are listed.
- Related artifacts: [follow-up candidates recorded as candidate initiatives, not executed]

## Completion Criteria
- The answer artifact exists at `plans/<unique-name>/answer-<unique-name>.md` and answers the Goal question.
- Every claim in the answer cites evidence that can be re-read from disk at review time.
- Options are assessed against the decision criteria; the recommendation states what would change it.
- Residual uncertainty and follow-up candidates are listed; none are executed in this initiative.
- All tracker entries are terminal and the budget usage is recorded.
