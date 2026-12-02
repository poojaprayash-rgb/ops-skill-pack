# Meeting cost audit

**Skill:** 01 Ops Capacity X-Ray · **Question:** Why does this meeting run long and still leave owners blank?

> Invented sample data for testing. Every name, company and number here is fictional.

## Paste this into Claude

```text
Audit this recurring meeting. 9 people attend weekly, it's booked for 60 min, blended cost $75/hr.

Weekly Ops Sync — transcript excerpt (ran 82 min)
Lee: Let's go around. Sam, warehouse?
Sam: Mostly fine, some late pickups, I'll look into it.
Lee: Okay. Jo, customer service?
Jo: Ticket volume is up. I don't have the number in front of me.
Lee: Can someone pull that? ... Okay, let's come back to it.
(15 min discussion of a carrier contract, 3 of 9 attendees involved)
Lee: Do we have a decision on the carrier?
Ana: Let's take it offline.
Lee: Great. Same time next week. Action items in the doc.
(Action items doc: "Look into late pickups", "Get ticket number", "Carrier follow-up")
```

## What to look for

- Cost of the 22-minute overrun and of the 15-minute side discussion that kept 6 people idle, using your numbers.
- All three action items flagged `[MISSING: Owner]` and `[MISSING: Date]`.
- A rebuilt meeting format, for example a pre-filled async update plus a 25-minute decisions-only sync.
