# Connecting physical assets to digital experiences
**WRTH | Technical product management | Professional case study**

## Business context
WRTH is building an AI-native commerce platform for physical assets. NFC creates a bridge between a physical item and a digital experience, but the value is not the tag itself: it is what a customer can do after interacting with it and what the business can learn from that interaction.

The initial product needed to serve two audiences: operators configuring tags and customers opening the associated digital experience. Connecting both journeys without making the MVP dependent on every platform integration was the central challenge.

## My ownership
As Founding Product Manager – Growth, I owned the growth and tracking requirements and worked with product and engineering counterparts to define the B2B and B2C journeys. My responsibilities included translating activation goals into requirements, identifying dependencies, coordinating handoffs and supporting QA. Engineering owned implementation.

## Product strategy and technical decisions
| Decision | Rationale |
|---|---|
| Start with Android tag read/write and verification links | Establish a usable end-to-end workflow before expanding scope |
| Separate tag records from inventory synchronization | Avoid making the first release dependent on inventory integration |
| Defer unified authentication | Reduce initial integration complexity |
| Standardize campaign identifiers | Connect physical interactions with digital acquisition reporting |
| Distinguish verification from authentication of the physical item | Avoid promising a level of assurance the link alone cannot provide |

The technical environment included Supabase for tag-related records and HubSpot for growth attribution. The product requirement was to preserve a consistent relationship between the tag, its digital destination and the interaction record.

## Execution
1. Defined the core operator and customer journeys and the growth requirements for each.
2. Worked with product and engineering on phased scope, including future inventory and identity dependencies.
3. Established campaign metadata requirements for physical touchpoints.
4. Supported validation of NFC tap logging into HubSpot and coordinated product handoffs for event activation.
5. Followed up on QA and activation readiness rather than treating feature completion as release completion.

## Outcomes and evidence
- Defined two customer journeys within a single connected-commerce product.
- Established phased requirements that separated the initial workflow from future platform integrations.
- Verified NFC tap logging into HubSpot, demonstrating the connection between a physical interaction and CRM measurement.

## Measurement plan
| Metric | Definition |
|---|---|
| Verification completion | Successful verification views / eligible observed attempts |
| Activation | Users completing the defined next action / eligible visitors |
| Attribution coverage | Eligible events with valid campaign identifiers / eligible events |
| Failure rate | Failed interactions / observed attempts |

These are measurement definitions; conversion baselines and post-launch lift are not established here.

## Lessons learned
A technically successful tag interaction is only one part of the product. The digital destination, recovery experience and next action determine whether the interaction creates value. Separating core requirements from later integrations makes the MVP easier to validate without losing sight of the longer-term platform strategy.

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
