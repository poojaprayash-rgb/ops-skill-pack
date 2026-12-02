# Client onboarding

**Skill:** 03 SOP-to-Workflow Compiler · **Input:** your kickoff-to-go-live SOP

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Turn this SOP into a reusable workflow template for my team.

Client Kickoff-to-Go-Live SOP
1. Within 24 hrs of signed contract, send welcome email (brand tone, no pricing details).
2. Create project in Asana from the "Kickoff" template.
3. Draft kickoff agenda: goals, scope, timeline, RACI, open questions.
4. Account lead reviews agenda before sending.
5. Send calendar invite with agenda attached.
6. After kickoff, send recap with decisions and action items (owner + date) within 4 hrs.
7. Weekly status email to client every Friday until go-live: done / next / needs from you.
8. Go-live checklist signed by implementation lead before announcing go-live to client.
```

## What to look for

- Drafting steps (welcome email, agenda, recap) on the AI side; approvals and client sends on the human side.
- The "no pricing" rule and both deadlines kept in the Static Context Block.
- A daily prompt with a blank for the task type, the client and the raw notes.
