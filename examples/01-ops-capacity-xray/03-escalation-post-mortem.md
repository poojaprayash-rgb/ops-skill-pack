# Escalation post-mortem

**Skill:** 01 Ops Capacity X-Ray · **Question:** What did that cost, and why did it happen?

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Audit this escalation. What did it cost us and what's the root cause?

#client-harbor-dental (Slack, Tue–Thu)
Maya (AM): Harbor Dental says their October report never arrived. Who sent it last month?
Tom (Analyst): I thought Priya had it this month
Priya (Analyst): I was told to stop sending them after the scope change??
Maya: Nobody told the client that. They're upset. Can someone pull it together today
Tom: Data export is broken, need Raj
Raj (Data): Fixed the export, took 2 hrs. Which template are we using now, old or new?
Maya: No idea, check with Dana
Dana (Director): New one. Why is this still a manual process
Tom: Report sent Thu 4pm. Took me about 5 hrs incl. rework after Dana's review
Dana: Let's do a call tomorrow with everyone to make sure this doesn't happen again
```

## What to look for

- Quoted evidence of **no owner** ("I thought Priya had it") and **no single template** ("old or new?").
- Hours lost counted from the thread where stated (Raj 2 hrs, Tom about 5 hrs), with everything else tagged `[ASSUMED]`.
- The follow-up call itself counted as part of the cost.
