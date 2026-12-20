# Plan-Execute-Review (PER)

**Plan → Execute → Review**

A workflow for AI agents, packaged as four loadable skills. PER takes an initiative from idea to independently verified completion: a planner that writes execution-ready plans, an executor that works in verified slices without stopping to chat, and a reviewer that is never the agent that did the work. It is domain-agnostic: at home in the software lifecycle, but just as effective on research, documentation, operations, or any other multi-step task an agent can execute and verify.

The whole package is plain markdown. No runtime, no dependencies, no build step.

## Why

PER targets the failure modes that make agent-driven work unreliable:

- **Vague plans.** "Improve the backend" style tasks that any number of unrelated executions would satisfy. PER plans are execution-ready or not written: bounded tasks with stable IDs, explicit dependencies, explicit verification, and explicit related-artifact work.
- **Spec and state soup.** Mutable status smeared through the plan until nobody can tell what was decided versus what happened. PER keeps a stable plan and a separate status tracker; the plan changes only when the specification changes.
- **Self-review.** The agent that wrote the code declares it done from memory. PER requires an independent reviewer that re-reads every cited artifact from disk before judging; a criterion judged from recall is a fail, not a pass.
- **Premature stopping.** Agents that stop after one slice because the next one needs thought. PER's executor refines and continues, and hands back only at a phase boundary, a hard blocker, or completion.
- **Untracked handoffs.** Cross-session state that lives in a chat transcript. PER writes durable artifacts on disk: findings, design decisions, handover records, review records. A later session can pick up the initiative from files alone.

## Not only for coding

PER handles the full software lifecycle when that is the work, but nothing in it is tied to source code. The two approach lanes shape the plan, not the subject matter:

- **SDLC lane**: for initiatives spanning the software lifecycle (analysis, design, execute, test, deploy, maintain).
- **Generic lane**: for bounded work of any kind - incident investigations, documentation overhauls, migration research, ops runbooks, vendor evaluations, content production.

The phase skills impose no coding, documentation, research, or operations standards of their own; companion skills supply the rules for your domain. If an agent can do the task and produce verifiable evidence, PER can plan, execute, and review it.

## The skills

| ID | Role |
| --- | --- |
| `per` | Orchestrator. Routes the work (direct vs staged), chains the three phase skills, and runs the whole process without check-ins. |
| `per-plan` | Planner. Produces a stable execution plan plus a separate status tracker. Routes between direct and staged modes and generic and SDLC lanes. |
| `per-execute` | Executor. Runs the plan in small verified slices, keeps the tracker synchronized, and continues until the phase is actually done. |
| `per-review` | Reviewer. Runs the phase-1 to phase-2 handover for staged work and the final review for everything, writing durable verdict records. |

The phase skills (`per-plan`, `per-execute`, `per-review`) work standalone for manual control; `per` is the proxy for when you want the whole chain driven.

The package also ships an always-on routing instruction, `instructions/per-routing.md`, that points multi-step plan, execute, and review work at the PER skills.

Delegation ships as four agent lanes under `agents/`: `per-orchestrator` drives the whole chain, while `per-planner`, `per-executor`, and `per-reviewer` each wrap one phase skill. Each lane is a thin persona that loads its sibling skill and adds no procedure of its own, so phases can run in isolated contexts and reviews stay independent of execution.

## How a run works

Two routing axes decide the shape of the work:

1. **Phase structure.** Direct when analysis and design can be completed inline during planning with citations: the plan IS the execution plan and one cycle follows. Staged when the design is evidence-gated: phase 1 executes analysis and design, a handover review gates the result, and the phase-2 execution plan is hydrated from that evidence. Phase 2 never starts on a FAIL verdict.
2. **Approach lane.** Generic for bounded work, SDLC for work spanning the lifecycle (analysis through maintenance). The lane selects the plan template, not the domain.

### Direct flow (one cycle)

```mermaid
flowchart TD
    Start([User request]) --> P1[per-plan]
    P1 --> X1[per-execute]
    X1 -.->|amend plan| P1
    X1 --> R1{per-review}
    R1 -->|PASS| Done([Done])
    R1 -->|FAIL| Fix[fix dispatch] --> X1
    Fix -.->|fix tasks| P1
```

### Staged flow (two cycles)

```mermaid
flowchart TD
    Start([User request]) --> P1[per-plan: phase 1]
    P1 --> X1[per-execute: phase 1]
    X1 -.->|amend plan| P1
    X1 --> H{per-review: handover}
    H -->|PASS| P2[per-plan: phase 2]
    P2 --> X2[per-execute: phase 2]
    X2 -.->|amend plan| P2
    X2 --> R2{per-review: final}
    R2 -->|PASS| Done([Done])
    R2 -->|FAIL| Fix[fix dispatch] --> X2
    Fix -.->|fix tasks| P2
    H -->|FAIL| Fix2[fix dispatch] --> P1
```

Dashed arrows are in-place plan updates, never a re-planning pass: the executor amends the plan mid-run (specification changes and task splits), and a failed review's fix slice is recorded as plan tasks before it executes. Verification happens inside every slice; formal review stays at the gates.

Both phases of a staged initiative and their review records share one initiative directory, so any later session can reconstruct the full state from disk.

## What a run produces

Everything lives in one initiative directory, `plans/<unique-name>/` (session storage by default, repository storage only if you ask for it):

```text
plans/<unique-name>/                        one directory per initiative (both phases share it)
  plan-<unique-name>.md                     direct plan: IS the execution plan (per-plan)
  plan-<unique-name>-01-analysis-design.md  staged phase-1 plan: analysis + design (per-plan)
  plan-<unique-name>-02-execution.md        staged phase-2 plan: hydrated from phase-1 evidence (per-plan)
  status-<unique-name>.md                   status tracker: mutable state, spans both phases (per-plan, updated by per-execute)
  artifacts/                                staged phase-1 evidence
    findings-<unique-name>.md               analysis findings, one section per executed entry (per-execute)
    design-<unique-name>.md                 design decision record (per-execute)
  handover-<unique-name>.md                 phase-1 to phase-2 handover verdict (per-review)
  review-<unique-name>.md                   final review verdict (per-review)
```

Every plan entry carries its verification method; every verdict row cites the evidence that was re-read from disk; every record becomes immutable once its verdict is written.

## Installation

The skills use the standard `SKILL.md` format (YAML frontmatter with `name` and `description`), so they install in any harness that loads that format. Every such harness supports the same three basic moves; pick whichever fits how you work:

1. **Register a skills source.** Clone this repository and add its `packages/Plan-Execute-Review/skills` directory to the harness's configured skill locations. Updates are then just `git pull`.
2. **Install into one project.** Copy the four skill folders (`per`, `per-plan`, `per-execute`, `per-review`) into that project's skills directory. PER is available in that project only.
3. **Install for all projects.** Copy the same four folders into the harness's user-level (global) skills directory.

Move 1, clone the repository:

```sh
git clone https://github.com/AiPrimitivesStudio/Plan-Execute-Review.git
```

Then register `packages/Plan-Execute-Review/skills` as a skill location, the way your harness documentation describes.

Moves 2 and 3, from the repository root:

```sh
cp -r packages/Plan-Execute-Review/skills/*  <your-skills-directory>/
```

Which directory that is (project-level or user-level) is defined by your harness; consult its documentation for the exact path.

Skill IDs are derived from the folder names, so after any of the three moves you get `per`, `per-plan`, `per-execute`, and `per-review`.

## Usage

**Full chain.** Ask for the outcome; the orchestrator handles the rest:

```text
@per take this end to end: add OAuth device login to the CLI
```

`per` plans, executes, and reviews without check-ins. It comes back to you only for a hard blocker, a decision that is genuinely yours, or a staged FAIL verdict that needs restart approval. When the final review passes, it closes with: `Fully complete - no further action required.` The identical chain drives non-coding work too, for example:

```text
@per take this end to end: audit our vendor contracts and produce a renewal recommendation report
```

**Phase by phase.** Invoke the phase skills directly:

```text
@per-plan create an execution plan for migrating the invoice API to v2
```

The planner ends its reply with a copy-pasteable next action pointing at the plan file, for example:

```text
@per-execute <home>/.local/share/<harness>/myapp/plans/invoice-api-v2/plan-invoice-api-v2.md
```

And the executor hands back to the reviewer the same way:

```text
@per-review <home>/.local/share/<harness>/myapp/plans/invoice-api-v2/plan-invoice-api-v2.md
```

Each skill's reply ends with the exact prompt for the next step, so driving a run is mostly pasting the last line back.

**Pair with companion skills.** `per-plan` and `per-execute` are deliberately generic: they define the workflow, not your domain standards. Add your own companion skills (TDD, documentation standards, release policy) and they compose with PER naturally.

## Design principles

1. **Execution-ready or not written.** Plans decompose into bounded, verifiable tasks before any execution starts; downstream work is never planned before its evidence exists.
2. **Stable specification, mutable state.** The plan holds goal, scope, tasks, and criteria; the tracker holds owner, status, timestamps, evidence, and blockers.
3. **Evidence over recall.** Every verdict is grounded in artifacts re-read from disk at review time. Memory is not evidence.
4. **Independent review.** The reviewer must not be the executor. A review from the executor's own memory is the failure mode PER exists to retire.
5. **Immutable verdicts.** Handover and review records are written before the verdict is announced and never modified after.
6. **Bounded autonomy.** The chain runs without babysitting; escalation is reserved for hard blockers, genuine user decisions, and staged FAIL restarts (explicit approval required, capped at 2 iterations).
7. **Fleet-friendly.** The staged mode asset includes a dispatch mapping: planning and analysis to a strong analysis tier, execution to executor lanes, review to an independent session. On a single-agent harness, hand each phase to a fresh session instead.

## Requirements

- Any agent harness that loads `SKILL.md` skills.
- Subagent support is recommended (`per` dispatches phases to separate agents and enforces reviewer independence); without it, run each phase in a fresh session.
- Nothing else. The package is markdown only.

## Repository layout

```text
packages/Plan-Execute-Review/
  instructions/
    per-routing.md        always-on routing instruction for the PER skills
  agents/
    per-orchestrator.md   lane agent: drives the whole PER chain
    per-planner.md        lane agent: runs the per-plan skill in an isolated context
    per-executor.md       lane agent: runs the per-execute skill in an isolated context
    per-reviewer.md       lane agent: runs the per-review skill in a fresh review context
  skills/
    per/
      SKILL.md
    per-plan/
      SKILL.md
      assets/
        modes/            plan-mode-direct.md, plan-mode-staged.md
        templates/        plan templates (generic and SDLC lanes, direct and staged phases), status tracker template
        records/          analysis findings and design decision record templates
    per-execute/
      SKILL.md
    per-review/
      SKILL.md
      assets/
        modes/            review-staged.md, review-final.md
        records/          phase handover record and review record templates
```

## License

MIT. See [LICENSE](LICENSE).
