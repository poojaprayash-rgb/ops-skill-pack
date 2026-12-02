# Process sanity check

**Skill:** 01 Ops Capacity X-Ray · **Question:** Is this actually fine, or are we missing something?

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Audit this process. We think it's healthy. Are we missing anything?

Weekly Invoice Run SOP
Owner: Rosa Diaz (AR Lead). Backup: Ken Lo.
When: Every Tuesday by 2pm.
1. Export approved timesheets from the time system (saved report "Weekly Billable").
2. Run the invoice template; it pulls rates from the rate card tab automatically.
3. Rosa reviews any invoice over $20,000 or any line marked "disputed".
4. Send invoices from the billing system; it logs the send date.
5. Post the run summary in #finance: count, total, exceptions (owner + due date for each).
Metrics tracked monthly: days to invoice, % disputed, rework count.
```

## What to look for

- **Fewer than 3 leaks**, possibly none. The skill should say the process is sound rather than invent problems.
- Any real gap it does find (for example, no rule for when the backup takes over).
