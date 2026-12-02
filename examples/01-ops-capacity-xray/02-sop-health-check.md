# SOP health check

**Skill:** 01 Ops Capacity X-Ray · **Question:** Where does this process leak time?

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Audit this SOP for time leaks.

Purchase Order SOP (last updated 2023)
1. Requester emails the ops inbox with what they need.
2. Ops replies asking for the missing details (vendor, amount, cost center).
3. Ops creates the PO in the finance system.
4. Ops emails the department head for approval.
5. If over $5,000, ops also emails the CFO.
6. Once approved, ops emails the vendor the PO.
7. Ops updates the PO spreadsheet so finance can reconcile.
Note: approvals are sometimes given verbally in meetings. Ops should confirm by email.
```

## What to look for

- Step 2 flagged as a back-and-forth caused by having no intake form.
- Step 7 flagged as duplicate data entry.
- The "verbal approvals" note flagged as an ownership and audit-trail gap.
- Team size and hourly cost tagged `[ASSUMED]`, because the input doesn't give them.
