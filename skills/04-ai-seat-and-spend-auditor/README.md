# 04 · AI Seat & Spend Auditor

**Find the AI subscriptions you're paying for twice, the seats nobody uses, and a 30-day plan to consolidate without upsetting your power users.**

[⬇ Download `04-ai-seat-and-spend-auditor.zip`](../04-ai-seat-and-spend-auditor.zip) · [View the skill instructions (`SKILL.md`)](SKILL.md) · [5 test examples](../../examples/04-ai-seat-and-spend-auditor/) · [Back to the pack](../../README.md)

---

## What it does

You paste a list of the AI tools your company pays for. It can be rough. The skill returns:

### 1. Stack Overlap & Redundancy Matrix
Every tool sorted into its functional layer:

- **General Reasoning / Writing** (e.g., ChatGPT, Claude, Copilot)
- **Meeting Transcription** (e.g., note-takers and call recorders)
- **Coding / Engineering**
- **Specialized Marketing / Sales Wrappers** (tools built on top of a general model)

Tools that do the same job are flagged as duplicates.

### 2. Shelfware & Waste Estimate Table
One row per tool: seats, monthly spend, the overlap or low-usage risk, and a recommendation (**Keep / Cut / Consolidate**) with estimated monthly savings.

### 3. 30-Day Consolidation & Adoption Roadmap
A 3-step plan:
1. Cancel redundant licenses without disrupting the people who actually depend on them.
2. Standardize on one primary enterprise AI workspace.
3. Move the savings into department-specific workflow templates.

### 4. Hygiene Diagnostic Note
A short reminder: cutting unused seats stops the immediate cash leak, but the productivity gains come from replacing blank chat boxes with standard team templates.

## When to use it

| Use it when you want to… | Don't use it for… |
| :--- | :--- |
| Prepare for a renewal or budget review | Measuring time lost in a process → use [01 Capacity X-Ray](../01-ops-capacity-xray/README.md) |
| Answer "why are we paying for three AI tools?" | Designing the templates that replace them → use [03 SOP Compiler](../03-sop-to-workflow-compiler/README.md) |
| Plan a consolidation onto one platform | |

It triggers when a COO, CFO, or Ops leader shares their **AI tools, software spend, or license counts**.

## What to paste

A simple list is enough. The more columns you include, the sharper the recommendations:

```text
Tool | Seats | Monthly spend | Who uses it | Active users (if known)
```

**Include actual spend from your invoices.** The savings estimates are only as accurate as the numbers you give it. Don't rely on the model to know vendor list prices, which change often and vary by contract.

If you have usage data (active users in the last 30 days from each tool's admin console), include it. That's the single best signal for shelfware.

## Example

> The input below is invented for illustration, including the prices. The output is shortened to show its shape, not copied from a real run.

**Input**

```text
Audit our AI spend.

ChatGPT Team: 40 seats, $1,200/mo, marketing + sales
Microsoft 365 Copilot: 60 seats, $1,800/mo, company-wide pilot, ~15 active
Otter.ai: 25 seats, $500/mo, CS team
Fireflies: 15 seats, $300/mo, sales
Jasper: 10 seats, $600/mo, marketing
```

**Output (abridged)**

> **Overlap Matrix**
> - *General Reasoning / Writing:* ChatGPT Team, Microsoft 365 Copilot, **duplicate**.
> - *Meeting Transcription:* Otter.ai, Fireflies, **duplicate**.
> - *Marketing Wrapper:* Jasper, which overlaps with ChatGPT Team for marketing copy.
>
> **Waste Estimate**
>
> | Tool | Seats | Spend | Risk | Action |
> | :--- | :--- | :--- | :--- | :--- |
> | Microsoft 365 Copilot | 60 | $1,800/mo | ~15 of 60 active | Consolidate: right-size to active users, ~$1,350/mo saved |
> | Fireflies | 15 | $300/mo | Duplicates Otter | Cut: move sales to Otter, ~$300/mo saved* |
> | Jasper | 10 | $600/mo | Overlaps ChatGPT Team | Cut: ~$600/mo saved |
>
> *\*Net savings depend on whether Otter needs extra seats to absorb sales.*
>
> **30-Day Roadmap:** week 1, confirm active-user counts with admins; weeks 2–3, migrate the few power users and templates off cut tools; week 4, cancel before the renewal date and fund 3 workflow templates for marketing and sales.

## Before you cancel anything

- **Check contract terms.** Annual commitments, minimum seat counts, and renewal dates decide what you can actually cut this month.
- **Talk to power users first.** A tool with 5 heavy users may be worth keeping for that team.
- **Check data retention.** Meeting transcription tools often hold recordings you may need to export before cancelling.

## Limits

- Savings are estimates based on the spend you paste. It doesn't see invoices, contracts, or admin consoles.
- Recommendations treat tools by function. A tool may have a security, compliance, or integration reason to stay that only you know.
- This skill doesn't use the `[ASSUMED]` tagging from skills 01–02. If you leave out spend or usage, ask it to list the assumptions it made.
