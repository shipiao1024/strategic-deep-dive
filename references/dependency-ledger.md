# Dependency Ledger

## Purpose

The dependency ledger replaces the flat reasoning ledger used in earlier versions.

A flat ledger records what is confirmed and what is uncertain as a list. The problem: when a new finding arrives, you cannot tell which downstream conclusions are affected without re-reading the entire discussion. Rollback becomes a blunt instrument — you retreat to a previous state and re-reason everything rather than surgically updating only the affected nodes.

The dependency ledger records the same information as a directed graph. Each node stores its dependencies. When a node is updated, the impact propagates downward through the graph automatically.

## Node Types

| Type | Symbol | Description |
|------|--------|-------------|
| Fact | **F** | Directly sourced, Tier 1 or 2 source |
| Inference | **I** | Derived from two or more Facts |
| Assumption | **A** | Untested premise the argument depends on |
| Hypothesis | **H** | Testable proposition, carries confidence % |
| Conclusion | **C** | Converged judgment, derived from I, F, and when necessary H nodes |
| Gap | **G** | Required but not yet sourced |
| Disputed | **D** | Contested by credible sources |

## Node Structure

Each node has the following fields:

```
ID: [unique identifier, e.g. F-01, H-02, C-03]
Type: [F / I / A / H / G / D / C]
Claim: [the specific proposition this node represents]
Source: [for F nodes: source type and recency | for I nodes: derived from which node IDs]
Depends on: [list of node IDs this node requires to hold]
Required by: [list of node IDs that depend on this node]
Confidence: [for H and C nodes: current % and tier label]
Status: [active / updated / contradicted / superseded]
```

## Example Graph Fragment

```
F-01: "2024 Databricks State of Data + AI survey: 60% of enterprises report 
       data quality as primary barrier to LLM production deployment"
       Source: Tier 1, 2024
       Depends on: —
       Required by: I-01, H-01

F-02: "AWS re:Invent 2024: average LLM inference latency for RAG pipelines 
       at production scale is 800ms–2s without caching optimization"
       Source: Tier 1, 2024
       Depends on: —
       Required by: I-02, H-02

I-01: "The deployment bottleneck is data infrastructure, not model capability"
       Derived from: F-01 + [F-03 if found]
       Depends on: F-01
       Required by: C-01, H-01
       Confidence: 65% (Working) — needs F-03 to elevate

H-01: "Enterprises that restructure data governance before LLM adoption 
       achieve 3× higher production deployment success rate"
       Depends on: F-01, I-01
       Required by: C-01
       Confidence: 45% (Preliminary) — confirmation evidence not yet found
       Research queries: ["enterprise LLM deployment success factors 2024", 
                          "data governance AI readiness case study"]

C-01: "Data governance restructuring is the highest-leverage intervention 
       for enterprise LLM adoption"
       Depends on: I-01, H-01
       Required by: [final report Why section]
       Confidence: 45% — blocked by H-01 confidence level
       Status: cannot be Stable Conclusion until H-01 reaches Supported (70%+)
```

## Rollback Using the Dependency Graph

When a new finding contradicts or updates a node:

1. Mark the affected node as **updated** or **contradicted**
2. Follow all "Required by" arrows downstream
3. For each downstream node:
   - If a Fact it depends on is contradicted → mark as **needs re-evaluation**
   - If an Assumption it depends on is overturned → mark as **weakened**
   - If a Hypothesis it depends on drops in confidence → propagate confidence drop
4. Conclusions whose dependency chain now contains no supporting Facts must be downgraded to Working Hypothesis or dropped

This is **surgical rollback**: you update exactly the affected subgraph, not the entire reasoning state.

Compare to flat-ledger rollback: when an assumption is challenged, you cannot trace which conclusions depend on it without re-reading everything, so you must conservatively roll back to an earlier state and re-reason from there.

## Minimum Ledger Requirements

At any point in the discussion, the dependency ledger must contain at minimum:

| Stage | Minimum nodes |
|-------|--------------|
| After Hypothesis Formation | 2–4 H nodes with dependency placeholders |
| After Research Execution | 3+ F nodes, all H nodes updated with findings |
| After Root-Problem Excavation | 2+ I nodes, at least 1 C node (provisional) |
| Before Final Report | All C nodes in report must trace to F or I nodes within 3 hops |

## Confidence Propagation Rule

A Conclusion node's confidence cannot exceed the minimum confidence of its dependency chain.

```
F-01 (Fact → treated as 95%)
  └─ I-01 (Inference → 80%, limited by single-source F-01)
       └─ H-01 (Hypothesis → 45%)
            └─ C-01 (Conclusion → max 45%, blocked by H-01)
```

This rule prevents a chain of confident-sounding inferences from elevating a conclusion beyond what the evidence actually supports.

## Allowed Dependency Shapes

Use these patterns:

- `F -> I -> C`
- `F -> I -> H -> C`
- `F -> A -> H -> C` only as a working branch, not a stable conclusion

A Conclusion node may depend on an H node when the conclusion is still carrying live uncertainty from a tested hypothesis. In that case the C node inherits the ceiling of the H node confidence.

Do not model a major conclusion as if it skipped the H node when the uncertainty is still real.

## Stable Conclusion vs Working Hypothesis (Objective Definition)

Using the dependency graph, these are objectively defined:

**Stable Conclusion**: all dependency paths trace to Fact nodes within 3 hops, and no Assumption node in the dependency chain is load-bearing for the conclusion's core claim.

**Working Hypothesis**: at least one load-bearing Assumption node exists in the dependency chain, or at least one H node with confidence below 70% is in the dependency path.

This removes the subjective judgment call from the stable/working split. The graph structure determines it.

## Ledger Updates

Update the ledger after every state transition and after every significant new finding in a research round.

Do not wait until report generation to build the ledger. A ledger built retroactively at report time cannot guide the reasoning — it can only rationalize conclusions already reached.
