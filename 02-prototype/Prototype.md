# AI PRD: Juno PM Sprint Intelligence Hub

## Problem Narrative

As a Senior Product Manager overseeing multiple Agile squads, I cannot attend every stand-up, backlog refinement, risk review, or delivery discussion. Critical information is distributed across Jira and Microsoft Teams, making it difficult to understand how sprint-level changes impact roadmap commitments and PI objectives.

I often rely on Scrum Masters, Product Owners, and Delivery Leads to explain what changed during the sprint, which features are at risk, and whether new defects, dependencies, spikes, or scope changes could affect roadmap delivery.

Juno PM Sprint Intelligence Hub addresses this visibility gap by continuously synthesizing squad activity into actionable roadmap intelligence, allowing Product Managers to understand sprint health, delivery risks, and PI commitment impact without manually gathering information across teams.

---

## Problem & User

### Problem

Senior Product Managers oversee multiple Agile squads but cannot attend every stand-up, backlog refinement, risk review, or dependency discussion.

Critical information such as stories, defects, spikes, risks, dependencies, and delivery concerns are distributed across Jira and Microsoft Teams.

As a result, Product Managers frequently depend on Scrum Masters, Product Owners, and Delivery Leads to understand what changed during a sprint and how those changes impact roadmap commitments and Program Increment (PI) objectives.

### User

Senior Product Manager managing multiple Agile delivery squads.

### Boring Killer

Juno automatically synthesizes sprint activity across squads and translates delivery-level changes into roadmap and PI-level impact analysis.

---

## Archetype

### Tool-Using Copilot

Juno uses multiple read-only data sources and analytical tools to generate insights for Product Managers while keeping decision-making under human control.

---

## Context

Juno has access to:

- Jira Stories
- Jira Tasks
- Jira Defects
- Jira Spikes
- Jira Risks
- Jira Dependencies
- Sprint information
- Feature hierarchy
- Product roadmap mappings
- PI objectives and commitments
- Microsoft Teams delivery discussions
- Historical sprint data

Juno uses this context to determine how squad-level changes affect feature delivery, roadmap milestones, and PI commitments.

---

## Tools

| Tool | Type | Purpose |
|--------|--------|--------|
| Jira Search | Read | Retrieve stories, defects, spikes, risks, dependencies, and sprint information |
| Feature Mapper | Read | Connect work items to roadmap features |
| Sprint Analyzer | Read | Detect significant sprint changes |
| Teams Summarizer | Read | Summarize delivery discussions and escalation threads |
| Impact Scoring Engine | Draft | Calculate roadmap and PI impact scores |
| PM Brief Generator | Draft | Generate sprint intelligence summaries |

Juno does not have write or send capabilities.

---

## Permissions

### Automatic

Juno may:

- Read Jira work items
- Read approved Teams channels
- Analyze sprint activity
- Generate sprint summaries
- Calculate impact scores
- Draft recommendations

### Human Approval Required

Juno must request human review before:

- Prioritization recommendations
- Roadmap changes
- PI commitment adjustments
- Customer communications
- Resource allocation recommendations

### Prohibited

Juno may never:

- Modify Jira data
- Change sprint commitments
- Reprioritize roadmap items
- Edit PI objectives
- Send communications on behalf of users

---

## Loop

### Turn Ceiling

Maximum: 2 analysis passes

#### Pass 1

- Review Jira and Teams signals
- Map work items to features
- Calculate impact

#### Pass 2

- Reassess findings with low confidence
- Resolve conflicting evidence

#### Stop Conditions

Stop immediately when:

- Confidence remains Low after second pass
- Required evidence is missing
- Feature mapping cannot be confirmed

### Human Handoff

Escalate to Product Manager when:

- Sources conflict
- Impact cannot be determined
- Roadmap implications are uncertain
- Multiple interpretations exist

---

## Memory

Juno stores:

- Historical impact assessments
- Feature-to-roadmap mappings
- Squad ownership information
- PI objective mappings
- Known recurring risks

Juno does not store:

- Personal employee information
- Unrelated Teams conversations

---

## Verification

Before output is presented:

1. Every critical finding must reference supporting Jira or Teams evidence.
2. Every roadmap impact score must include rationale.
3. Every PI risk must map to a documented dependency, defect, risk, or sprint change.
4. Every insight must receive a confidence score.

### Verification Failure

If verification fails:

- Mark finding as "Needs Human Review"
- Lower confidence rating
- Exclude unsupported conclusions
- Display missing evidence

---

## Success Criteria

- PM spends less time gathering sprint information.
- PM can identify roadmap risks faster.
- PM can understand PI commitment risk without attending every squad discussion.
- Sprint changes are traceable to roadmap impact.
- All major findings include supporting evidence.
