# Output Contract

## Core Rule

The skill has four output modes:

- reasoning-process output
- state summary output
- convergence draft output
- final packaging output

Do not mix them casually.

## Reasoning-Process Output

During live co-thinking, use process-oriented structures such as:

- current judgment
- state update
- challenge or gap
- next question
- rollback note
- comparison branch

These are scaffolding. They are allowed during exploration.

## State Summary Output

Use when the state machine is still materially incomplete.

Required content:

- current state
- dependency ledger node counts
- hypothesis confidence levels
- which report gates remain open
- next action required to advance

State summary is honest process accounting. It is not a miniature report.

## Convergence Draft Output

Use when the reasoning has matured enough to support decision framing, but the full report gate is not yet satisfied.

Required content:

- current judgment
- stable conclusions
- working hypotheses
- open gaps
- decision boundaries
- next validation actions

Optional content:

- decision tables
- classification tables
- scenario tables
- failure-mode or FMEA skeletons
- page or section outline

Convergence draft is the bridge between reasoning and final packaging. It must be labeled as such.

## Final Packaging Output

Final packaging must not be organized around the reasoning scaffolding.

Unless the user explicitly requests the whole process, final packaging must be structured around:

1. Why
2. What
3. How
4. Trace

The exact template may vary by packaging mode:

- detailed report
- presentation draft
- html review artifact

See:

- [references/report-protocol.md](./report-protocol.md)
- [references/report-modes.md](./report-modes.md)
- [references/report-templates.md](./report-templates.md)

## Why

Explain:

- the real root problem
- why the surface framing is insufficient
- the essential contradiction
- why the issue keeps drifting or being misunderstood

## What

Explain:

- the converged core judgments
- the resulting system definition
- what is stable conclusion vs working hypothesis
- the key boundaries that matter

## How

Explain:

- how to decompose and implement the result
- module / capability / node ownership
- what must be introduced
- what must not be introduced
- costs, constraints, and route boundaries

## Trace

Explain only the most valuable supporting traces:

- key reasoning paths
- strongest counter-arguments
- most important external calibration points
- key unresolved questions

Trace supports the main narrative. It must not dominate it.

## Do Not Leak Scaffolding

Do not let these become the main body of the final report:

- turn-by-turn priorities
- temporary rankings
- state-machine labels
- intermediate branch lists
- open question queues

They can appear only when explicitly requested or when compressed into support material.

## Mode Selection Rule

Choose output mode objectively:

- early or mid reasoning → reasoning-process output
- gates not met and reasoning still immature → state summary
- gates partly open but decision structure already visible → convergence draft
- gates met, or user explicitly asks for deliverable packaging → final packaging

Do not promote convergence drafts into final packaging by tone alone.
