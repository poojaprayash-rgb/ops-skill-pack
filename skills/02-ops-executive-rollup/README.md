# 02 · Ops Executive Rollup

**Turns a messy pile of weekly updates into a COO-ready brief you can read in 60 seconds, with every gap flagged instead of papered over.**

[⬇ Download `02-ops-executive-rollup.zip`](../02-ops-executive-rollup.zip) · [View the skill instructions (`SKILL.md`)](SKILL.md) · [6 test examples](../../examples/02-ops-executive-rollup/) · [Back to the pack](../../README.md)

---

## What it does

You paste the raw material from the week: Slack threads, meeting notes, email updates, CRM notes, transcripts. You get back a brief with three sections:

1. **Executive Pulse (3 bullets):** overall health (Green / Yellow / Red) with a one-line reason, the top win, and the #1 margin or delivery risk.
2. **Department & Workstream Breakdown:** for each team or project, a one-sentence status plus *Verified Metric*, *Blocker*, and *Next Action & Owner*.
3. **Hidden Risks & Unasked Questions:** 2 to 3 patterns nobody flagged as urgent, each with the exact question to ask at Monday's leadership sync.

Before it shows you anything, the skill runs a **3-Line Evaluation Gate** on its own draft:

| Gate | Checks that… |
| :--- | :--- |
| **Grounding** | Every date, metric, and owner matches your source text. Anything unsupported is tagged `[MISSING]`. |
| **Brevity** | The brief is under 350 words. |
| **Action** | Every blocker has a next step, not just an observation. |

## The most important rule: nothing is invented

General-purpose AI tends to "help" by filling gaps: a plausible owner, a reasonable-sounding date, a rounded metric. In a leadership brief, those guesses become commitments nobody made.

This skill does the opposite. If an update says *"onboarding is going well"* with no number, you get:

> *Verified Metric / Deliverable:* `[MISSING: No KPI cited]`

If a next step has no named owner or due date, it's tagged `[MISSING: Owner]` or `[MISSING: Date]`. The tags are the point: they show you exactly which teams need a better update format.

## Your brief, not ours

The brief is meant to be forwarded under your name. It contains no footer, no GrowthScript branding, and no commentary about how it was made. If you'd like a one-line note counting the gaps, ask for a **"hygiene note"** and it will add one.

## When to use it

| Use it when you want to… | Don't use it for… |
| :--- | :--- |
| Prepare a Friday or Monday leadership brief | Estimating hours or payroll lost → use [01 Capacity X-Ray](../01-ops-capacity-xray/README.md) |
| Summarize a long meeting transcript into decisions and owners | Turning a process doc into a template → use [03 SOP Compiler](../03-sop-to-workflow-compiler/README.md) |
| Roll up several department updates into one view | |
| Spot stalled work hiding behind vague status updates | |

It triggers when you paste updates, notes, or transcripts and ask for a **summary, rollup, or leadership brief**.

## Example

> The input below is invented for illustration. The output is shortened to show its shape, not copied from a real run.

**Input**

```text
Roll these up for my Monday sync.

#cs-team: Onboarding going well, 4 new accounts live this week. Acme still
waiting on SSO from their IT.
#finance (Dana): Month-end close done Wed. AP backlog down to 12 invoices.
#delivery: Website project slipping, design feedback late again. Will catch up.
#sales-ops: CRM cleanup in progress.
```

**Output (abridged)**

> **Executive Pulse**
> - **Health:** Yellow. Finance and CS delivered; Delivery is slipping with no recovery date.
> - **Top Win:** Month-end close completed Wednesday (Finance, Dana).
> - **#1 Risk:** Website project slip, with a repeat cause ("design feedback late again") and no catch-up date.
>
> **Department & Workstream Breakdown**
> - **Customer Success:** 4 new accounts went live this week.
>   - *Verified Metric:* 4 accounts live
>   - *Blocker:* Acme waiting on SSO from their IT
>   - *Next Action & Owner:* Escalate Acme SSO `[MISSING: Owner]` `[MISSING: Date]`
> - **Delivery:** Website project behind schedule.
>   - *Verified Metric:* `[MISSING: No KPI cited]`
>   - *Blocker:* Late design feedback (recurring)
>   - *Next Action & Owner:* Set a feedback deadline `[MISSING: Owner]` `[MISSING: Date]`
> - **Sales Ops:** CRM cleanup in progress.
>   - *Verified Metric:* `[MISSING: No KPI cited]` …
>
> **Hidden Risks & Unasked Questions**
> - *"Design feedback late **again**"* points to a recurring handoff failure. Ask: **"Who owns design feedback on the website project, and what's the turnaround SLA?"**

## Tips for better briefs

- **Paste everything, unedited.** The skill is built to handle noise. Cleaning it up first hides the gaps it's designed to find.
- **Label sources** (channel names, team names, or who said it) so the breakdown groups correctly.
- **Run it on the same day each week.** The `[MISSING]` count becomes a simple weekly measure of how good your team's updates are.
- **Close the loop:** if the same team gets `[MISSING]` tags every week, give them a 4-field update template (metric, blocker, next action, owner + date).

## Limits

- It only knows what you paste. It won't pull from Slack, your CRM, or your tracker on its own.
- The health rating (Green / Yellow / Red) is a judgment based on the notes, not a calculated score.
- Very long inputs (many weeks of transcripts) are better split into one run per week.
