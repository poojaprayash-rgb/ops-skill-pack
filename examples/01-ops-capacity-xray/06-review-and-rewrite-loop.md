# Review-and-rewrite loop

**Skill:** 01 Ops Capacity X-Ray · **Question:** How many senior hours go into fixing drafts?

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Audit this draft-and-review cycle. Junior analysts write about 6 of these client summaries a week.
Manager cost is about $95/hr, analysts about $45/hr.

Draft (written by analyst with ChatGPT):
"Q3 was a great quarter for Acme Corp with significant improvements across the board.
Engagement grew substantially and the team is excited about the momentum going into Q4.
We recommend continuing the current strategy."

Manager comments:
- "Significant improvements": which? Give numbers.
- "Engagement grew substantially": from what to what? Source?
- We never say "excited" to this client.
- Recommendation is generic. What specifically should they do?
- Please use the summary template (Results / Risks / Recommendations), not prose.
(Manager notes this is the third round on this draft.)
```

## What to look for

- Every manager comment mapped to a missing rule: no metrics, no source, wrong tone, no template.
- Cost of review rounds at the manager's rate, not the analyst's.
- The draft rebuilt into Results / Risks / Recommendations with `[MISSING DATA]` where numbers should go.
