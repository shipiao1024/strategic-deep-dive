# Hypothesis Formation

## Purpose

Hypothesis Formation converts the user's intent and demand audit into a set of specific, testable propositions before any research begins.

This state exists because research without hypotheses produces information without jobs. When you search without a specific proposition to test, findings are hard to bind to conclusions — the connection between evidence and judgment remains loose. The result is a report that cites sources but cannot explain why those sources change the answer.

Hypothesis Formation forces you to commit to a directional answer before you have full evidence, so that the research phase can be designed to test rather than explore.

## What a Valid Hypothesis Looks Like

A hypothesis is not a question. It is not a direction. It is a falsifiable claim.

| Type | Example |
|------|---------|
| **Question (invalid)** | "Does AI adoption require organizational change?" |
| **Direction (invalid)** | "AI adoption probably affects teams" |
| **Hypothesis (valid)** | "Enterprises that adopt LLMs without restructuring their data governance layer will fail at production deployment within 18 months, regardless of model quality" |

A valid hypothesis:
- makes a specific claim about a specific mechanism or outcome
- can be confirmed or contradicted by evidence
- has a clear failure condition (what would prove it wrong)
- is relevant to the essential need identified in the Requirements Audit

## How Many Hypotheses

Form **2–4 hypotheses** per reasoning session.

Too few: forces false convergence before evidence.  
Too many: diffuses research effort, produces shallow confirmation of many claims instead of deep testing of few.

Each hypothesis should address a different first-order branch of the reasoning map. Do not form multiple hypotheses about the same sub-issue.

## Hypothesis Types

Use at least two different types:

| Type | What It Claims | Example |
|------|---------------|---------|
| **Causal** | A causes B through mechanism M | "Fragmented data ownership causes LLM deployment failure because model performance is bottlenecked by data access latency, not model quality" |
| **Structural** | The system has property X that determines outcome Y | "Most enterprises are in a local-maximum trap: current ML tooling optimizes for model iteration speed but structurally prevents the deployment reliability needed for production" |
| **Comparative** | Option A outperforms Option B under condition C | "RAG outperforms fine-tuning for domain knowledge tasks when the knowledge base updates more frequently than quarterly" |
| **Threshold** | The outcome changes qualitatively above/below level X | "Under 10B parameters, model performance on structured reasoning tasks degrades non-linearly — the cost-performance curve breaks" |

## Forming Hypotheses from the Demand Audit

At the end of Requirements Audit, the essential need and key constraints are known. Use them to construct hypotheses.

Protocol:
1. Take the essential need: what is fundamentally being optimized or protected?
2. Identify the primary mechanism you currently believe drives or blocks that objective
3. State it as a falsifiable claim about that mechanism
4. Identify what evidence would confirm it and what evidence would contradict it

For each hypothesis, complete this card before moving to Research Execution:

```
Hypothesis: [specific falsifiable claim]
Type: [Causal / Structural / Comparative / Threshold]
Confirmation evidence: [what finding would increase confidence to >70%]
Contradiction evidence: [what finding would decrease confidence to <30%]
Current confidence: [0–100%]
Research queries needed: [2–4 specific search queries targeting this hypothesis]
```

## Hypothesis Confidence Tracking

Assign a confidence level to each hypothesis at formation time:

- **Seeded** (10–30%): based on user intuition or surface pattern only
- **Preliminary** (30–50%): directionally supported by at least one example or analogy
- **Working** (50–70%): consistent with available information but not yet tested against contrary evidence
- **Supported** (70–90%): confirmed by multiple independent sources with no strong contradicting evidence
- **Stable** (90%+): confirmed and adversarially tested

Only **Supported** or **Stable** hypotheses may become Stable Conclusions in the final report.  
**Working** hypotheses may appear as Working Hypotheses.  
**Preliminary** and **Seeded** hypotheses must either be elevated by research or dropped before the report.

## Hypothesis-to-Conclusion Path

Hypotheses are the bridge between the demand audit and the final report. The path is:

```
Essential Need
  └─ Hypothesis (formed here)
       └─ Research queries (designed to test this hypothesis)
            └─ Evidence findings (confirm / contradict / partially confirm)
                 └─ Updated confidence level
                      └─ Stable → Stable Conclusion in report
                      └─ Working → Working Hypothesis in report
                      └─ Preliminary → dropped or needs more research
```

Do not form conclusions in the report that cannot be traced back to a hypothesis with a confidence level above Working.

## Exit Condition

Leave this state when:
- 2–4 hypotheses are formed with complete hypothesis cards
- each hypothesis maps to at least one primary branch in the reasoning map
- each hypothesis has 2–4 designated research queries ready for execution
- the hypotheses collectively cover the essential need without overlapping excessively

If the hypotheses feel too vague to write specific research queries for, they are still directions, not hypotheses. Push further until specific falsifiable claims emerge.
