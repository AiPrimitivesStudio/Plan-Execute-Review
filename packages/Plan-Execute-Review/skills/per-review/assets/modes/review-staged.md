# Staged phase-1 review (the Phase-1 to Phase-2 Handover)

> Use this procedure when per-review is invoked on a staged phase-1 plan (Analysis + Design entries only, per `$per-plan`'s staged mode, in either lane). This procedure IS the Phase-1 to Phase-2 Handover: one gate, not two. It owns the verification; the failure and restart policy it defers to is owned by per-plan's staged mode asset `assets/modes/plan-mode-staged.md`.

## Verification rules

- Re-read every cited evidence artifact from disk before judging: the phase-1 plan file, the status tracker, and every receipt or artifact they cite. No recall: a criterion judged from memory is a fail, not a pass.
- One verdict row per exit criterion: copy each Phase-1 Exit Criteria item from the phase-1 plan verbatim, and cite the evidence you actually re-read (tracker entry, receipt path, or artifact path). A criterion with no re-read citation is a fail.
- Run the entry audit: every phase-1 entry is terminal (done or explicitly deferred) with verification evidence recorded in the tracker, and the design decision artifact exists at a citable path.
- Record the verdict: PASS when every criterion passes and the entry audit is clean; FAIL otherwise. Escalate to the user ONLY on ambiguity or a real blocker; a clean pass proceeds without interrupting the user.

## Procedure

1. Load the phase-1 plan file and the status tracker from the initiative directory `plans/<unique-name>/`; read both from disk.
2. Re-read every cited evidence artifact: each tracker evidence entry, each receipt, and each artifact path the plan and tracker reference, including `plans/<unique-name>/artifacts/findings-<unique-name>.md` and `plans/<unique-name>/artifacts/design-<unique-name>.md` when present.
3. Populate the handover record by loading `assets/records/phase-handover-record.md`: the Phase-1 Reference block, one Exit-Criterion Checklist row per criterion (criterion copied verbatim, verdict, re-read citation), the Entry Audit, and the Restart Ledger.
4. Record the overall verdict in the record: pass or fail.
5. Write the record to `plans/<unique-name>/handover-<unique-name>.md` in the initiative directory, beside the plans and tracker.
6. Never modify the record after the verdict is recorded: it is the durable cross-session artifact that phase-2 planning cites as its gate.

## Verdict semantics

- PASS: phase-2 planning may start. Emit the fence `@per-plan hydrate the phase-2 execution plan for the initiative from the phase-1 evidence` as the reply's final line.
- FAIL: phase 2 must NOT start. Record the fail verdict in the handover record, then follow the failure and restart policy in per-plan's `assets/modes/plan-mode-staged.md`: every phase-1 restart requires explicit user approval, restarting re-hydrates the phase-1 plan and never wipes evidence or artifacts already produced, each restart is recorded in the handover record's Restart Ledger, and after the 2nd phase-1 iteration a 3rd restart must be refused and stopping to rethink the initiative recommended. Escalate the restart decision to the user; do not emit a next-phase fence.
