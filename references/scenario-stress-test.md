# Scenario Stress Testing

## Purpose

Scenario Stress Testing replaces the Dual-Chain Reasoning state.

The Dual-Chain model (forward chain vs adversarial chain) has a structural weakness: it tests conclusions on a single axis — "is this right or wrong?" Real strategic conclusions are not binary. They are condition-dependent. The correct question is not "is this conclusion true?" but "under what conditions is this conclusion true, and under what conditions does it fail?"

Scenario Stress Testing makes the condition-dependence explicit. It forces the reasoning to produce conclusions with stated boundary conditions, not absolute claims.

## When to Use

Use this state after Root-Problem Excavation and before Problem Decomposition.

Run Scenario Stress Testing for every Conclusion node (C node) in the dependency ledger that will appear in the final report.

## Scenario Construction

For each major conclusion, construct three to four scenarios by varying the most critical assumptions in the dependency chain.

### Step 1: Identify Critical Assumptions

From the dependency ledger, find all Assumption (A) nodes in the conclusion's dependency path.

Rank them by leverage: which assumption, if wrong, would most change the conclusion?

Select the top 2–3 as the scenario axes.

### Step 2: Define Scenario Space

| Scenario | Assumption Change | Description |
|----------|------------------|-------------|
| **Base Case** | All assumptions hold | Current trajectory continues |
| **Stress Case A** | Most critical assumption fails | [specific description] |
| **Stress Case B** | Second assumption fails | [specific description] |
| **Compound Stress** | Two assumptions fail simultaneously | [specific description] |

### Step 3: Test Each Conclusion in Each Scenario

For each Conclusion × Scenario cell, determine:

```
Conclusion: [C node claim]
Scenario: [name]
Assumption change: [what specifically changes]
Does the conclusion hold? [Yes / Partially / No]
Mechanism of failure: [if No or Partially, explain the causal path]
Adaptation needed: [what would the recommendation need to change to remain valid]
```

### Step 4: Synthesize Boundary Conditions

After completing the matrix, extract the **boundary condition statement** for each conclusion:

> "This conclusion holds when [conditions]. It fails or requires adaptation when [conditions]. The most dangerous failure mode is [scenario] because [mechanism]."

This statement must appear in the final report alongside the conclusion.

## Scenario Stress Table Format

Use this format in the report:

| Conclusion | Base Case | Stress A: [name] | Stress B: [name] | Compound |
|------------|-----------|------------------|------------------|----------|
| [C-01 claim abbreviated] | ✓ Holds | ⚠ Partial — [adaptation] | ✗ Fails — [mechanism] | ✗ Fails |
| [C-02 claim abbreviated] | ✓ Holds | ✓ Holds | ⚠ Partial | ⚠ Partial |

Legend: ✓ Holds | ⚠ Holds with adaptation | ✗ Fails

The table clarifies at a glance which conclusions are robust and which are fragile.

## Adversarial Sub-Protocol

Within each stress scenario, also run an adversarial probe:

> "What is the single strongest argument that this conclusion is wrong even in the Base Case?"

This is a focused adversarial chain — not a generic counter-argument, but the specific, most credible objection from the dependency structure.

Requirements for the adversarial probe:
- It must attack a load-bearing node in the dependency chain, not a peripheral claim
- It must be a real objection that a knowledgeable critic would actually make
- It cannot be a straw man (a weak objection that is easy to dismiss)

After stating the adversarial probe, explicitly answer it with the strongest available response. If the response requires additional evidence not yet in the ledger, flag it as a Gap and note its impact on conclusion confidence.

## Evidence Requirements for Scenarios

Scenarios are not purely speculative. Each scenario should be grounded in at least one of:

- a Disputed (D) node from the research — real disagreement between credible sources
- a known external boundary condition from the calibration
- a historical precedent where a similar assumption failed
- a stated risk factor from the user's own domain knowledge

Scenarios invented without any grounding are thought experiments. They can reveal logical structure but carry no evidential weight.

Label each scenario by its grounding type:
- **[Evidence-grounded]**: based on Disputed finding or Boundary condition
- **[Precedent-grounded]**: based on historical analogues
- **[Domain-grounded]**: based on user-stated risk or industry knowledge
- **[Speculative]**: logical derivation only, no external grounding

Only Evidence-grounded and Precedent-grounded scenarios count toward the evidence density requirements of the final report.

## Exit Condition

Leave this state when:
- every major Conclusion node has a completed scenario matrix (3–4 scenarios)
- every major Conclusion has a boundary condition statement
- at least one adversarial probe per conclusion has been answered
- the scenario table is ready for inclusion in the report

Do not proceed to Problem Decomposition until the boundary conditions are defined. Decomposition built on unbounded conclusions produces fragile implementation plans.

## Relationship to Problem Decomposition

The scenario matrix directly informs decomposition.

When a Conclusion fails under Stress Case A, the decomposition must include a contingency branch for that failure mode. When a Conclusion is robust across all scenarios, the decomposition can proceed with higher confidence on the central path.

Do not duplicate the scenario analysis in the decomposition — reference the stress table and build the contingency branches from it.
