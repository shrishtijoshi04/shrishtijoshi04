# WRTH — Creator acquisition and activation

**Persona:** Creator exploring educational resources and commerce opportunities.

**Customer goal:** Discover relevant content, register interest and reach a useful next step.

**Scope:** Proposed journey based on Creator Academy signup and attribution planning.

## Journey overview

```mermaid
flowchart TD
 S0["Discover: Blog or campaign"]
 S1["Explore: Academy landing page"]
 S2["Register: Signup form"]
 S3["Confirm: Confirmation and CRM record"]
 S4["Activate: Cohort invitation or onboarding"]
 S5["Engage: Educational resources"]
 S0 --> S1 --> S2 --> S3 --> S4 --> S5
 classDef stage fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef value fill:#d1fae5,stroke:#059669,color:#064e3b
 class S0,S1,S2 stage
 class S3,S4,S5 value
```

## Journey map

| Stage | Touchpoint | Potential friction | Product opportunity | Proposed success metric |
|---|---|---|---|---|
| Discover | Blog or campaign | Content relevance unclear | Targeted educational content | Qualified content visits |
| Explore | Academy landing page | Unclear benefits | Explain cohort value and expectations | Landing-page engagement |
| Register | Signup form | Excessive fields | Minimal fields and hidden campaign metadata | Signup conversion |
| Confirm | Confirmation and CRM record | Unclear registration status | Clear confirmation and next steps | Confirmation delivery |
| Activate | Cohort invitation or onboarding | Drop-off before participation | Relevant reminders and guidance | First meaningful participation |
| Engage | Educational resources | Limited ongoing value | Feedback-driven content improvements | Repeat participation |

## Validation priorities

- Observe representative users completing the journey without assistance; record completion, abandonment and recovery behavior.
- Validate the highest-friction stage before expanding scope. Establish metric definitions, denominators and a baseline before setting targets.
- Review accessibility, failure states and data handling alongside the happy path.

[Related professional case study](../case-studies/growth-infrastructure.md)

[All journey maps](README.md)
