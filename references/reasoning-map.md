# Reasoning Map

## Purpose

The state machine controls flow.
The dependency ledger tracks evidence and enables surgical rollback.
The reasoning map controls depth.

Use all three together. They are complementary, not redundant.

- State machine: prevents chaos in sequencing
- Dependency ledger: prevents evidence drift and enables precise rollback
- Reasoning map: prevents shallow convergence and surface-level conclusions

## Core Rule

For complex topics, maintain a macro-to-micro reasoning tree in parallel with the state machine. Build the tree progressively — do not attempt to construct it fully before discussion begins.

## Six Levels

### 1. Topic Thesis

Define the real topic thesis:
- what is the issue actually about
- what final judgment the work must support

This should be revisited after Requirements Audit. The thesis from Intent Expansion often changes after the demand layers are separated.

### 2. Primary Branches

Split the topic into 3–5 major branches — first-order contradictions or major decision branches.

After Hypothesis Formation, each hypothesis should map to at least one primary branch. If a hypothesis does not map to any branch, either the branch structure is incomplete or the hypothesis is tangential.

### 3. Critical Proof Points

Under each primary branch, extract the 2–4 proof points that determine whether that branch holds.

If a proof point fails, the branch conclusion must be weakened or rewritten. Identify the most load-bearing proof point per branch — this is the primary target for research.

### 4. Research Nodes

**Mandatory for any proof point that makes claims about external reality.**

For each critical proof point, attach a research node before mechanism expansion:

```
Proof Point: [claim]
  └─ Research Node
       Hypothesis targeted: [H node ID from dependency ledger]
       Queries run: [list primary and adversarial queries]
       Key findings: [F node IDs from dependency ledger]
       Confidence update: [hypothesis confidence before → after]
       Direction: [confirms / contradicts / partially confirms / requires more research]
       Outstanding gap: [what additional finding would most change this branch]
```

A branch with proof points that make external-reality claims but have no research nodes is structurally incomplete. Such a branch may appear in the reasoning map but must be labeled **[evidence-thin]** and cannot contribute to Stable Conclusions in the report.

### 5. Mechanism and Evidence

Each critical proof point is expanded through:

- **Mechanism chain**: cause → structural change → downstream consequence → why conclusion follows. First node must be an F or I node from the dependency ledger, not an assertion.
- **Calibration result**: relevant consensus, boundary, or dispute from External Fact Calibration
- **Scenario sensitivity**: does this proof point hold across all scenario cases, or does it fail under a specific stress scenario?
- **Cost or constraint**: quantitative where possible, with source

A mechanism chain whose first node is an A (Assumption) is weak. Label it accordingly and flag for additional research.

### 6. Landing Actions

Each mature branch should land in:
- definition (what this means specifically for the decision)
- ownership (who or what is responsible)
- cutover (decision condition or trigger)
- path (what happens next)

## Node Maturity States

Every branch node should have an explicit maturity state:

| State | Meaning |
|-------|---------|
| **unexpanded** | Not yet analyzed |
| **researching** | Queries running, findings not synthesized |
| **evidence-thin** | Conclusion exists but only A nodes, no F nodes |
| **expanding** | Findings integrated, mechanism being built |
| **scenario-tested** | Scenario matrix complete for this branch |
| **converged** | Stable, F-backed, scenario-tested |
| **awaiting-counterproof** | Conclusion exists, adversarial probe not yet answered |
| **contradicted** | Key F nodes directly oppose the branch conclusion |

**Evidence-thin nodes cannot become Stable Conclusions in the final report.** They may appear only as Working Hypotheses, explicitly labeled.

## Scenario Sensitivity Annotation

After Scenario Stress Testing, annotate each branch with scenario sensitivity:

```
Branch: [name]
Base case: ✓ Holds / ⚠ Partial / ✗ Fails
Stress A [name]: ✓ / ⚠ / ✗
Stress B [name]: ✓ / ⚠ / ✗
Compound: ✓ / ⚠ / ✗
Boundary condition: "This branch holds when X; requires adaptation when Y"
```

This annotation connects the reasoning map to the scenario stress test and the final report's What section.

## Evidence Coverage Check

Run before exiting Root-Problem Excavation:

- How many active branches have at least one F node in their proof point structure?
- How many active branches are evidence-thin (only A nodes)?

If more than one-third of active branches are evidence-thin, re-enter Research Execution before proceeding.

## Extraction Rule

Do not let important technical or empirical points remain buried in prose. If a point materially determines a branch conclusion, promote it to its own node.

Examples:
- a specific adoption rate that changes timeline estimates
- a regulatory constraint that eliminates an option branch
- a boundary condition that changes architecture choice
- a disputed finding that creates a scenario axis

## Reporting Rule

The final report is compressed from mature, scenario-tested branches of the reasoning map. It is not built by summarizing the conversation linearly.

When compressing:
- carry evidence labels from research nodes into the report
- carry boundary condition statements from scenario annotations into the What section
- carry the Fact inventory from research nodes into the Trace section

Do not strip evidence labels when moving from the reasoning map to the report draft.

## Failure Mode

A reasoning map that looks complete but contains no research nodes, or contains only evidence-thin branches, produces reports that are logically coherent but empirically hollow. The map's visual completeness is not evidence that the conclusions are sound.
