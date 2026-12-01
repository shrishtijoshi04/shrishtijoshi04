# Acquisition and activation funnels

A measurement design for connected commerce, based on campaign tracking and onboarding requirements.

```mermaid
flowchart TD
 A["QR / NFC / web / referral"] --> B["Eligible landing sessions"]
 B --> C["Unique completed signups"]
 C --> D["Qualified contacts"]
 D --> E["Activated accounts"]
 E --> F["Sales opportunities"]
 F --> G["Won accounts"]
```

| Stage | Proposed event | Conversion denominator | Diagnostic |
|---|---|---|---|
| Entry | touchpoint_open | Eligible entry attempts, where observable | Invalid links |
| Landing | landing_view | Eligible entry sessions | Load failure |
| Signup | signup_completed | Unique eligible landing sessions | Form abandonment |
| Qualification | lead_qualified | Unique completed signups | Missing fit information |
| Activation | activation_completed | Eligible qualified accounts | Setup friction |
| Opportunity | opportunity_created | Activated accounts | Handoff delay |
| Won | opportunity_won | Eligible opportunities | Sales cycle |

Use a signup cohort, fixed observation window and stable identity mapping. Session-to-contact transitions require explicit reconciliation; do not divide unrelated populations. Sales stages are proposed, not measured outcomes.

## NFC sub-funnel
Tag interaction → verification page loaded → record resolved → eligible next action → completed action. Separate page reliability from activation. Physical attempts that never reach the server cannot be inferred from server logs.

## Diagnostic workflow
Compare cohorts by campaign, source, device and customer type. Investigate instrumentation gaps before interpreting conversion changes. Rank friction by eligible volume, drop-off, customer impact and implementation effort.
