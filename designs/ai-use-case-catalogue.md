# AI use-case catalogue for operations

**Type:** Proposed. These are candidate uses, not deployed systems.

| Use case | What AI does | Human checkpoint | Measure |
|---|---|---|---|
| Meeting notes to action list | Summarise discussion into owners and dates | Owner confirms actions | Share of actions accepted unchanged |
| Request intake triage | Classify requests and flag missing details | Manager confirms priority | Rework from unclear briefs |
| Weekly status drafting | Draft updates from the tracker | Author edits before sending | Preparation time |
| Customer query routing | Suggest category and reply | Person sends the reply | First-response time, wrong routing |
| Outreach drafting | Draft first messages from prospect details | Every message approved | Reply and opt-out rates |
| KPI commentary | Explain movements and suggest questions | Analyst checks figures | Corrections needed |
| Risk spotting | Flag overdue dependencies | Manager decides escalation | Late milestones |

## Choosing where to start
```mermaid
flowchart LR
  V[Value and volume] --> R[Risk if wrong] --> D[Data available and permitted] --> P[Small pilot] --> M{Measure met?}
  M -->|Yes| S[Scale with owner]
  M -->|No| X[Change or stop]
```
