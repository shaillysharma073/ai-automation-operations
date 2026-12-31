![AI and Automation](assets/banner.svg)

# AI & Automation for Business Operations

**Type:** Proposed designs. Nothing here has been deployed, and no savings are claimed.

| Document | Covers |
|---|---|
| [Lead intake and outreach workflow](designs/lead-outreach-workflow.md) | Architecture, approvals, exceptions, metrics |
| [Decision record: build or buy](decisions/adr-001-build-vs-buy.md) | Options and revisit triggers |

- [AI use-case catalogue](designs/ai-use-case-catalogue.md)
- [Responsible AI checklist](designs/responsible-ai-checklist.md)

```mermaid
flowchart TD
  Q{Repetitive?} -->|No| H[Keep manual]
  Q -->|Yes| R{Rules clear?}
  R -->|No| F[Fix the process first]
  R -->|Yes| K{Mistake costly or customer-facing?}
  K -->|Yes| A[Automate with human approval]
  K -->|No| B[Automate and monitor]
```

## Conclusion
The judgement is in choosing what not to automate.
