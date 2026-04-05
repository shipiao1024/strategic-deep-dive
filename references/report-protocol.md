# Report Protocol

## Report Position

The report is the packaging of a mature, evidence-backed, adversarially-tested reasoning state. It is not the main engine of the skill.

A report that is logically well-structured but empirically thin, or that states conclusions without boundary conditions, or that was packaged without a pre-mortem, is a failure regardless of how polished it looks.

## Report Gating

Do not generate the full report until the complete gating checklist in SKILL.md is satisfied. If the gating checklist is not satisfied, generate a state summary with the dependency ledger node counts instead.

There is an important middle case between state summary and full report:

- gates clearly not met → state summary
- reasoning mature but one or more report gates still open → convergence draft
- all gates met → full report

Do not collapse this into a binary choice between "no report" and "full report."

## Convergence Draft

Use a Convergence Draft when:

- the main architecture or decision picture is already visible
- stable conclusions and working hypotheses can already be separated
- the user would benefit from a decision-ready structure before final packaging
- one or more report gates are still open

Required structure:

1. Current judgment
2. Stable Conclusions
3. Working Hypotheses
4. Open Gaps
5. Decision Boundaries
6. Next Validation Actions

A Convergence Draft may include:

- decision tables
- classification tables
- scenario tables
- FMEA or failure-mode skeletons
- report skeleton or page outline

It must not be presented as a final report.

## Report Structure

1. Why
2. What
3. How
4. Trace
5. Appendix

Do not organize the report around state-machine labels. Do not expose reasoning scaffolding as main body content.

## Required Data Slots per Section

### Why — Root Problem

| Slot | Content | Requirement |
|------|---------|-------------|
| Root problem statement | 1–3 sentences, no rhetorical framing | Required |
| Evidence anchor | F or I node that establishes this as root, not surface symptom | Required |
| Framing failure note | What the surface framing missed and why | Required |
| Stability rating | Stable Conclusion or Working Hypothesis, with rationale | Required |

### What — Converged Conclusions

| Slot | Content | Requirement |
|------|---------|-------------|
| Core judgments | Each labeled with evidence type (F / I / A / H confidence %) | Required |
| Stable vs Working split table | Visible, labeled, with evidence basis for each | Required |
| Boundary conditions per conclusion | From scenario stress test — under what conditions each conclusion holds | Required |
| Key Boundaries table | Constraints that bound the solution space, with source type | Required |
| Explicit exclusions | ≥2 items with reason for exclusion | Required |

The boundary conditions slot is new in this version. A conclusion without a boundary condition statement is incomplete. "X is the right approach" is not a conclusion. "X is the right approach when [conditions]; it fails when [conditions]" is.

### How — Implementation

| Slot | Content | Requirement |
|------|---------|-------------|
| Implementation path | Broken into phases or modules | Required |
| Constraint anchor per phase | ≥1 quantitative or sourced boundary per phase | Required |
| Contingency branches | From scenario stress test: what changes if Stress Case A or B occurs | Required |
| Must-introduce vs must-avoid table | ≥3 items per column, mechanism for each avoid item | Required |
| Failure modes | ≥2 named failure modes with mechanism chains | Required |

### Trace — Supporting Evidence

| Slot | Content | Requirement |
|------|---------|-------------|
| Fact inventory | List of F nodes used, each with source type and tier | Required |
| Scenario stress table | Full matrix from scenario stress testing | Required |
| Pre-mortem summary block | Three failure scenarios and resolution actions | Required |
| Hypothesis confidence summary | Final confidence levels for each hypothesis | Required |
| Gap inventory | Open G nodes and their impact on conclusion confidence | Required |
| Assumption inventory | A nodes the conclusions still depend on | Required |

The Scenario Stress Table and Pre-mortem Summary Block are new in this version. Their absence means the corresponding states were not run. This is a gating failure.

### Appendix

Include when the topic warrants it:

- Mechanism chain detail (beyond main report summary)
- Full comparison and cutover tables
- Anti-pattern analysis
- Research query log with source tier summary
- Dependency ledger excerpt (key nodes)
- Anti-pattern analysis, if a tempting wrong route materially affects the decision

## Packaging Modes

The same mature reasoning state may need different packaging depending on user need. The default content hierarchy remains:

1. Why
2. What
3. How
4. Trace
5. Appendix

But the presentation format may change:

- detailed report
- presentation deck draft
- html review artifact

Use mode and template guidance from:

- [references/report-modes.md](./report-modes.md)
- [references/report-templates.md](./report-templates.md)

Changing packaging mode changes presentation, not reasoning standards.

## Visual Rules

- Light, structured, calm, logic-first
- Evidence labels inline in the main body — a reader skimming the main body must see which claims are Facts and which are Assumptions
- Scenario stress table uses the standard format from [references/scenario-stress-test.md](./scenario-stress-test.md)
- Boundary condition statements appear immediately under the conclusion they qualify, not in a separate section
- When packaging for presentation, page-level summaries, decision matrices, and architecture diagrams are encouraged if they sharpen decisions
- When packaging for HTML review, preserve printability and scannability; the artifact should work both as a browser document and as a printable review packet

## Do Not Leak Scaffolding

Keep out of the main report body:
- turn-by-turn priorities
- state-machine labels
- intermediate branch lists
- open question queues
- raw dependency ledger node lists

These belong in the appendix or state summary, not in the main report.

## Final Quality Check

Before packaging:

- [ ] Every major conclusion has a boundary condition statement
- [ ] Evidence density check passes (per evidence-density.md)
- [ ] Stable/Working split is visible and labeled
- [ ] Scenario stress table is complete and included in Trace
- [ ] Pre-mortem summary block is complete and included in Trace
- [ ] Fact inventory lists actual sourced F nodes, not a claim that facts were found
- [ ] Every strong claim has an evidence label
- [ ] No conclusion traces solely to A (Assumption) nodes in the dependency chain

If any check fails, the report is not ready.
