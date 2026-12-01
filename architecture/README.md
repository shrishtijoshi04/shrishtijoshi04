# Product architecture

## SignalIQ V3 — Customer intelligence

[Application](https://shrishtijoshi04.github.io/SignalIQ/) · [Architecture and QA](https://github.com/shrishtijoshi04/SignalIQ/blob/main/docs/ARCHITECTURE.md)

```mermaid
flowchart TD
 A["CSV or synthetic feedback"] --> B["Browser parser"]
 B --> C["Rule-based topic and sentiment classification"]
 C --> D["In-memory feedback records"]
 D --> E["Segment and topic aggregation"]
 D --> F["Evidence explorer"]
 E --> G["Editable RICE estimates"]
 G --> H["Roadmap with topic overrides"]
 E --> I["Recommendations and executive insights"]
 H --> J["CSV export"]
 I --> K["Executive text brief"]
 classDef input fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef engine fill:#ede9fe,stroke:#7c3aed,color:#2e1065
 classDef output fill:#d1fae5,stroke:#059669,color:#064e3b
 class A,B input
 class C,D,E,G engine
 class F,H,I,J,K output
```

**Design decisions:** Browser-only processing; deterministic classification rather than LLM inference; session-scoped estimates and overrides; no persistent database. New imports reset estimates and overrides.

## GrowthOS V2 — Growth intelligence

[Application](https://shrishtijoshi04.github.io/GrowthOS/) · [Architecture and QA](https://github.com/shrishtijoshi04/GrowthOS/blob/main/docs/ARCHITECTURE.md)

```mermaid
flowchart TD
 A["Channel CSV or synthetic data"] --> B["Validated channel aggregates"]
 C["Independent demo cohorts"] --> D["Retention engine"]
 B --> E["Funnel and attribution engine"]
 B --> F["Budget projection engine"]
 G["Experiment counts and planning inputs"] --> H["Statistical engine"]
 I["ARPU, margin, churn and CAC"] --> J["Unit economics engine"]
 K["Experiment names, ICE and status"] --> L["Experiment board"]
 L <--> M["Browser localStorage"]
 D --> N["Dashboard"]
 E --> N
 F --> N
 H --> N
 J --> N
 L --> N
 N --> O["Executive text export"]
 classDef input fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef engine fill:#ede9fe,stroke:#7c3aed,color:#2e1065
 classDef output fill:#d1fae5,stroke:#059669,color:#064e3b
 class A,C,G,I,K input
 class B,D,E,F,H,J,L engine
 class M,N,O output
```

**Design decisions:** Pure JavaScript analytics engine separated from DOM rendering. Only experiment board state persists; imported channel data and scenarios are session-only. Budget projections assume constant acquisition efficiency. Cohorts are independent of imported channel data.

## Professional system design case studies

- [NFC companion and verification](../case-studies/nfc-commerce.md)
- [Physical-to-digital acquisition and CRM attribution](../case-studies/growth-infrastructure.md)
- [Conversational AI workflows](../case-studies/ai-sales-automation.md)
