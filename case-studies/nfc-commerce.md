# Connecting physical assets to digital experiences
**WRTH | Technical product management | Professional case study**

## Context and problem
Physical asset interactions need a consistent digital destination and a measurable customer journey. The product challenge was to make tag interactions useful for customers and growth teams without coupling the initial release to every future platform dependency.

## My contribution
I shaped growth and tracking requirements, coordinated with product and engineering counterparts on customer journeys and technical decisions, and supported QA and activation readiness. I partnered with engineering on implementation.

## Decisions and tradeoffs
- Prioritize tag reading/writing and verification journeys in the initial scope.
- Treat inventory synchronization and unified identity as later dependencies rather than blocking initial validation.
- Separate verification success from marketing attribution; a successful scan should not imply that a physical item is independently authenticated.
- Define consistent campaign identifiers so physical touchpoints can be evaluated alongside digital acquisition.

## Execution and evidence
Translated requirements into phased scope, coordinated handoffs and supported validation of campaign tap logging into CRM.

## Measurement plan
| Metric | Definition |
|---|---|
| Verification completion | Successful verification views / eligible attempts |
| Activation | Users completing the defined next action / eligible visitors |
| Attribution coverage | Eligible events with valid campaign identifiers / eligible events |
| Reliability | Failed interactions / attempted interactions |

## Learning
Decouple the customer-facing MVP from downstream integration complexity. Validate the full journey and failure states before scaling.

## Product architecture — conceptual

```mermaid
flowchart TD
 subgraph Operator["Operator experience"]
 A["Android NFC companion"] --> B["Read / write tag"]
 A --> C["Configure verification link"]
 end
 C --> D["Identifier and tag registry"]
 B --> E["Physical NFC tag"]
 E --> F["Customer mobile browser"]
 F --> G["Verification page"]
 G --> D
 G --> H["Interaction event"]
 H --> I["Campaign attribution"]
 I --> J["CRM reporting"]
 D -. Future integration .-> K["Inventory system"]
 A -. Future integration .-> L["Unified identity"]
 classDef core fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef growth fill:#d1fae5,stroke:#059669,color:#064e3b
 classDef future fill:#f1f5f9,stroke:#64748b,color:#334155
 class A,B,C,D,E,F,G core
 class H,I,J growth
 class K,L future
```

The initial scope separates tag configuration and verification from downstream inventory and identity dependencies. A valid link resolves a digital record; it does not establish physical authenticity. Campaign tap logging into CRM was validated.

## Customer experience

[Explore the NFC customer journey](../journeys/nfc-customer.md) — discovery, tap, verification, activation and recovery opportunities.

## Growth measurement and expansion

[Physical-to-digital growth loop](../growth/growth-loops.md) · [NFC acquisition funnel](../growth/funnels.md) · [Campaign attribution](../growth/attribution.md)
