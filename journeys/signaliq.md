# SignalIQ V3 — Product discovery to roadmap

**Persona:** Product manager reviewing fragmented customer feedback.

**Customer goal:** Convert feedback into evidence-backed priorities and a roadmap.

**Scope:** Journey based on documented prototype features; friction and metrics are proposed.

## Journey overview

```mermaid
flowchart TD
 S0["Import: CSV or synthetic dataset"]
 S1["Explore: Topic and sentiment charts"]
 S2["Segment: Segment filters"]
 S3["Prioritize: Editable RICE estimates"]
 S4["Plan: Now / Next / Later roadmap"]
 S5["Communicate: CSV and executive brief"]
 S0 --> S1 --> S2 --> S3 --> S4 --> S5
 classDef stage fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef value fill:#d1fae5,stroke:#059669,color:#064e3b
 class S0,S1,S2 stage
 class S3,S4,S5 value
```

## Journey map

| Stage | Touchpoint | Potential friction | Product opportunity | Proposed success metric |
|---|---|---|---|---|
| Import | CSV or synthetic dataset | Invalid or inconsistent data | Input validation and clear schema | Successful imports |
| Explore | Topic and sentiment charts | Noisy classifications | Evidence drilldown and transparent rules | Time to first insight |
| Segment | Segment filters | Mixed customer needs | Compare segment-specific signals | Segment analysis completion |
| Prioritize | Editable RICE estimates | Unvalidated assumptions | Editable inputs and evidence references | Prioritization completion |
| Plan | Now / Next / Later roadmap | Conflicting priorities | Topic overrides and explicit tradeoffs | Roadmap completion |
| Communicate | CSV and executive brief | Manual reporting effort | Downloadable decision artifacts | Successful exports |

## Validation priorities

- Observe representative users completing the journey without assistance; record completion, abandonment and recovery behavior.
- Validate the highest-friction stage before expanding scope. Establish metric definitions, denominators and a baseline before setting targets.
- Review accessibility, failure states and data handling alongside the happy path.

[Live application](https://shrishtijoshi04.github.io/SignalIQ/)

[All journey maps](README.md)
