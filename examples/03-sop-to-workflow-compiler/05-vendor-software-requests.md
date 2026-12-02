# Vendor or software requests

**Skill:** 03 SOP-to-Workflow Compiler · **Input:** the request form and approval steps

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Turn this SOP into a reusable workflow template for my team.

Software Request Process
Requester submits form: tool name, purpose, # of users, annual cost, data it will access, replaces anything?
Ops checks: do we already own a tool that does this? (see license list)
Approvals: < $1,000/yr -> dept head. $1,000–$10,000 -> dept head + finance. > $10,000 -> + CFO.
Any tool accessing customer data -> IT security review (5 business days).
Ops sends decision to requester with reason, logs it in the software register.
```

## What to look for

- Intake questions turned into a fill-in template, so nothing goes back and forth.
- The approval thresholds kept exactly as written in the rules block.
- The "check existing licenses first" step on the AI side (drafting the check) but confirmed by a human.
