# Research Protocol

## Purpose

This file governs hypothesis-driven research execution.

Research without hypotheses produces information without jobs. When searches are not targeting specific falsifiable propositions, findings land in a pool of relevant-seeming facts that are difficult to bind cleanly to conclusions. The result is a report with citations but no clear causal path from evidence to judgment.

Hypothesis-driven research inverts this: each hypothesis generates specific search queries designed to confirm, contradict, or partially update the hypothesis. Every finding has an immediate job — it updates hypothesis confidence.

Before executing this protocol, complete [references/hypothesis-formation.md](./hypothesis-formation.md). That state produces the hypothesis cards that drive the search design here.

## Research Execution Protocol

### Phase 1: Query Design from Hypothesis Cards

For each hypothesis card from the Hypothesis Formation state, extract the designated research queries. These are the primary queries.

Then add adversarial queries: at least one query per hypothesis specifically designed to find evidence that would contradict it.

A research round with no adversarial queries is incomplete.

**Query Construction Rules:**
- 3–6 words per query, specific nouns over abstract terms
- Primary queries: target the confirmation evidence defined in the hypothesis card
- Adversarial queries: target the contradiction evidence defined in the hypothesis card
- Do not bundle multiple hypotheses into a single query
- If a query returns weak results, reformulate with different specificity before concluding the hypothesis cannot be tested

**Query Volume Minimum:**

| Hypothesis count | Minimum primary queries | Minimum adversarial queries |
|-----------------|------------------------|---------------------------|
| 2 hypotheses | 4 | 2 |
| 3 hypotheses | 6 | 3 |
| 4 hypotheses | 8 | 4 |

Do not exit Research Execution until minimum volumes are satisfied.

### Phase 2: Source Assessment

For each search result, assign a source tier before using the finding.

**Tier 1 — Cite directly as Fact:**
- Primary research: academic papers, industry surveys with named methodology, earnings calls, official technical documentation
- Authoritative aggregators: analyst firm reports (Gartner, Forrester, IDC), standards body publications, regulatory filings

**Tier 2 — Cite as Fact with recency note:**
- Reputable journalism with named sources
- Practitioner blogs from named authors at credible organizations
- Conference proceedings from recognized venues

**Tier 3 — Use for triangulation only, label explicitly:**
- Community forums, anonymous posts, aggregator summaries without primary source
- Undated or old articles on fast-moving topics

Tier 3 findings may be used to generate additional search queries but may not anchor Fact nodes in the dependency ledger.

### Phase 3: Hypothesis Confidence Update

After each search round, update every hypothesis card with current findings.

**Confidence Update Protocol:**

For each finding relevant to a hypothesis:

```
Finding: [specific claim from source]
Source tier: [1 / 2 / 3]
Direction: [confirms / contradicts / partially confirms / neutral]
Magnitude: [strong / moderate / weak]
New confidence: [updated % with reasoning]
```

Apply the confidence update rules:
- Single Tier 1 confirmation: +15–25% confidence (depending on directness)
- Single Tier 1 contradiction: -20–35% confidence
- Multiple independent Tier 1 confirmations: elevate to Supported (70%+) if no strong contradictions
- Single strong Tier 1 contradiction: cannot exceed Working (70%) until resolved

A hypothesis that has accumulated two or more independent Tier 1 contradictions should be considered **Contradicted** and either dropped or fundamentally revised before appearing in the report.

### Phase 4: Dependency Ledger Update

After completing each search round, update the dependency ledger from [references/dependency-ledger.md](./dependency-ledger.md).

For each finding that creates a new node:
- Create a Fact (F) node with source tier and recency
- Update the Hypothesis (H) node confidence
- Connect the F node to its H node in the "Required by" field

For findings that contradict existing nodes:
- Mark the contradicted node as **updated** or **contradicted**
- Propagate the impact downstream using the dependency graph
- Flag any Conclusion (C) nodes whose confidence has dropped below Supported

### Phase 5: Research Summary

Produce this summary after all search rounds are complete. This summary feeds directly into External Fact Calibration.

**Consensus Block**: What do multiple independent Tier 1 or 2 sources agree on? State claim + source type + evidence label. Do not treat one source as consensus.

**Boundary Block**: What do current data, regulations, or documented limits actually prevent? State the constraint + what makes it real + source. These are real walls, not inferences.

**Dispute Block**: Where do credible sources disagree? Name Position A, name Position B, explain why unresolved. Do not smooth over disagreement with averaged language.

**Hypothesis Outcomes Block**: For each hypothesis, state its current confidence level and classification:

```
H-01: [claim abbreviated]
Current confidence: [%] — [Seeded / Preliminary / Working / Supported / Stable / Contradicted]
Key supporting findings: [F nodes that most increased confidence]
Key contradicting findings: [F nodes that most decreased confidence]
Outstanding gaps: [what would most change the confidence level if found]
```

## Evidence Sufficiency Gate

Before exiting Research Execution, confirm:

- [ ] All primary and adversarial queries have been run
- [ ] Every hypothesis has been updated with findings
- [ ] Every hypothesis that will become a Conclusion is at Working confidence (50%+) or above
- [ ] Every active branch in the reasoning map has at least one F node connected to it
- [ ] No Conclusion node in the ledger currently depends solely on A (Assumption) nodes
- [ ] Dispute Block is populated with real disagreements, not empty

If any item fails, run an additional search round before proceeding.

## Re-entry Conditions

Research Execution may need to be re-entered from later states when:

- Scenario Stress Testing reveals a failure mode that attacks a Gap node
- Problem Decomposition uncovers a dependency not covered in initial research
- Pre-mortem generates a failure scenario that attacks an unresearched assumption
- A Conclusion node's confidence drops below Working due to a late contradiction

Re-entry does not require returning to State 1. Resume from the current state after completing the targeted research round.

## Failure Modes to Avoid

**Confirmation bias searches**: Only running queries that target confirmation evidence. Fix: adversarial queries are mandatory, not optional.

**Hypothesis laundering**: Starting with a broad search, finding a supportive result, and retroactively claiming it confirms a hypothesis. Fix: hypotheses must be formed before searches begin, and queries must be designed before results are seen.

**Source tier inflation**: Citing a Tier 3 source to anchor a Fact node. Fix: label tier explicitly on every node.

**False consensus**: A single source found multiple times via different queries. Fix: require independent sources — same finding from two queries to the same article is still one source.

**Stale data blindness**: Using a 2–3 year old source for a fast-moving technical topic without noting the age. Fix: always note recency for technology and market claims, and flag as a Gap if recent data is not available.
