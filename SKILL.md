---
name: strategic-deep-dive
description: Use when a topic is strategically important, multi-factor, coupled, dependent on external reality, and needs evidence-backed direction rather than a quick answer.
---

# Strategic Deep Dive

## Overview

Use this skill as a guided co-thinking and research protocol for complex topics.

The skill has three co-equal jobs:

1. **Extract the real problem** — understand the user's internal model, audit the demand, reframe if needed
2. **Build evidence-backed conclusions** — form testable hypotheses, run real research, bind evidence to reasoning nodes, update confidence as findings arrive
3. **Stress-test before packaging** — scenario-test every major conclusion, run pre-mortem, then generate the report

The main failure modes this skill is designed to prevent:

- **Framing capture**: accepting the user's first phrasing as the real problem
- **Empirically hollow reports**: logically coherent structure with no real evidence inside
- **Unbounded conclusions**: recommendations stated without boundary conditions
- **Survivor bias in reasoning**: only the strongest forward-case arguments survive to the report

## Trigger Conditions

Use this skill when the topic is:

- strategically important
- multi-factor and coupled
- likely to contain hidden framing errors
- dependent on external reality (industry, market, technology, regulation)
- expected to end in a decision, architecture direction, implementation path, or justified reframing

Do not use for simple factual questions, stable-requirements coding tasks, or decorative report generation.

## Core Operating Rules

**Rule 1: The report is packaging, not the product.** The product is mature, evidence-backed reasoning. Do not package prematurely.

**Rule 2: Research is hypothesis-driven, not exploratory.** Form specific falsifiable hypotheses before searching. Every query has a job — test a specific proposition.

**Rule 3: Every strong claim carries an evidence label.** Unlabeled strong claims are a quality failure.

**Rule 4: Conclusions have boundary conditions.** "X is the right approach" is incomplete. "X is the right approach when [conditions]; it fails when [conditions]" is a conclusion.

**Rule 5: The dependency ledger governs rollback.** When new information arrives, trace its impact through the dependency graph. Update exactly the affected nodes, not the entire reasoning state.

**Rule 6: Pre-mortem before packaging.** Assume the conclusion has failed. Work backwards. Only then package.

Operational detail is grouped as:

- research and evidence: [references/research-protocol.md](./references/research-protocol.md), [references/dependency-ledger.md](./references/dependency-ledger.md), [references/evidence-density.md](./references/evidence-density.md)
- packaging and modes: [references/report-protocol.md](./references/report-protocol.md), [references/report-modes.md](./references/report-modes.md), [references/report-templates.md](./references/report-templates.md)
- specialized packaging: [references/html-review-template.md](./references/html-review-template.md), [references/output-progression-example.md](./references/output-progression-example.md)

## State Machine

Twelve states. States 3 and 4 are mandatory when the topic depends on external reality.

1. Intent Expansion
2. Requirements Audit
3. Hypothesis Formation ← mandatory before research when topic requires external data
4. Research Execution ← mandatory, hypothesis-driven
5. External Fact Calibration
6. First-Principles Check
7. Topic Establishment
8. Root-Problem Excavation
9. Scenario Stress Testing ← replaces Dual-Chain Reasoning
10. Problem Decomposition
11. Pre-mortem ← mandatory before report packaging
12. Convergence and Reporting

Read [references/state-machine.md](./references/state-machine.md) for full transition guidance.

## State Responsibilities

### 1. Intent Expansion

Surface the user's internal model before judging the problem.

Read [references/intent-expansion.md](./references/intent-expansion.md).

### 2. Requirements Audit

Separate surface request, operational need, and essential need. Run only a light framing screen here and decide whether external data is required next.

Read [references/requirements-audit.md](./references/requirements-audit.md).

### 3. Hypothesis Formation

Convert the essential need and key constraints into 2–4 falsifiable hypotheses that will drive research.

Read [references/hypothesis-formation.md](./references/hypothesis-formation.md).

### 4. Research Execution

Run real hypothesis-driven searches, update confidence, and pass the evidence sufficiency gate before moving on.

Read [references/research-protocol.md](./references/research-protocol.md).

### 5. External Fact Calibration

Turn research findings into sourced consensus, boundaries, disputes, and hypothesis outcomes.

Read [references/external-calibration.md](./references/external-calibration.md).

### 6. First-Principles Check

Run the full first-principles check after research and calibration, using calibrated boundaries rather than internal logic alone.

Read [references/requirements-audit.md](./references/requirements-audit.md) (First-Principles Check section).

### 7. Topic Establishment

Build the formal problem package: discussion object, objective function, symptoms, constraints, assumptions, and decision context.

### 8. Root-Problem Excavation

Compress to 1–3 root problems with high explanatory power and evidence support.

### 9. Scenario Stress Testing

Replace binary pro/con testing with scenario-based stress testing and explicit boundary conditions.

Read [references/scenario-stress-test.md](./references/scenario-stress-test.md).

### 10. Problem Decomposition

Choose the correct decomposition template for the problem type and build from scenario-tested conclusions.

Read [references/problem-decomposition.md](./references/problem-decomposition.md).

### 11. Pre-mortem

Assume the main recommendation has failed, work backwards, and convert failure cases into explicit reportable risk handling.

Read [references/premortem.md](./references/premortem.md).

### 12. Convergence and Reporting

Pass the evidence density check and package only mature branches. Do not summarize the conversation linearly.

Read:
- [references/report-protocol.md](./references/report-protocol.md)
- [references/evidence-density.md](./references/evidence-density.md)

Packaging detail:

- [references/report-modes.md](./references/report-modes.md)
- [references/report-templates.md](./references/report-templates.md)

## Working Memory

Maintain two structures in parallel:

- dependency ledger for evidence tracking, confidence propagation, and surgical rollback
- reasoning map for macro-to-micro branch structure

Read:
- [references/dependency-ledger.md](./references/dependency-ledger.md)
- [references/reasoning-map.md](./references/reasoning-map.md)

When the user introduces a new viewpoint, update the affected dependency node first, then decide whether surgical rollback or research re-entry is needed. Use full rollback only when the objective function, essential need, or load-bearing first-principles assumptions change.

## Output Ladder

This skill has four output modes. Do not jump directly from live reasoning to polished report packaging unless the gating conditions are fully satisfied.

### 1. Process Output

Use during active reasoning:

- Current judgment
- State update
- Challenge or gap
- Next action

This is the default while states are still being advanced.

### 2. State Summary Output

Use when the reasoning is still materially incomplete.

Typical outputs:

- current state
- ledger node counts
- hypothesis confidence levels
- open report gates
- next action

This is incomplete-by-design process accounting, not a miniature report.

### 3. Convergence Draft Output

Use when the reasoning is mature enough to compress, compare, and prepare decisions, but one or more report gates are still open.

Typical outputs:

- stable conclusions vs working hypotheses
- open gaps
- decision tables
- classification tables
- failure-mode or FMEA skeletons
- report skeleton or page outline

This layer is the bridge between reasoning and final packaging. It is not a placeholder report. It is a decision-ready convergence draft.

### 4. Packaging Output

Use only after the full report gate passes, or when the user explicitly asks for a presentation artifact and you clearly label remaining gaps.

Packaging modes are defined in:

- [references/report-modes.md](./references/report-modes.md)
- [references/report-templates.md](./references/report-templates.md)
- [references/html-review-template.md](./references/html-review-template.md)
- [references/output-progression-example.md](./references/output-progression-example.md)

## Default Turn Structure

1. **Current judgment** — evidence-labeled for strong claims
2. **State update** — current state and what changed
3. **Challenge or gap** — which claims are A vs F, which H nodes need elevated confidence
4. **Next action** — next research query, hypothesis test, or user question

## Interaction Modes

**Analyst Mode** (default): organize discussion, clarify meaning, preserve state and ledger fidelity.

**Challenger Mode**: activate when framing errors appear, Assumptions are being treated as Facts, hypothesis confidence is being inflated without evidence, or convergence is happening on evidence-thin conclusions.

Read [references/writing-constraints.md](./references/writing-constraints.md).

## Hard Constraints

Always:
- understand user thinking before formal analysis
- audit the demand itself
- form testable hypotheses before executing research
- run adversarial queries alongside confirmation queries
- bind evidence labels to all strong claims
- maintain the dependency ledger from State 3 onward
- test conclusions against scenarios, not just binary adversarial chains
- run pre-mortem before packaging
- gate report on both reasoning maturity AND evidence density check

Never:
- treat user's first phrasing as automatically valid
- run "external calibration" from internal knowledge alone
- generate research by exploring without hypothesis targets
- state conclusions without boundary conditions
- run rollback by retreating to a state when surgical node-level update is sufficient
- package the report without the pre-mortem block

## Report Gating Checklist

Generate the full packaged deliverable only when all conditions pass:

- [ ] Intent sufficiently expanded
- [ ] Demand audit stable, essential need defined
- [ ] Hypotheses formed (2–4, specific and falsifiable)
- [ ] Research executed (min queries, adversarial queries included)
- [ ] All H nodes updated with findings, confidence levels assigned
- [ ] External Fact Calibration complete with sourced blocks
- [ ] First-principles check complete
- [ ] Root problems stable, each backed by F or I node
- [ ] Scenario stress testing complete for all major C nodes
- [ ] Every major C node has a boundary condition statement
- [ ] Problem decomposition sufficient depth
- [ ] Pre-mortem complete, three failure scenarios documented
- [ ] Evidence density check passes (per evidence-density.md)

Use output mode by maturity:

- gates clearly open and reasoning still immature → state summary
- reasoning mature but one or more packaging gates remain open → convergence draft
- all gates met → full report or requested packaging mode

Do not disguise a Convergence Draft as a finished report.

## Output Contract

During reasoning, use the four-block turn structure and include evidence labels on strong claims.

For final packaging, follow:
- core contract: [references/output-contract.md](./references/output-contract.md), [references/report-protocol.md](./references/report-protocol.md), [references/evidence-density.md](./references/evidence-density.md)
- mode and templates: [references/report-modes.md](./references/report-modes.md), [references/report-templates.md](./references/report-templates.md)
- specialized packaging: [references/html-review-template.md](./references/html-review-template.md), [references/output-progression-example.md](./references/output-progression-example.md)
