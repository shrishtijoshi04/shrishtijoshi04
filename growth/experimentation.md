# Growth experimentation playbook

## Decision process

```mermaid
flowchart TD
 A["Identify measured friction"] --> B["Hypothesis and ICE ranking"]
 B --> C["Define population and metrics"]
 C --> D["Randomize and validate instrumentation"]
 D --> E["Run to planned horizon"]
 E --> F["Analyze effect and uncertainty"]
 F --> G{"Decision"}
 G --> H["Ship with monitoring"]
 G --> I["Iterate or stop"]
 H --> A
 I --> A
```

| Candidate | Hypothesis | Primary metric | Guardrail |
|---|---|---|---|
| NFC CTA | Clearer instructions increase completed next actions | Activated eligible visitors / eligible visitors | Page reliability |
| Vendor form | Fewer required fields improve signup | Completed signups / eligible visitors | Qualified lead rate |
| Creator landing page | Clear cohort benefits improve registration | Registrations / eligible visitors | Unsubscribe rate |
| Lead routing | Faster routing improves timely follow-up | Leads contacted within defined SLA / eligible leads | Incorrect routing |

Rank using ICE = impact × confidence × ease (each 1–10); scores are planning judgments. Record evidence and dependencies, not just rank.

## Experiment contract
Define hypothesis, eligibility, randomization unit, exposure logging, primary metric, guardrails, baseline, minimum detectable effect, alpha, power, sample size, fixed duration and stopping rule. For shared physical tags or vendors, consider cluster assignment and account for correlation. Check sample ratio mismatch, missing data and contamination. Do not repeatedly peek at fixed-horizon tests.

Report absolute and relative lift, confidence interval, sample sizes and guardrail outcomes. Ship only when practical value, uncertainty and operational risk justify it; otherwise iterate, stop or collect evidence under a new plan.

[GrowthOS live experimentation workspace](https://shrishtijoshi04.github.io/GrowthOS/) implements illustrative statistical and planning tools; it does not assign real users or run live experiments.
