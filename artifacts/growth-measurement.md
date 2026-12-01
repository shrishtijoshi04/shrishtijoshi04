# Growth measurement and attribution framework (illustrative)

## Journey
Physical or digital touchpoint → landing page → qualified signup → activation → opportunity.

## Event contract
| Event | Required fields |
|---|---|
| touchpoint_open | event_id, timestamp, campaign_id, source |
| signup_completed | event_id, timestamp, pseudonymous contact_id |
| activation_completed | event_id, timestamp, contact_id, activation_type |
| opportunity_created | event_id, timestamp, contact_id, opportunity_id |

## Measurement
Attribution coverage = eligible events with valid campaign metadata / eligible events. Activation rate = activated eligible signups / eligible signups within a defined window. Deduplicate by event ID; reconcile identity only with appropriate consent.

## Experiment example
Hypothesis: a clearer landing-page CTA improves qualified signup. Randomize eligible visitors; predefine conversion, guardrails, sample size and stopping rule. Report uncertainty and practical impact. Attribution alone does not prove incrementality.

## Extended measurement library

[Growth strategy frameworks](../growth/README.md)
