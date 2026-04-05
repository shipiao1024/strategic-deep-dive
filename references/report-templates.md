# Report Templates

## Purpose

This file provides packaging templates after the reasoning has matured enough to justify structured output.

These templates do not replace:

- evidence density checks
- scenario stress testing
- pre-mortem
- stable vs working split

They only define presentation shape.

## Template A: Detailed Report

Use for research-backed decision documents.

### Section Structure

1. Why
2. What
3. How
4. Trace
5. Appendix

### Detailed Report Slots

#### Why

- root problem statement
- framing failure note
- essential contradiction
- stability rating

#### What

- core judgments with evidence labels
- stable conclusions vs working hypotheses
- key boundaries table
- explicit exclusions

#### How

- implementation path or architecture path
- phase-by-phase constraints
- contingency branches
- must-introduce vs must-avoid table
- named failure modes

#### Trace

- fact inventory
- scenario stress table
- hypothesis confidence summary
- pre-mortem summary
- gap inventory
- assumption inventory

#### Appendix

- comparison tables
- anti-patterns
- mechanism chains
- cutover tables
- dependency ledger excerpt

## Template B: 8–10 Page Presentation Draft

Use for review meetings, executive briefings, or architecture committee walkthroughs.

### Recommended Page Pattern

1. Executive thesis
2. Why current framing breaks
3. Recommended architecture shape
4. Major decision branch A
5. Major decision branch B
6. Major decision branch C
7. Decision matrix
8. Risks and failure modes
9. Gaps and next actions

Optional:

- source trace page
- appendix page

### Page Rules

Each page should contain:

- one page thesis
- one page summary strip or bullets
- one primary table, diagram, or structured comparison

Do not overload a presentation page with raw trace detail. Move heavy trace to final pages or appendix.

### Good Uses

- node classification table
- protocol comparison matrix
- FMEA focus grid
- architecture block diagram
- stable vs working split page

## Template C: HTML Review Artifact

Use when the output should function as both a browser document and a printable review packet.

### Recommended Structure

- top thesis block
- navigation or quick jump links
- page-like sections
- summary strips
- decision tables
- structured trace section
- printable footer or source block

### HTML-Specific Rules

- keep sections page-like even in single-page layout
- include visible evidence and confidence labels
- preserve printability
- use diagrams only when they clarify a decision boundary
- do not let styling hide unresolved gaps

For more specific HTML section slots and visual rules, use:

- [references/html-review-template.md](./html-review-template.md)

## Template D: Convergence Draft

Use before full packaging when the reasoning is decision-ready but not report-complete.

### Required Sections

1. Current judgment
2. Stable Conclusions
3. Working Hypotheses
4. Open Gaps
5. Decision Boundaries
6. Next Validation Actions

### Optional Blocks

- classification table
- decision matrix
- scenario summary
- FMEA skeleton
- report outline

## Template Selection Rule

Choose template based on user need:

- wants full decision document → Template A
- wants meeting/review material → Template B
- wants browser artifact → Template C
- gates not fully met but decision framing useful → Template D

If more than one template seems relevant, build from the closest base template and borrow only one secondary pattern.

For examples of how outputs evolve from one mode to another, see:

- [references/output-progression-example.md](./output-progression-example.md)
