# Staged plan mode

Use this mode when the design depends on executed investigation outcomes: analysis and design must run as executed work producing evidence, and the execution plan is hydrated from that evidence. All common rules in SKILL.md apply unchanged; this asset adds the staged procedure, the dispatch mapping, and the restart policy. It applies to BOTH lanes; only the phase templates differ per lane.

## Staged procedure

Never plan execution entries before the analysis and design have actually executed: downstream entries written before evidence exists are speculative and must not exist. The five movements run strictly in order, and the handover between phase 1 and phase 2 is a hard boundary: phase 2 planning starts ONLY after a successful handover.

1. Phase-1 Plan: populate the phase-1 plan template file. Load the lane's staged-01 template (generic: `assets/templates/plan-generic-staged-01.md`; SDLC: `assets/templates/plan-sdlc-staged-01.md`), hydrate ONLY the Analysis and Design phases, and write the phase-1 plan file to the initiative directory as `plan-<unique-name>-01-analysis-design.md` (default session storage per the Plan Storage Rule; repository storage only if the user or instructions ask). Create the single status tracker (it spans both phases). Declare the reserved phase-2 document path in the Downstream Planning section. End the reply with the Plan Paths Report, including the reserved phase-2 path.
2. Phase-1 Execute: execute the phase-1 plan file. Run its Analysis and Design entries, verifying per each entry's verification field; every executed entry must produce a receipt or artifact with a recordable path. Record analysis findings with `assets/records/plan-artifact-findings.md` at `plans/<unique-name>/artifacts/findings-<unique-name>.md` and the design decision with `assets/records/plan-artifact-design.md` at `plans/<unique-name>/artifacts/design-<unique-name>.md`; receipts too large for the tracker also land in `artifacts/`. The handover and the phase-2 plan cite these paths.
3. Phase-1 to Phase-2 Handover: the explicit bridge where analysis and design finish and phase 2 may start only if phase 1 was a success. Run the review skill (`@per-review`) on the phase-1 plan: its staged verification procedure re-reads every cited evidence artifact from disk, writes one verdict row per exit criterion into the handover record, runs the entry audit, and records the PASS or FAIL verdict. A successful handover starts phase 2 planning; an unsuccessful handover goes to the failure and restart policy below, records the fail verdict in the handover record, and phase 2 must NOT start. Escalate to the user ONLY on ambiguity or a real blocker; a clean pass proceeds without interrupting the user.
4. Phase-2 Plan: populate the phase-2 plan template file from phase-1 evidence, only on a PASS verdict in the handover record written by `@per-review`. Load the lane's staged-02 template (generic: `assets/templates/plan-generic-staged-02.md`; SDLC: `assets/templates/plan-sdlc-staged-02.md`), hydrate the P1 Outcomes section from receipts and artifacts first, and write the phase-2 plan file to the same initiative directory as `plan-<unique-name>-02-execution.md`. Every downstream entry must cite a phase-1 outcome; an uncited entry is rejected and removed. No recall-based planning. End the reply with the Plan Paths Report targeting the phase-2 plan file.
5. Phase-2 Execute: execute the phase-2 plan file. Hand it to `$per-execute` as slices.

## Dispatch mapping

- Phase-1 Plan and Phase-2 Plan belong to the analysis-design tier (plan synthesis, evidence citations).
- Phase-1 Execute (analysis and design tasks) belongs to the analysis-design tier, which may dispatch single-command evidence probes to executor subagents.
- Phase-2 Execute belongs to the executor lanes: default executor-mt-02-low, fleet escalation rules apply.

## Failure and restart policy

- Slice failure: bounded repair within the executing tier's discipline.
- Tier failure: escalate one executor tier with recorded justification per fleet rules.
- Systemic incoherence (the phase-2 plan cannot be hydrated coherently from the evidence): restart Phase 1 so the plan can be reviewed.
- Every Phase-1 restart requires explicit user approval. Restarting re-hydrates the phase-1 plan; it never wipes evidence or artifacts already produced. Record each restart in the handover record's Restart Ledger.
- HARD STOP: after the 2nd Phase-1 iteration, refuse a 3rd restart and recommend stopping to rethink the initiative.

## Mode switch

If analysis and design turn out completable inline with confidence and citations (the investigation is readable rather than executable), switch to the direct mode instead of staging and executing a phase 1.
