# [Project or Initiative Name] Review Record

> Generate this document when per-review runs its final review on a completed plan (a direct plan or a staged phase-2 execution plan), from the procedure described in `review-final.md`. It is the durable record that the plan's completion criteria were independently verified against evidence re-read from disk (PASS or FAIL), so the completion decision can cross sessions without relying on recall. Persist it in the initiative directory beside the plans and tracker; do not modify it after the verdict is recorded.

## Reviewed Plan (read-only)
- Reviewed plan file: [path to `plans/<unique-name>/plan-<unique-name>.md` or the phase-2 plan file]
- Status tracker: [path to `plans/<unique-name>/status-<unique-name>.md`]
- Review date: [YYYY-MM-DD HH:MM timezone]
- Reviewer: [agent or person - must not be the executor; note the session or subagent identity]

## Completion-Criteria Checklist

> One row per Completion Criteria item from the reviewed plan. Each verdict must cite evidence re-read from disk at review time (tracker entry, receipt, or artifact path); a criterion with no citation is a fail, not a pass.

| Completion criterion (from the plan, copied verbatim) | Verdict | Evidence citation |
|---|---|---|
| [criterion 1, copied verbatim from the plan] | pass | fail | [tracker entry / receipt path / artifact path] |
| [criterion 2, copied verbatim from the plan] | pass | fail | [tracker entry / receipt path / artifact path] |

## Acceptance-Check Results

- [Check, test, review, or command named by the plan, with the exact invocation and its result: pass | fail]
- [Check, test, review, or command named by the plan, with the exact invocation and its result: pass | fail]

## Scope-Discipline Findings

- Unrequested work (changes outside the plan and its related-artifact expectations): [none | list with file paths and the discrepancy]
- Unsupported completion claims (entries marked done without supporting evidence): [none | list with entry IDs and the evidence gap]

## Verdict

- Verdict: [pass | fail]
- On pass: the initiative is fully complete - no further action required.
- On fail: each finding becomes a bounded fix dispatch to `@per-execute` (the fix slice); a fresh review record is written after the fix lands and its verdict supersedes this one.
