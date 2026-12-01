# Campaign attribution and CRM measurement

## Campaign hierarchy

```mermaid
flowchart TD
 A["Events 2026"] --> B["Child event campaign"]
 B --> C["QR touchpoint"]
 B --> D["NFC touchpoint"]
 C --> E["Landing session"]
 D --> E
 E --> F["Form / contact identity"]
 E --> G["Interaction record"]
 F --> H["CRM campaign reporting"]
 G --> H
```

Example convention: `?utm_source=nfc&utm_medium=physical&utm_campaign=event-slug&utm_content=tag-id`. Use qr for QR entry; blog/content for educational content. Identifiers are examples, not live campaign data.

| Field | Purpose | Validation |
|---|---|---|
| event_id | Idempotency | Unique per interaction |
| timestamp | Ordering and cohort windows | UTC, valid timestamp |
| campaign_id | Child campaign mapping | Known taxonomy |
| source / medium | Acquisition channel | Controlled vocabulary |
| content | Touchpoint identifier | No personal data |
| session_id | Anonymous journey linkage | Consent-aware |
| contact_id | Known identity | Link only when permitted |

Preserve original first-touch fields; record latest eligible touch separately; retain interaction history. Define lookback windows before reporting. Direct or unknown traffic must remain explicit. Never overwrite original attribution with a later touch. Deduplicate events by event ID and contacts using approved CRM identity rules.

## Lead scoring design
Illustrative rules, not deployed thresholds: fit (0–50), intent (0–30), engagement (0–20). Exclude ineligible contacts before scoring. Decay stale engagement, cap repeated low-value events, and route high scores for human review. Calibrate against downstream qualification and conversion; audit false positives and segment bias.

## QA
Test missing UTMs, invalid campaign slugs, repeated taps, anonymous-to-known linkage, duplicate form submissions and CRM write failures. Reconcile source event counts against CRM records. Attribution describes observed association, not causal lift.
