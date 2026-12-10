# [Project or Initiative Name] Phase-1 to Phase-2 Handover Record

> Generate this document ONLY at the Phase-1 to Phase-2 Handover of a staged plan, from the verification procedure described in `review-staged.md`. It is the durable record that the Phase-1 to Phase-2 Handover actually passed (or failed), so the handover decision can cross sessions without relying on recall. Persist it in the initiative directory beside the plans and tracker; do not modify it after the verdict is recorded.

## Phase-1 Reference (read-only)
- Phase-1 plan file: [path to `plans/<unique-name>/plan-<unique-name>-01-analysis-design.md`]
- Status tracker: [path to `plans/<unique-name>/status-<unique-name>.md`]
- Handover date: [YYYY-MM-DD HH:MM timezone]
- Handover performed by: [agent or person]

## Exit-Criterion Checklist

> One row per Phase-1 Exit Criteria item from the phase-1 plan. Each verdict must cite evidence re-read from disk at handover time (tracker entry, receipt, or artifact path); a criterion with no citation is a fail, not a pass.

| Exit criterion (from the phase-1 plan) | Verdict | Evidence citation |
|---|---|---|
| [criterion 1, copied verbatim from the plan] | pass | fail | [tracker entry / receipt path / artifact path] |
| [criterion 2, copied verbatim from the plan] | pass | fail | [tracker entry / receipt path / artifact path] |

## Entry Audit

- Every phase-1 entry is terminal (done or explicitly deferred): [yes | no - list the non-terminal entries]
- Every terminal entry has verification evidence recorded in the tracker: [yes | no - list the gaps]
- The design decision artifact exists at a citable path: [yes - path | no]

## Verdict

- Verdict: [pass | fail]
- On pass: phase-2 planning may start; the reserved phase-2 document path is [path to `plans/<unique-name>/plan-<unique-name>-02-execution.md`]
- On fail: phase-2 planning must NOT start; go to the failure and restart policy in `plan-mode-staged.md`

## Restart Ledger

- Phase-1 restarts so far: [0 | 1 | 2]
- User approval for any restart on record: [yes - where recorded | not applicable]
- Hard stop reached (2nd iteration complete): [no | yes - a 3rd restart must be refused]
