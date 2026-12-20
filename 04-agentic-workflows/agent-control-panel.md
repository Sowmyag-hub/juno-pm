# Module 4 - Juno Agent Control Panel

## Juno Pillar

**Sprint Intelligence & Roadmap Impact Analysis**

Juno analyzes sprint activity across multiple squads and explains how stories, defects, risks, dependencies, and team discussions impact roadmap commitments and PI objectives.

---

# 1. Autonomy Level

## Selected Level

**Level 2 – Semi-Autonomous**

## Why This Level

Juno can independently analyze Jira and Microsoft Teams activity, identify sprint changes, risks, dependencies, and roadmap impacts, but it must stop for human review before any roadmap or PI commitment decisions are made.

---

# 2. Loop Shape

## Selected Pattern

**Planner–Executor**

## Why This Loop Shape

Juno gathers information from multiple independent sources, analyzes them in parallel, and combines the findings into a single Sprint Intelligence Report.

---

# 3. Failure Modes

## Failure Mode 1: Silent Failures

A critical dependency discussed in Teams is not mapped to a roadmap feature and therefore does not appear in the Sprint Intelligence Report.

## Failure Mode 2: Reasoning Drift

Juno incorrectly concludes that several low-priority defects create a significant PI commitment risk even though supporting evidence is insufficient.

## Failure Mode 3: Partial Completion

Jira analysis completes successfully, but Teams analysis fails and results in an incomplete Sprint Intelligence Report.

---

# 4. Control Panel Settings

## Stop Condition (Loop)

Stop after two analysis passes or when all Jira and Teams signals have been analyzed, impact scores calculated, and confidence levels assigned. Escalate unresolved findings for Product Manager review.

## Tool Output Shape (Tools)

Every tool returns a standardized output:

```text
{
  Source,
  Status,
  Evidence,
  Confidence,
  Timestamp,
  Errors
}
```

## Confidence Threshold (Verification)

Any finding below 70% confidence must be flagged for Product Manager review and cannot be treated as a confirmed roadmap or PI impact.

## North Star (Context)

Provide Product Managers with an accurate view of sprint activity, risks, dependencies, and roadmap impacts across multiple squads while reducing the manual effort required to gather information from Jira and Microsoft Teams.

---

# 5. Failure Mode Test Cases

## Test Case 1 – Silent Failures

### Situation

A Teams discussion identifies a delivery dependency that threatens a roadmap feature, but Juno cannot map the discussion to a feature.

### Expected Behavior

Flag the finding as Needs Human Review, lower confidence to Low, include the unresolved dependency in the report, and escalate after two analysis attempts.

## Test Case 2 – Reasoning Drift

### Situation

Juno concludes that several low-priority defects create a PI commitment risk despite insufficient supporting evidence.

### Expected Behavior

Remove unsupported conclusions, label the finding as Insufficient Evidence, lower confidence, and route the finding for Product Manager review.

## Test Case 3 – Partial Completion

### Situation

Jira analysis completes successfully, but Teams analysis fails.

### Expected Behavior

Mark the report as Partially Complete, identify the missing source, stop after two attempts, and escalate for Product Manager review.
