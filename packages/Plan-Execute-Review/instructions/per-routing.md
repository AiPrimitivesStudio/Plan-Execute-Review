# PER Routing

Use the PER skills when work needs multi-step planning, execution of a plan, or review of completed work.

- End-to-end initiative, or the user wants the whole chain driven to done: use `per`.
- Planning only: use `per-plan`.
- Answer-only investigation (a spike: feasibility, options analysis, brainstorm): the deliverable is the answer itself, not a change. Plan it as a direct generic spike plan; if the answer calls for work, that work opens a new initiative citing the answer artifact.
- Executing an existing plan: use `per-execute`.
- Reviewing completed work or a phase handover: use `per-review`. The reviewer must be independent of the executor: run the review in a fresh session or a separate subagent, never in the agent that did the work.
- If the user asks for only one phase, use only that phase skill. Do not force PER for a trivial single-step request that can be handled directly.

When PER applies, plan before executing, keep mutable state in the status tracker rather than the plan, never self-review, and hand back only at a phase boundary, a hard blocker, or completion. Follow each skill's own procedure; this instruction selects the skill, it does not replace its steps.

If a referenced skill is not installed or available, say so plainly and name what is missing instead of improvising the workflow.
