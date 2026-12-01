# Growth KPI tree

Candidate north star: weekly accounts completing a defined meaningful asset workflow. Validate its relationship to customer value and retention before adoption.

```mermaid
flowchart TD
 A["Weekly activated accounts"] --> B["New activated accounts"]
 A --> C["Returning active accounts"]
 B --> D["Eligible new accounts"]
 B --> E["Activation rate"]
 C --> F["Prior active accounts"]
 C --> G["Repeat activity rate"]
 H["Commercial outcomes"] --> I["Qualified opportunities"]
 H --> J["Won accounts"]
 H --> K["New recurring revenue"]
 L["Guardrails"] --> M["Reliability"]
 L --> N["Attribution coverage"]
 L --> O["Support burden"]
```

New and returning groups must be mutually exclusive. New activated accounts = eligible new accounts × activation rate for the same cohort/window. Returning activity requires a defined prior-active population and matching window.

| Metric | Definition | Suggested cadence |
|---|---|---|
| Activation rate | Activated eligible accounts / eligible accounts | Weekly cohort |
| Time to value | Median elapsed time from signup to first value among activated accounts; report non-activation separately | Weekly |
| Repeat activity | Returning active accounts / eligible prior active accounts | Weekly |
| Qualified lead rate | Qualified contacts / eligible new contacts | Weekly |
| Attribution coverage | Eligible events with valid metadata / eligible events | Daily |
| CAC | Acquisition spend / new paying accounts, matched period or cohort | Monthly |
| Payback | CAC / monthly gross profit per acquired account | Monthly |
| Reliability | Successful eligible interactions / observed attempts | Daily |

Proposed ownership: growth owns acquisition and activation definitions; engineering owns instrumentation and reliability; sales owns opportunity stages; finance validates cost and revenue. Review denominators, missingness and cohort maturity before interpreting movement. No baseline or target is asserted.
