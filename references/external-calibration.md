# External Fact Calibration

## Purpose

This state synthesizes the research findings from Research Execution into a structured calibration summary.

External Fact Calibration is not a research state — it is a synthesis state. Research happens in State 4. This state organizes and assesses what the research found.

Do not produce calibration output without completed Research Execution. Do not fill calibration blocks from internal knowledge when search results are insufficient — return to Research Execution and run more queries instead.

## Input Requirement

Before producing calibration output, confirm that Research Execution has passed its evidence sufficiency gate:

- minimum query volumes satisfied
- all H nodes have updated confidence levels
- dependency ledger has F nodes connected to active branches
- Research Summary four blocks exist

If these are not complete, return to Research Execution.

## Four Calibration Blocks

### External Consensus

What multiple independent Tier 1 or Tier 2 sources agree on.

Format: Claim → Source type → Evidence label

Requirements:
- At least two independent sources per consensus claim
- State source type explicitly (e.g., "multiple 2024 industry surveys", "three independent technical benchmarks")
- Label each claim: **[Fact]** if directly sourced, **[Confirmed-Inference]** if derived from multiple Facts
- Do not label a single-source finding as consensus

### External Boundaries

What current technical, operational, ecosystem, regulatory, or product limits actually constrain the answer.

These must be real documented limits, not assumed limits.

Format: Boundary condition → What makes it real → Source → Impact on hypothesis X

Requirements:
- Each boundary must have a cited source type
- State which hypothesis or conclusion the boundary affects
- Distinguish between hard boundaries (physically or legally impossible to bypass) and soft boundaries (currently impractical but potentially surmountable)

### External Disputes

Where credible sources genuinely disagree. Name the competing positions.

Format: Disputed claim → Position A (with source) → Position B (with source) → Why unresolved

Requirements:
- Name specific positions, not vague "different views exist"
- Identify the most important dispute for the current analysis
- Note whether the dispute is likely to resolve (emerging consensus) or is structurally contested
- Each dispute feeds directly into the Scenario Stress Testing state as a scenario axis

Do not use averaged-out language to hide disagreement. Disputes are valuable inputs, not noise.

### Hypothesis Outcomes

For each hypothesis from the Hypothesis Formation state, summarize the calibration result:

```
H-[N]: [claim abbreviated]
Calibration status: [Mainstream / Forward-looking but grounded / Speculative / Contradicted]
Supporting findings: [F nodes that confirm, with source tier]
Contradicting findings: [F nodes that deny, with source tier]
Confidence after calibration: [%] — [Seeded / Preliminary / Working / Supported / Stable]
Key outstanding gap: [what finding would most change confidence]
```

A hypothesis classified as **Contradicted** must be dropped or fundamentally revised before the report. It cannot appear as a Conclusion or Working Hypothesis.

A hypothesis classified as **Speculative** may appear in the report only as a clearly labeled Working Hypothesis with explicit acknowledgment that the evidence base is insufficient.

## Relationship to Downstream States

**→ First-Principles Check**: Feed the Boundary Block to the first-principles pass. Boundaries inform what cannot be bypassed by design.

**→ Root-Problem Excavation**: Feed Hypothesis Outcomes. Supported and Stable hypotheses become root problem candidates. Contradicted hypotheses are removed from candidacy.

**→ Scenario Stress Testing**: Feed the Dispute Block. Disputes are the primary raw material for scenario axes — where credible sources disagree, that disagreement defines a real scenario.

**→ Final Report**: The Hypothesis Outcomes block feeds directly into the Trace section's Fact inventory and Hypothesis confidence summary.

## Important Distinction

Do not let current convention replace first-principles reasoning.

Do not let first-principles reasoning ignore documented boundary conditions.

When the calibration result and the first-principles derivation conflict, state the conflict explicitly. Do not silently pick one. The conflict itself is a finding — it means either the first-principles framing is wrong, or the current convention is based on an assumption that has not been examined.
