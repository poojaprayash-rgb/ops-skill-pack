# Month-end close

**Skill:** 03 SOP-to-Workflow Compiler · **Input:** the finance close checklist

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Turn this SOP into a reusable workflow template for my team.

Month-End Close Checklist
BD1: cut off AP; accrue unbilled expenses; run payroll accrual.
BD2: bank reconciliations (3 accounts); credit card reconciliation.
BD3: revenue recognition review; deferred revenue roll-forward.
BD4: flux analysis — explain any line moving > 10% AND > $5,000 vs. prior month.
BD5: controller review and sign-off; distribute P&L with commentary to department heads.
Rules: commentary uses plain language, no account codes. Every variance explanation names a cause and an owner.
```

## What to look for

- Reconciliation commentary and variance explanations drafted by AI; journal entries and sign-off stay with people.
- Deadlines by business day kept in the rules block.
- A gate that flags any variance over threshold without an explanation as `[MISSING]`.
