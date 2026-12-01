# WRTH — B2C NFC experience

**Persona:** Customer interacting with a tagged physical asset.

**Customer goal:** Reach the correct digital record and understand the next available action.

**Scope:** Conceptual journey based on NFC verification and attribution requirements; CRM tap logging was validated.

## Journey overview

```mermaid
flowchart TD
 S0["Discover: Physical asset and tag"]
 S1["Tap: NFC-enabled device"]
 S2["Resolve: Verification URL"]
 S3["Understand: Verification page"]
 S4["Act: Relevant next action"]
 S5["Return: Repeat interaction"]
 S0 --> S1 --> S2 --> S3 --> S4 --> S5
 classDef stage fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef value fill:#d1fae5,stroke:#059669,color:#064e3b
 class S0,S1,S2 stage
 class S3,S4,S5 value
```

## Journey map

| Stage | Touchpoint | Potential friction | Product opportunity | Proposed success metric |
|---|---|---|---|---|
| Discover | Physical asset and tag | Unclear reason to tap | Visible call to action | Eligible interactions |
| Tap | NFC-enabled device | Device compatibility or read failure | Instructions and fallback path | Successful reads / attempts |
| Resolve | Verification URL | Invalid or unavailable record | Clear error and recovery state | Successful page loads |
| Understand | Verification page | Confusion about verification meaning | Explain record status without implying physical authenticity | Verification completion |
| Act | Relevant next action | Unclear next step | Contextual call to action | Activation / eligible visitors |
| Return | Repeat interaction | Inconsistent experience | Stable links and reliable records | Repeat interactions |

## Validation priorities

- Observe representative users completing the journey without assistance; record completion, abandonment and recovery behavior.
- Validate the highest-friction stage before expanding scope. Establish metric definitions, denominators and a baseline before setting targets.
- Review accessibility, failure states and data handling alongside the happy path.

[Related professional case study](../case-studies/nfc-commerce.md)

[All journey maps](README.md)
