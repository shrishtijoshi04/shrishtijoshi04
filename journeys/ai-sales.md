# VoiceBotics AI — Sales automation journey

**Persona:** Sales operator using conversational AI and CRM workflows.

**Customer goal:** Capture a lead interaction and reliably progress the sales workflow.

**Scope:** Conceptual journey based on documented conversational AI and CRM delivery work.

## Journey overview

```mermaid
flowchart TD
 S0["Configure: Application and CRM setup"]
 S1["Engage: Conversation or audio interface"]
 S2["Interpret: AI workflow"]
 S3["Sync: CRM integration"]
 S4["Follow up: Sales workflow"]
 S5["Review: Operational reporting"]
 S0 --> S1 --> S2 --> S3 --> S4 --> S5
 classDef stage fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef value fill:#d1fae5,stroke:#059669,color:#064e3b
 class S0,S1,S2 stage
 class S3,S4,S5 value
```

## Journey map

| Stage | Touchpoint | Potential friction | Product opportunity | Proposed success metric |
|---|---|---|---|---|
| Configure | Application and CRM setup | Missing credentials or fields | Guided integration checks | Setup success |
| Engage | Conversation or audio interface | Poor audio or delayed response | Clear processing and retry states | Successful interactions |
| Interpret | AI workflow | Ambiguous or inaccurate output | Review and correction controls | Reviewed output accuracy |
| Sync | CRM integration | Duplicate or failed writes | Validation and recoverable errors | Successful CRM updates |
| Follow up | Sales workflow | Missed or delayed handoff | Clear ownership and status | Lead response time |
| Review | Operational reporting | Limited failure visibility | Exception review and QA feedback | Workflow completion |

## Validation priorities

- Observe representative users completing the journey without assistance; record completion, abandonment and recovery behavior.
- Validate the highest-friction stage before expanding scope. Establish metric definitions, denominators and a baseline before setting targets.
- Review accessibility, failure states and data handling alongside the happy path.

[Related professional case study](../case-studies/ai-sales-automation.md)

[All journey maps](README.md)
