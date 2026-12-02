# 01 · Ops Capacity X-Ray

**An operational audit that shows where your team's hours are going, what that costs, and what a structured AI workflow would change. Built on your own documents.**

[⬇ Download `01-ops-capacity-xray.zip`](../01-ops-capacity-xray.zip) · [View the skill instructions (`SKILL.md`)](SKILL.md) · [9 test examples](../../examples/01-ops-capacity-xray/) · [Back to the pack](../../README.md)

---

## What it does

You paste a real operations document. The skill reads it like a peer COO reviewing a P&L, not like an assistant writing a summary. It returns:

1. **Up to 3 operational leaks.** Each one is backed by a direct quote from your text: missing owners and deadlines, work rebuilt from scratch every week, and drafts that senior people end up rewriting.
2. **A cost estimate for each leak**, in weekly hours and annual dollars. Every number shows its math, and every input you didn't provide is tagged `[ASSUMED]`.
3. **A live rebuild** of the messiest section of your document, shown next to the original.
4. **A 3-bullet blind-spot check:** what most teams do, the specific piece missing from *this* workflow, and one change you can make tomorrow morning.

## When to use it

| Use it when you want to… | Don't use it for… |
| :--- | :--- |
| Make the case for (or against) a new coordinator hire | Writing the weekly status brief → use [02 Executive Rollup](../02-ops-executive-rollup/README.md) |
| Find out why a process keeps needing follow-up meetings | Turning an SOP into a reusable template → use [03 SOP Compiler](../03-sop-to-workflow-compiler/README.md) |
| Put a dollar figure on rework before a budget conversation | Auditing AI tool subscriptions → use [04 Seat & Spend Auditor](../04-ai-seat-and-spend-auditor/README.md) |
| Check whether a team is ready to standardize on AI workflows | |

The skill is set up to trigger only when you ask for an **audit, X-ray, or diagnosis** of capacity, waste, or bottlenecks, or when you paste an operations job posting to assess. If you just paste notes, Claude won't run an audit uninvited.

## What to paste

Any of these work. Real and messy beats cleaned up.

- An open **Operations Coordinator / Ops Manager job posting.** The responsibilities list is often a map of the work nobody has systematized.
- An internal **SOP** or process checklist.
- A **Slack or meeting dump** from a recurring process (e.g., month-end close, client onboarding).
- A **weekly department update** or a client deliverable that went through several rounds of edits.

**Get better numbers by including:** team size, blended hourly cost, and how often the work happens. For example:

> *"Audit this. 6 people touch this process, blended cost is about $70/hr, and it runs every week."*

Without those, the skill uses the defaults below and labels them.

## How the numbers work

The skill never presents a guess as a benchmark or industry statistic. It uses your numbers first. Anything you didn't provide falls back to a default, and the default is tagged `[ASSUMED]` in the output:

| Input | Default when missing |
| :--- | :--- |
| Blended hourly cost | $55/hr `[ASSUMED]` |
| People affected | The smallest number your text supports; if none, 10 `[ASSUMED]` |
| Time lost per occurrence | A conservative range, e.g., 15 to 30 min per missing handoff `[ASSUMED]` |
| Working weeks per year | 48 |

Every figure shows its calculation (`occurrences/week × minutes × people × rate × 48 weeks`) and is given as a range, not a falsely precise single number. To recalculate, reply with your real numbers.

## Example

> The input below is invented for illustration. The output is shortened to show its shape, not copied from a real run.

**Input**

```text
Audit this job posting for us.

Operations Coordinator — Responsibilities
- Chase department heads for weekly status updates every Thursday
- Compile the Friday leadership report from Slack, email and the project tracker
- Format the report to match the VP's preferred layout
- Track action items from the Monday leadership meeting
- Support ad-hoc requests from the leadership team
```

**Output (abridged)**

> **Part 1 · Operational Friction Audit**
>
> 1. **Missing Ownership Tax:** *"Chase department heads for weekly status updates every Thursday."* A role whose job includes chasing updates means updates have no fixed owner, format, or deadline.
> 2. **Blank-Page Bottleneck:** *"Compile the Friday leadership report from Slack, email and the project tracker."* The report is rebuilt from three sources every week instead of being filled into a locked schema.
> 3. **Rework Trap:** *"Format the report to match the VP's preferred layout."* The layout lives in one person's head, so drafts get bounced back.
>
> **Part 2 · Capacity & Payroll Leakage Estimate**
>
> Inputs used: hourly cost $55 `[ASSUMED]`; frequencies `[ASSUMED]`; 1 coordinator + 1 VP (from posting).
>
> | Bottleneck | Hours/wk | Annual drain | Calculation |
> | :--- | :--- | :--- | :--- |
> | Chasing status updates | 2 to 4 | $5,280 to $10,560 | 8 follow-ups/wk `[ASSUMED]` × 15 to 30 min × $55 × 48 |
> | Rebuilding the Friday report | 2 to 3 | $5,280 to $7,920 | 1 report/wk × 120 to 180 min `[ASSUMED]` × $55 × 48 |
> | VP reformatting drafts | 0.75 to 1.5 | $1,980 to $3,960 | 1 round/wk × 45 to 90 min `[ASSUMED]` × $55 × 48 |
>
> *These are directional estimates built on the assumptions tagged above. Reply with your real team size, hourly cost, and frequency and I'll recalculate.*
>
> **Part 3 · Live Proof:** shows the "compile the Friday report" task rebuilt as a fixed template (Wins / Blockers / Next Action + Owner + Date) with `[MISSING DATA]` tags, next to the original responsibility.
>
> **Part 4 · Blind Spot:** missing piece: *Deterministic Output Schema*. Tomorrow: send department heads a 4-field update form (metric, blocker, next action, owner + date) due Thursday 3 pm.

## Customizing it

Open `SKILL.md` and edit the **Use the User's Numbers First** block:

- Change the default **hourly cost** to your company's blended rate.
- Change the default **team size** to your typical department size.
- Change **48 working weeks** if your org uses a different figure.

Then re-zip the folder (see [Re-packaging after edits](../../README.md#re-packaging-after-edits)) and upload it again.

## Limits

- The estimates are directional. Treat them as a starting point for a conversation, not a finance-grade model.
- It can only find leaks your text gives evidence for. A clean-looking SOP may return fewer than 3, which is by design.
- It doesn't see your systems. Everything is based on what you paste.
