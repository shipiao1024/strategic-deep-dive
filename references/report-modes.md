# Report Modes

## Purpose

The same mature reasoning state may need different packaging forms depending on the user's need.

This file separates **reasoning maturity** from **presentation mode**.

Do not confuse:

- whether the reasoning is mature enough to package
- which packaging form the user needs

## The Four Output Modes

### 1. Reasoning Process

Use during active state-machine work.

Best for:

- live co-thinking
- state advancement
- research turns
- rollback handling

### 2. State Summary

Use when the report gate is not met and the reasoning is not yet mature enough to compress into decision-ready form.

Best for:

- incomplete research
- unstable root problems
- missing scenario stress test
- missing pre-mortem

### 3. Convergence Draft

Use when the answer is decision-relevant but not yet report-complete.

Best for:

- separating stable conclusions vs working hypotheses
- preparing for review discussion
- building decision tables
- producing page outlines before full packaging

### 4. Final Packaging

Use when the report gate passes, or when the user explicitly asks for a deliverable artifact and you clearly mark remaining gaps.

Best for:

- detailed report
- presentation deck draft
- html review artifact

## Final Packaging Variants

### Detailed Report

Use when the user needs a full decision document, research-backed explanation, or implementation-facing report.

Default shape:

- Why
- What
- How
- Trace
- Appendix

### Presentation Draft

Use when the user needs a review meeting artifact, executive walkthrough, or 8–10 page briefing.

Default shape:

- cover / thesis
- problem reframing
- architecture or decision structure
- major conclusions by page
- risks / gaps / next actions

Presentation mode compresses prose and elevates tables, page summaries, and diagrams.

### HTML Review Artifact

Use when the user needs a browser-readable review document or a visually structured deliverable.

Default traits:

- strong page sections
- scannable summaries
- decision matrices
- printable layout
- clear source trace block

## Mode Selection Questions

Ask these implicitly before packaging:

1. Is the user asking for reasoning progress, convergence, or a deliverable artifact?
2. Is the report gate fully satisfied?
3. Does the user need a document, a deck-like review flow, or an HTML artifact?

## Failure Modes

### Wrong failure 1: Full report too early

The reasoning is not yet mature, but the output is written in polished-report tone.

Fix:

- downgrade to state summary or convergence draft

### Wrong failure 2: Correct reasoning, wrong packaging

The reasoning is mature, but the output form does not fit user need.

Fix:

- keep the reasoning; change the packaging mode only

### Wrong failure 3: Presentation artifact loses evidence trace

The deck or HTML is visually strong but drops evidence labels, boundaries, or open gaps.

Fix:

- preserve evidence discipline across all packaging modes
