# Design: small-business lead intake and outreach

**Type:** Hypothetical scenario. **Status:** Not built, not approved.

## Problem
Manual outreach means copying details, checking duplicates, drafting messages and remembering follow-ups.

## Workflow
```mermaid
flowchart LR
  S[Prospect added] --> V{Valid and new?}
  V -->|No| X[Exception list]
  V -->|Yes| D[AI drafts message] --> H{Person approves?}
  H -->|Edit| D
  H -->|No| X
  H -->|Yes| M[Send] --> F[Schedule follow-up] --> G[Log status]
```

## Tool selection
| Need | Example choice | Why |
|---|---|---|
| Prospect list | Google Sheets | Familiar, easy to audit |
| Workflow | n8n | Visual steps, connects tools |
| Drafting | A language model | Saves typing; a person checks facts |

## Human approval and exceptions
A person approves every first message. Opt-outs stop follow-ups immediately. Failed sends get an owner. Contact data is gathered and used lawfully.

## Cost-benefit method
Benefit = minutes saved x volume x hourly cost. Cost = tool fees + setup + maintenance. Measure a manual sample first; no figures are assumed.

## Performance measures
Draft approval rate · exception rate · time per prospect · reply rate · opt-out rate. Pause if errors or opt-outs rise.
