# Annual budget planning

**Skill:** 04 AI Seat & Spend Auditor · **Input:** every AI line item from last year

> Invented sample data for testing. Every name, company, price and number here is fictional and is not a vendor list price.

## Paste this into Claude

```text
Audit our AI stack for next year's budget. Here's every tool, seat count, monthly cost and active users (last 30 days).

ChatGPT Team: 40 seats, $1,200/mo, marketing + sales, 31 active
Microsoft 365 Copilot: 60 seats, $1,800/mo, company-wide pilot, 18 active
Claude Team: 12 seats, $360/mo, product + engineering, 12 active
Otter.ai: 25 seats, $500/mo, customer success, 9 active
Fireflies: 15 seats, $300/mo, sales, 14 active
Jasper: 10 seats, $600/mo, marketing, 2 active
GitHub Copilot: 20 seats, $400/mo, engineering, 19 active
```

## What to look for

- Duplicates flagged in General Reasoning (3 tools) and Meeting Transcription (2 tools).
- Copilot right-sized to its 18 active users rather than cut outright.
- Savings calculated from the spend you gave, not from list prices.
