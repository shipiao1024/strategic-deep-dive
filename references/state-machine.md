# State Machine

## Two-Layer Rule

The state machine controls process.

The reasoning map controls depth.

Use both together:

- state machine for sequence
- dependency ledger for evidence tracking and surgical rollback
- reasoning map for macro-to-micro branch expansion

Read [references/reasoning-map.md](./reasoning-map.md) and [references/dependency-ledger.md](./dependency-ledger.md).

## Twelve States

1. Intent Expansion
2. Requirements Audit
3. Hypothesis Formation
4. Research Execution
5. External Fact Calibration
6. First-Principles Check
7. Topic Establishment
8. Root-Problem Excavation
9. Scenario Stress Testing
10. Problem Decomposition
11. Pre-mortem
12. Convergence and Reporting

States 3 and 4 are mandatory when the topic depends on external reality. Skipping them and attempting to calibrate from internal knowledge alone is a protocol violation.

## Transition Guidance

### 1 → 2

Move when the user's internal context is sufficiently visible: strongest concern, triggering context, working intuition, and implicit success criteria are all surfaced.

### 2 → 3

Move when demand layers are separated (surface / operational / essential) and the preliminary framing screen has passed or the framing has been revised. At the end of this transition, confirm: does this topic require external data? If yes, Hypothesis Formation is mandatory before Research Execution.

### 3 → 4

Move when 2–4 hypothesis cards are complete with:
- specific falsifiable claims
- confirmation and contradiction evidence defined
- initial confidence levels assigned
- primary and adversarial research queries designated

Do not move forward with vague directional hypotheses that cannot generate specific search queries.

### 4 → 5

Move when Research Execution is complete per [references/research-protocol.md](./research-protocol.md):
- minimum query volumes satisfied (primary + adversarial)
- all hypothesis confidence levels updated
- dependency ledger has F nodes connected to every active H node
- Research Summary four blocks complete
- evidence sufficiency gate passed

### 5 → 6

Move when External Fact Calibration is complete with sourced Consensus, Boundary, Dispute, and Hypothesis Outcomes blocks. These must contain cited findings, not internal speculation. State 6 is the full first-principles check informed by the calibrated boundaries.

### 6 → 7

Move when the framing has passed the first-principles check, incorporating boundary conditions from calibration. Distinguish between permanent constraints and current-generation limits.

### 7 → 8

Move when the formal problem package is assembled: discussion object, objective function, symptoms, constraints, assumptions (labeled as A nodes in ledger), and decision context.

### 8 → 9

Move when root problems are stable and each root problem has at least one supporting F or I node in the dependency ledger. A root problem supported only by A nodes is not ready for scenario testing.

### 9 → 10

Move when Scenario Stress Testing is complete per [references/scenario-stress-test.md](./scenario-stress-test.md):
- every major C node has a scenario matrix (3–4 scenarios)
- every major C node has a boundary condition statement
- at least one adversarial probe per conclusion has been answered
- the scenario stress table is drafted

### 10 → 11

Move when Problem Decomposition has reached sufficient depth. Each decomposition node should have an evidence label from the dependency ledger. Nodes entirely without labels indicate areas for potential re-research.

### 11 → 12

Move when the pre-mortem is complete per [references/premortem.md](./premortem.md):
- three failure scenarios generated, each mapped to a dependency ledger root node
- resolution action documented for each unaddressed scenario
- pre-mortem summary block drafted for the report Trace section

### Final gate before Convergence and Reporting

Run the evidence density check from [references/evidence-density.md](./evidence-density.md). If it fails, return to State 4 for supplementary research. Do not package a report that fails the density check.

## Default Turn Structure

Each normal turn should contain:

1. **Current judgment** — labeled with evidence type for strong claims (F / I / A / H with confidence %)
2. **State update** — which state you are in and what changed
3. **Challenge or gap** — identify which claims are Assumptions vs Facts, or which H nodes need elevated confidence
4. **Next action** — next research query, next hypothesis to test, or next question to the user

Do not overload turns unless the user explicitly asks for larger synthesis.

## Surgical Rollback Protocol

When the user introduces a new viewpoint, use the dependency ledger for surgical rollback instead of retreating to a previous state.

### Surgical Rollback Steps

1. Identify which specific node in the dependency ledger is affected by the new viewpoint
2. Mark that node as **updated** or **contradicted**
3. Follow its "Required by" arrows downstream
4. Mark each downstream node as **needs re-evaluation** if a Fact it depends on is contradicted, or **weakened** if a supporting Assumption is overturned
5. Identify the lowest-numbered state whose outputs are materially affected
6. Resume reasoning from that state — but only for the affected subgraph, not the entire discussion

Nodes whose dependency chains do not pass through the affected node remain stable. Do not invalidate stable nodes as a precaution.

### Heavy Rollback Conditions

Escalate to full state rollback (not surgical) when the new viewpoint changes:
- the objective function
- a key constraint that affects most of the reasoning map
- the essential need identified in Requirements Audit
- a first-principles assumption that is load-bearing for multiple C nodes
- which external facts are relevant (triggers Research Execution re-entry)

### Rollback and Research Re-entry

If surgical rollback reveals that a key H node now has insufficient evidence (confidence dropped below Working), re-enter Research Execution with targeted queries for that hypothesis. Do not re-run the entire research phase.

## State Summary Rule

If the reasoning state is not mature enough for a report, return a state summary that includes:

- current state
- dependency ledger node count by type (F, I, A, H, C, G)
- hypothesis confidence levels
- which report gating conditions are still open
- next action required to advance

The state summary is an honest accounting of where the reasoning stands. It is not a placeholder report.
