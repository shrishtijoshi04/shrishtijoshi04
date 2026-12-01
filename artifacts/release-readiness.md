# Release readiness playbook (illustrative)

| Gate | Evidence | Accountable role |
|---|---|---|
| Scope | Accepted requirements and non-goals | Product |
| Integration | Contract tests and error handling | Engineering |
| Quality | Regression and UAT results | QA |
| Measurement | Event validation and dashboard checks | Growth |
| Operations | Support guidance and rollback plan | Release owner |

## Test scenarios
Valid and invalid identifiers; duplicate events; expired sessions; integration outage; unauthorized updates; mobile accessibility; analytics reconciliation.
## Decision
Go only when critical defects are resolved, rollback is actionable and accountable owners accept residual risk. Record exceptions with owner, deadline and mitigation.
## After launch
Review reliability, activation, support volume and attribution quality. Escalate material deviations; document learning and next actions.
