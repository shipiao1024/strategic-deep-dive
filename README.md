# strategic-deep-dive

`strategic-deep-dive` is a Codex skill for high-stakes, coupled, externally-dependent strategic reasoning.

It is designed for topics that cannot be handled well by quick intuition or decorative summary alone. The skill enforces a structured workflow:

1. expand intent
2. audit the demand
3. form falsifiable hypotheses
4. execute hypothesis-driven research
5. calibrate against external facts
6. test first principles
7. establish the topic formally
8. excavate root problems
9. stress-test conclusions by scenario
10. decompose the problem
11. run a pre-mortem
12. package only when evidence and maturity gates pass

## What This Skill Produces

Depending on reasoning maturity and user need, the skill can produce:

- process-oriented reasoning turns
- state summaries
- convergence drafts
- detailed reports
- 8-10 page presentation drafts
- HTML review artifacts

## Directory Layout

- `SKILL.md`: main skill definition
- `references/`: research, state-machine, report-mode, and template references
- `assets/`: reusable HTML/CSS report assets
- `agents/`: agent/provider configuration

## Internal Logic

The skill separates:

- reasoning maturity
- evidence quality
- packaging mode

This prevents a common failure mode where a polished report is generated before the reasoning is mature enough to support it.

## Packaging System

The reporting layer supports:

- state summary
- convergence draft
- detailed report
- presentation draft
- HTML review artifact

Key packaging references:

- `references/report-protocol.md`
- `references/report-modes.md`
- `references/report-templates.md`
- `references/html-review-template.md`
- `references/output-progression-example.md`

## Recommended Use

Use this skill when the topic is:

- strategically important
- multi-factor and coupled
- dependent on external reality
- likely to contain framing errors
- expected to end in a decision, architecture direction, or implementation path

Do not use it for simple factual questions or decorative writeups.
