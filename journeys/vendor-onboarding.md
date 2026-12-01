# WRTH — B2B vendor onboarding

**Persona:** Vendor or physical asset business seeking a connected commerce workflow.

**Customer goal:** Understand the offering, register interest and reach a meaningful first activation.

**Scope:** Conceptual journey based on vendor onboarding and CRM requirements.

## Journey overview

```mermaid
flowchart TD
 S0["Discovery: Event, referral or website"]
 S1["Interest: Demo or vendor form"]
 S2["Qualification: CRM and sales follow-up"]
 S3["Onboarding: Guided setup"]
 S4["Activation: First eligible asset workflow"]
 S5["Retention: Follow-up and support"]
 S0 --> S1 --> S2 --> S3 --> S4 --> S5
 classDef stage fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef value fill:#d1fae5,stroke:#059669,color:#064e3b
 class S0,S1,S2 stage
 class S3,S4,S5 value
```

## Journey map

| Stage | Touchpoint | Potential friction | Product opportunity | Proposed success metric |
|---|---|---|---|---|
| Discovery | Event, referral or website | Unclear value proposition | Segment-specific landing page | Qualified visits |
| Interest | Demo or vendor form | Long or ambiguous form | Progressive data capture and clear next steps | Form completion |
| Qualification | CRM and sales follow-up | Duplicate records or delayed response | Contact deduplication and routing | Time to first response |
| Onboarding | Guided setup | Unclear setup dependencies | Checklist and contextual guidance | Setup completion |
| Activation | First eligible asset workflow | Technical setup friction | Guided first successful action | Time to first value |
| Retention | Follow-up and support | Limited visibility into value | Usage feedback and relevant follow-up | Repeat active vendors |

## Validation priorities

- Observe representative users completing the journey without assistance; record completion, abandonment and recovery behavior.
- Validate the highest-friction stage before expanding scope. Establish metric definitions, denominators and a baseline before setting targets.
- Review accessibility, failure states and data handling alongside the happy path.

[Related professional case study](../case-studies/growth-infrastructure.md)

[All journey maps](README.md)
