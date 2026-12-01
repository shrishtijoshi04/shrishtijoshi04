# PRD | Connected asset verification (illustrative)

## Objective
Enable a visitor to reach a meaningful digital asset page from a physical touchpoint and record eligible interactions.

## Personas
Asset operator configuring a tag; visitor accessing an asset page; growth analyst evaluating engagement.

## MVP requirements
| Requirement | Acceptance criteria |
|---|---|
| Register identifier | Unique identifier created; duplicates rejected |
| Resolve link | Valid identifier opens intended page; unknown identifier displays safe error |
| Record interaction | Eligible event includes timestamp and campaign metadata; failure does not block page |
| Manage tag | Authorized operator can update destination; unauthorized changes rejected |

## Conceptual architecture
```mermaid
flowchart LR
 A[Physical touchpoint] --> B[Public resolver]
 B --> C[Asset page]
 B --> D[Event collector]
 D --> E[Reporting]
 F[Authorized operator] --> G[Registry]
 G --> B
```
## Non-goals
Proof of physical authenticity, ownership transfer, inventory sync and production identity integration.
## Risks
Cloned tags, invalid identifiers, privacy exposure and duplicate events. Use authorization, minimal public data and deduplication; do not equate a valid URL with authenticity.
## Success
Verification completion, attribution coverage and activation; establish baseline before setting targets.
