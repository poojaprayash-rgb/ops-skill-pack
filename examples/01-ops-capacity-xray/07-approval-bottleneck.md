# Approval bottleneck

**Skill:** 01 Ops Capacity X-Ray · **Question:** Why does a small purchase take 4 weeks?

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Audit this approval thread. Why did a $900 software purchase take 4 weeks?

Mar 3  Kim (Marketing): Requesting Figma Pro for 2 designers, $900/yr. Can we approve?
Mar 5  Ops: Please fill out the software request form.
Mar 7  Kim: Form attached.
Mar 10 Ops: Forwarded to IT for security review.
Mar 14 IT: Is this replacing anything? We may already have a design tool.
Mar 18 Kim: Not sure, who would know?
Mar 21 Ops: Checking with Finance on existing licenses.
Mar 25 Finance: We have 3 unused Figma seats on the enterprise plan.
Mar 28 IT: Then no purchase needed. Assigning seats.
Mar 31 Kim: Thanks. Designers have been using free accounts meanwhile.
```

## What to look for

- 28 days end to end, with each handoff gap called out.
- The real issue: **nobody could see existing licenses**. A good place to bring in skill 04.
- The risk the thread mentions in passing: designers on free accounts in the meantime.
