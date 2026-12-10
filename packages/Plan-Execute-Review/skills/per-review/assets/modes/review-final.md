# Final review (direct plans and staged phase-2 plans)

> Use this procedure when per-review is invoked on a completed plan that is either a direct plan or a staged phase-2 execution plan. The reviewer must not be the executor: run in a fresh session or dispatch an independent subagent. This procedure converts claimed completion into verified completion.

## Verification rules

- Re-read every cited evidence artifact from disk before judging: the reviewed plan, its status tracker, and every receipt, artifact, or file path they cite. No recall: a criterion judged from memory is a fail, not a pass.
- Re-run the acceptance checks or tests the plan names: the concrete checks, tests, reviews, or commands the plan's verification fields and completion criteria define. Record the exact invocation and its result for each run. A named check that is not re-run is a fail for the criterion it verifies.
- Review scope discipline: compare the actual changes against the plan. Flag unrequested work (changes outside the plan's task entries and their related-artifact expectations) and unsupported completion claims (entries marked done whose re-read evidence does not support them).

## Procedure

1. Load the reviewed plan file and its declared status tracker from the initiative directory `plans/<unique-name>/`; read both from disk.
2. Read the plan's Completion Criteria and each entry's verification expectations; re-read every cited evidence artifact.
3. Verify each Completion Criterion against the re-read evidence, one verdict row per criterion: the criterion copied verbatim from the plan, a pass or fail verdict, and the re-read citation.
4. Re-run the acceptance checks or tests the plan names; record each run's exact invocation and result.
5. Review scope discipline: the actual changes against the plan; flag unrequested work and unsupported completion claims as findings.
6. Populate the review record by loading `assets/records/review-record.md`: the Reviewed Plan block, the Completion-Criteria Checklist, the Acceptance-Check Results, the Scope-Discipline Findings, and the reviewer identity and timestamp.
7. Record the overall verdict: PASS when every criterion passes, every re-run check passes, and there are no findings; FAIL otherwise.
8. Write the record to `plans/<unique-name>/review-<unique-name>.md` in the initiative directory. Never modify the record after the verdict is recorded.

## Verdict semantics

- PASS: end the reply with the final statement, outside a code block: Fully complete - no further action required.
- FAIL: each finding becomes a bounded fix dispatch to `@per-execute` (the fix slice: the finding, the affected plan entries, and the evidence gap); emit the fix fence as the reply's final line. After the fix lands, re-review with this same procedure, writing a fresh review record; the re-review's verdict supersedes the failed one.
