# Support escalations

**Skill:** 03 SOP-to-Workflow Compiler · **Input:** the escalation runbook

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Turn this SOP into a reusable workflow template for my team.

Support Escalation Runbook
Severity: S1 = outage for all users; S2 = major feature down for some; S3 = workaround exists.
Response: S1 page on-call immediately, customer update every 30 min; S2 within 2 hrs, updates every 4 hrs; S3 next business day.
Customer updates: what we know, what we're doing, next update time. Never promise a fix time unless engineering confirms.
Internal summary posted in #incidents: severity, customers affected, owner, timeline.
After S1/S2: post-mortem within 5 business days.
```

## What to look for

- Severity definitions and response times kept word for word in the Static Context Block.
- Drafting the customer update and internal summary on the AI side; declaring severity and paging on the human side.
- Grounding check: no promised fix time unless engineering gave one.
