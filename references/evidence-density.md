# Evidence Density

## Purpose

This file prevents the report from collapsing into abstract judgments with weak mechanism support.

Elegant structure alone is not enough. A report that reads well but contains no real evidence is a failure mode, not a success. A report with evidence but no boundary conditions on its conclusions is also a failure mode.

## Core Rule

Every strong claim in the final report must be bound to at least one of:

- a sourced Fact (F node from dependency ledger, Tier 1 or 2 source)
- a Confirmed-Inference (I node derived from two or more F nodes)
- a mechanism chain anchored by at least one F node
- a quantitative constraint (cost, latency, adoption rate, etc.) with source

Claims that cannot meet this requirement must be downgraded to Working Hypothesis or removed from the main report body.

## Density Principle

Use scaled density, not fixed ornamentation.

The report should be dense relative to topic scope:

- narrow topic: satisfy the minimum core set
- medium topic: add comparison tables and extended mechanism support where they clarify a decision
- broad topic: include the full density package

Do not add sections just to hit a quota. If a section does not sharpen a decision boundary, omit it.

## Minimum Density Requirements

| Element | Minimum | Notes |
|---------|---------|-------|
| Sourced Facts (F nodes) in report | 3-5 | Use 3 for narrow topics, 5+ for broad topics |
| Mechanism chains with ≥1 F node anchor | 2-3 | Use 2 for narrow topics, 3+ for broad topics |
| Scenario stress table | 1 | ≥3 scenarios, all major C nodes included |
| Pre-mortem summary block | 1 | 3 failure scenarios with resolution actions |
| Boundary condition statement per major conclusion | 1 per conclusion | Cannot be absent |
| Comparison or decision tables | 1-2 | Include only when they sharpen a real choice |
| Anti-pattern section | 0-1 | Required only when a tempting wrong route materially threatens the decision |
| Stable Conclusions vs Working Hypotheses split | 1 | Explicitly labeled, graph-structure-determined |

## Evidence Labels

All claims in the report body must carry an evidence label:

| Label | Meaning |
|-------|---------|
| **[Fact]** | F node — directly sourced, Tier 1 or 2 |
| **[Inference]** | I node — derived from ≥2 F nodes |
| **[Assumption]** | A node — untested premise, argument depends on it |
| **[Hypothesis X%]** | H node — testable proposition at current confidence level |
| **[Disputed]** | D node — contested by credible sources, both sides noted |
| **[Gap]** | G node — required but not yet sourced |

Do not use unlabeled strong claims. An unlabeled strong claim reads as Fact but may be Assumption.

## Mechanism Chain Standard

Valid mechanism chain structure:

```
[F node or I node — sourced, not asserted]
  -> structural change or causal mechanism (stated specifically)
  -> downstream consequence with named path
  -> why the conclusion must follow
```

The first node must be an F or I node. A mechanism chain starting with an A node is labeled **[Assumption-anchored]** and cannot support a Stable Conclusion.

## Boundary Condition Standard

Every major conclusion must have a boundary condition statement in this form:

> "This conclusion holds when [specific conditions]. It requires adaptation when [specific conditions]. It fails when [specific conditions]. The primary failure mechanism is [mechanism]."

The conditions must reference specific variables from the scenario stress test, not vague qualifiers. "Under normal conditions" is not a boundary condition.

## Scenario Stress Table Standard

The scenario stress table must appear in the Trace section.

Requirements:
- ≥3 scenarios per major conclusion
- Each scenario varies a named, specific assumption
- Each cell states ✓ Holds / ⚠ Partial + adaptation / ✗ Fails + mechanism
- At least one scenario must be evidence-grounded or precedent-grounded

A table with all ✓ entries is suspicious — it likely means the scenarios are not stress-testing real load-bearing assumptions.

## Anti-Pattern Standard

The anti-pattern section must explain:

- what the tempting wrong route is (named specifically, not "the common mistake")
- why it looks attractive (the logic that makes it appealing)
- what structural damage it causes (mechanism, not just outcome)
- what evidence or boundary condition reveals the error (F node reference)

An anti-pattern described only as an abstract warning is insufficient.

## Stable vs Working Split (Objective Standard)

Using the dependency ledger:

**Stable Conclusion**: all dependency paths trace to F nodes within 3 hops, no load-bearing A node in the dependency chain, hypothesis confidence ≥70% (Supported) for all H nodes in the chain.

**Working Hypothesis**: at least one load-bearing A node in the dependency chain, or at least one H node with confidence below 70% in the dependency path.

This is an objective determination from the graph structure, not a subjective judgment call. The split must be visible and labeled in the report.

## Final Density Check

Before packaging, answer these questions:

1. Does each major conclusion have a boundary condition statement with specific conditions?
2. Is the scenario stress table complete and included in the Trace section?
3. Is the pre-mortem summary block complete and included in the Trace section?
4. Does each mechanism chain start with an F or I node?
5. Are all strong claims labeled with evidence types?
6. Is the stable/working split determined by graph structure and explicitly labeled?
7. If an anti-pattern section is included, does it explain mechanism rather than merely naming the wrong route?

If any answer is no, the report is not ready. Run additional research, complete missing protocol steps, or downgrade claims before packaging.
