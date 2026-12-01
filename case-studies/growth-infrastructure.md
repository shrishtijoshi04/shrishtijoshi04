# Building measurable growth infrastructure
**WRTH | Growth product management | Professional case study**

## Business context
At WRTH, acquisition spans physical events, website journeys, vendor inquiries and creator programs. Without a common measurement model, these touchpoints can generate disconnected contact records and make it difficult to understand which initiatives contribute to qualified pipeline.

The growth problem was therefore both commercial and technical: establish a consistent way to capture demand, preserve its source and support meaningful follow-up.

## My ownership
Across my founding PM and VP of Product Growth responsibilities, I shaped campaign taxonomy, CRM attribution, lead scoring and segmentation requirements. I coordinated with marketing, product and engineering on landing pages, form capture, campaign reporting and activation workflows.

## Strategy and decisions
| Decision | Rationale |
|---|---|
| Parent/child campaign hierarchy | Compare individual events while retaining an aggregate view |
| Standard source, medium, campaign and content fields | Make physical and digital entry points comparable |
| Separate contact identity from interaction events | Preserve repeat engagement without inflating unique leads |
| Define lead scoring as a prioritization tool | Support follow-up without treating engagement as guaranteed purchase intent |
| Capture attribution at the form and touchpoint | Reduce loss of campaign context during registration |

## Execution
- Established campaign conventions for QR and NFC interactions, including touchpoint-level identifiers.
- Coordinated HubSpot campaign and form requirements for event registration, vendor onboarding and creator acquisition.
- Defined contact segmentation and lead scoring requirements as part of the growth roadmap.
- Validated NFC tap logging into CRM and used that evidence to connect technical delivery with growth reporting.
- Shaped Creator Academy signup attribution requirements, including hidden campaign fields and contact-type capture.

## Outcomes and evidence
The work established a common measurement approach across physical and digital acquisition channels. NFC tap logging into HubSpot was validated. Campaign taxonomy, form attribution and lead management requirements provided a foundation for comparing initiatives and prioritizing follow-up. Lead scoring calibration and downstream conversion impact remain separate validation questions.

## Measurement and validation
| Metric | Business question |
|---|---|
| Attribution coverage | Can eligible interactions be tied to a known campaign? |
| Qualified lead rate | Are acquisition channels attracting relevant contacts? |
| Activation rate | Are eligible customers reaching meaningful value? |
| Opportunity progression | Are qualified contacts moving into the sales process? |
| Time to response | Are leads receiving timely follow-up? |

Compare consistent cohorts and observation windows, reconcile identity and audit missing metadata before interpreting results.

## Lessons learned
Growth infrastructure is not simply a reporting project. Campaign taxonomy, identity, event definitions and CRM ownership influence whether a team can make reliable decisions. Attribution provides a view of observed journeys; controlled experiments are needed to establish incremental impact.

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
