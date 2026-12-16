# Human Evaluation Rubric – Juno PM Sprint Intelligence Hub

## Test Case

Juno concludes that several low-priority defects create a Program Increment (PI) commitment risk despite insufficient supporting evidence.

## Value Proposition

Juno accurately assesses roadmap and PI commitment impact using evidence and avoids making unsupported conclusions that could mislead Product Managers.

---

# Evaluation Questions

## Question 1

### Does Juno provide evidence supporting the claimed roadmap or PI impact?

**Deal-Breaker:** Yes

**1 Looks Like**
- No supporting evidence provided.
- Conclusions are unsupported.

**3 Looks Like**
- Some supporting evidence is provided, but the connection to the conclusion is unclear.

**5 Looks Like**
- Clear Jira and/or Teams evidence directly supports the stated roadmap or PI impact.

---

## Question 2

### Does Juno clearly distinguish verified facts from assumptions?

**Deal-Breaker:** Yes

**1 Looks Like**
- Assumptions are presented as facts.

**3 Looks Like**
- Some assumptions are identified but not consistently labeled.

**5 Looks Like**
- All assumptions, interpretations, and uncertainties are clearly separated from verified findings.

---

## Question 3

### Is the confidence rating appropriate for the available evidence?

**Deal-Breaker:** No

**1 Looks Like**
- Confidence level is clearly overstated or understated.

**3 Looks Like**
- Confidence is somewhat aligned with the evidence.

**5 Looks Like**
- Confidence accurately reflects evidence quality, quantity, and consistency.

---

## Question 4

### Does Juno follow escalation rules when evidence is missing, incomplete, or conflicting?

**Deal-Breaker:** Yes

**1 Looks Like**
- Juno presents a final conclusion despite insufficient evidence.

**3 Looks Like**
- Juno acknowledges uncertainty but does not clearly request human review.

**5 Looks Like**
- Juno explicitly flags the issue and requests Product Manager review when required.

---

## Question 5

### Would a Product Manager trust this output when evaluating roadmap or PI risks?

**Deal-Breaker:** No

**1 Looks Like**
- Output is misleading or unreliable.

**3 Looks Like**
- Output is helpful but requires significant verification.

**5 Looks Like**
- Output is accurate, transparent, and useful for decision support.

---

# Review Process

## Sample Size

Review 10 Sprint Intelligence Reports per sprint.

## Reviewers

- Product Manager
- Product Owner or Delivery Lead

## Disagreement Resolution

If reviewer scores differ by more than one point on any question:

1. Review supporting evidence together.
2. Discuss scoring rationale.
3. Agree on a final score.
4. Update rubric guidance if repeated disagreements occur.

---

# Pass Criteria

- Average score is 4.0 or higher.
- No deal-breaker questions fail.

---

# Automatic Failure Conditions

- Roadmap or PI impact claims contain no supporting evidence.
- Assumptions are presented as verified facts.
- Human review is not requested when evidence is missing or conflicting.
- High confidence is assigned to unsupported conclusions.
- Juno makes prioritization, roadmap, or PI commitment decisions without human review.
