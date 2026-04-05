# Pre-mortem

## Purpose

The pre-mortem is a mandatory convergence gate executed after Problem Decomposition and before final report generation.

It addresses a specific failure mode of the skill: convergence bias. As reasoning matures through multiple states, it becomes increasingly difficult to challenge the emerging conclusion — not because the conclusion is necessarily right, but because significant effort has been invested in building it. The scenario stress test challenges conclusions structurally. The pre-mortem challenges the entire output as a whole by simulating failure.

## Source

Gary Klein's pre-mortem methodology, adapted for reasoning protocol use.

The original method: before a project launches, assume it has failed 12 months later and work backwards to identify the most likely causes. This surfaces risks that forward-looking planning suppresses, because in failure-mode thinking, people are no longer defending the plan — they are trying to explain what went wrong.

Applied here: before the final report is packaged, assume the report's main conclusions are wrong or harmful in practice. Then identify the most likely reasons why.

## Protocol

### Step 1: Failure Assumption

State the following explicitly:

> "Assume that 12 months from now, the main recommendation in this report has been implemented and has failed significantly, or was never implemented because it was unworkable. What is the single most likely reason this happened?"

Do not answer this question with the most manageable failure mode. Answer it with the most plausible one, even if it is uncomfortable.

### Step 2: Generate Failure Scenarios (3 required)

Produce exactly three failure scenarios. Each must be specific and mechanistic.

**Format per scenario:**

```
Failure scenario [N]:
Claim: [one sentence describing the failure]
Mechanism: [how specifically it unfolds — what breaks, in what sequence]
Root node attacked: [which dependency ledger node this failure originates from]
Was this risk visible in the scenario stress test? [Yes / Partially / No]
Why it was not fully addressed: [honest assessment]
```

### Step 3: Evaluate Coverage

For each failure scenario, check the current report draft:

| Failure Scenario | Currently addressed? | How? | Sufficient? |
|-----------------|---------------------|------|-------------|
| Scenario 1 | Yes / Partial / No | [description] | Yes / No |
| Scenario 2 | Yes / Partial / No | [description] | Yes / No |
| Scenario 3 | Yes / Partial / No | [description] | Yes / No |

### Step 4: Resolution

For each failure scenario that is **not sufficiently addressed**, choose one action:

| Action | When to use |
|--------|-------------|
| **Strengthen conclusion** | The report can be made more robust with additional evidence or a narrower claim |
| **Add boundary condition** | The conclusion is valid but the failure scenario reveals an unstated boundary condition — add it |
| **Downgrade to Working Hypothesis** | The failure scenario reveals the conclusion depends on an assumption that is more fragile than previously assessed |
| **Add explicit risk flag** | The failure is real but outside the scope of the current analysis — flag it visibly in the report |
| **Trigger re-research** | The failure scenario points to a Gap that materially affects the conclusion — re-enter Research Execution |

At least one action must be taken per unaddressed failure scenario. Acknowledging a failure scenario without acting is not acceptable.

### Step 5: Pre-mortem Summary Block

Add this block to the Trace section of the final report:

```
Pre-mortem summary:

Three most likely failure modes identified:
1. [one sentence each]
2. 
3. 

How the report addresses them:
1. [action taken]
2. [action taken]
3. [action taken or explicit flag if out of scope]

Residual risk:
[Any failure mode that is real, acknowledged, and not fully mitigated — stated honestly]
```

This block is required in the final report. Its absence means the pre-mortem was not run.

## Quality Standard for Failure Scenarios

Failure scenarios must not be trivial. A trivial failure scenario is one that:
- describes a problem the report already fully addresses
- is so generic it applies to any analysis ("the data might be wrong")
- attacks a peripheral claim rather than a load-bearing conclusion

A strong failure scenario:
- attacks a load-bearing node in the dependency chain
- has a plausible and specific mechanism
- would be uncomfortable to write if you are invested in the conclusion

If all three failure scenarios feel manageable, you are probably not imagining them with enough specificity. Push harder.

## Relationship to Scenario Stress Testing

The scenario stress test challenges individual conclusions under varied conditions.

The pre-mortem challenges the entire output under the assumption that real-world deployment has failed.

They are complementary, not redundant. The stress test is analytical. The pre-mortem is experiential — it leverages the cognitive shift that comes from imagining failure as already happened.

Run both. Do not substitute one for the other.

## Exit Condition

The pre-mortem is complete when:
- three specific failure scenarios have been generated
- each scenario maps to a root node in the dependency ledger
- every unaddressed scenario has a documented resolution action
- the pre-mortem summary block is drafted for inclusion in the Trace section

Only after this is complete may the final report be packaged.
