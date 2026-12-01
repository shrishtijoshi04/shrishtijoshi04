# Building measurable growth infrastructure
**WRTH | Growth product management | Professional case study**

## Problem
Campaigns spanning events, web forms and physical touchpoints can produce fragmented lead records and inconsistent acquisition reporting.

## My contribution
Established campaign taxonomy and tracking requirements, shaped CRM lead scoring and segmentation, and coordinated campaign-to-CRM workflows with marketing and engineering.

## Product decisions
- Use a consistent parent/child campaign model for reporting across initiatives.
- Capture source, medium, campaign and content identifiers at entry points.
- Separate contact identity, campaign membership and interaction events.
- Treat lead scoring as a prioritization hypothesis, not a guarantee of purchase intent.

## Execution
Defined tracking conventions for QR and NFC journeys, coordinated form attribution requirements and verified tap logging into CRM. Lead scoring and broader growth initiatives were developed as part of the growth roadmap.

## Measurement and validation
Track valid attribution coverage, qualified lead rate, activation and progression to sales opportunities. Compare cohorts using consistent windows and deduplicate contacts. Validate scoring against observed downstream conversion before changing thresholds.

## Learning
Instrumentation is a product capability: without trustworthy event definitions and ownership, optimization becomes guesswork.

## Physical-to-digital acquisition — conceptual

```mermaid
flowchart TD
 A["Event attendee"] --> D["QR / NFC entry"]
 B["Website visitor"] --> E["Campaign landing page"]
 C["Vendor or creator"] --> E
 D --> E
 E --> F["Capture campaign metadata"]
 F --> G["Signup or inquiry"]
 G --> H["Contact record"]
 H --> I["Qualification"]
 I --> J["Activation"]
 J --> K["Sales opportunity"]
 F --> L["Interaction reporting"]
 K --> L
 classDef entry fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef stage fill:#d1fae5,stroke:#059669,color:#064e3b
 class A,B,C,D,E entry
 class F,G,H,I,J,K,L stage
```

The journey connects acquisition sources with downstream qualification and activation. Later stages represent the intended measurement framework, not verified conversion outcomes.

## CRM attribution and lead management — conceptual

```mermaid
flowchart TD
 A["Campaign taxonomy"] --> B["Parent campaign"]
 B --> C["Child campaign"]
 C --> D["Source / medium / campaign / content"]
 E["NFC or QR interaction"] --> F["Event record"]
 D --> F
 G["Form submission"] --> H["Contact identity"]
 D --> G
 F --> I["Attribution reporting"]
 H --> I
 H --> J["Segmentation rules"]
 J --> K["Lead scoring requirements"]
 K --> L["Sales prioritization"]
 I --> M["Campaign performance review"]
 classDef data fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef decision fill:#d1fae5,stroke:#059669,color:#064e3b
 class A,B,C,D,E,F,G,H data
 class I,J,K,L,M decision
```

Campaign identifiers, interaction records and contact identity are separate concepts. Lead scoring and sales prioritization represent design requirements; attribution reporting does not establish incremental impact.

## Customer journeys

- [B2B vendor onboarding](../journeys/vendor-onboarding.md)
- [Creator acquisition and activation](../journeys/creator-activation.md)

## Growth strategy work samples

[Acquisition funnel](../growth/funnels.md) · [Attribution and lead scoring](../growth/attribution.md) · [KPI tree](../growth/kpi-tree.md) · [Experimentation](../growth/experimentation.md)
