# 03 · SOP-to-Workflow Compiler

**Turns a long manual SOP into a reusable AI workflow your junior staff can run the same way every time, without pasting the SOP into every chat.**

[⬇ Download `03-sop-to-workflow-compiler.zip`](../03-sop-to-workflow-compiler.zip) · [View the skill instructions (`SKILL.md`)](SKILL.md) · [7 test examples](../../examples/03-sop-to-workflow-compiler/) · [Back to the pack](../../README.md)

---

## The problem it solves

Most teams use AI on a process like this: open a new chat, paste the 10-page SOP, paste today's client notes, ask for the deliverable, then fix what it got wrong. Every day. That burns tokens, buries the rules the model most needs, and gives different results for different people.

This skill splits the SOP into **the part that never changes** (save it once) and **the part that changes every day** (a short fill-in-the-blank prompt).

## What you get

Paste an SOP, checklist, or playbook and the skill returns four components:

### 1. Automation Split
Every step of your SOP sorted into two lists:
- **AI handles it:** drafting, structuring, formatting, first-pass QA.
- **A human signs off:** judgment calls, approvals, and anything sent outside the company.

You can see at a glance where AI helps and where a person has to stay in the loop.

### 2. Static Context Block
All the permanent content of your SOP (rules, formatting standards, compliance constraints, definitions), compressed into one block. **Save it once** in a Claude Project, a ChatGPT Project, or a Copilot Agent's instructions. Nobody pastes the full SOP again.

### 3. 1-Click Daily Execution Prompt
A short template with blanks. The employee pastes only today's raw input (client notes, ticket details, data) and gets the finished deliverable.

### 4. Built-In 3-Line Evaluation Gate
Three checks added to the end of the workflow, so every run checks itself:

| Check | What it enforces |
| :--- | :--- |
| **Grounding** | Every fact and number comes from the input; gaps are tagged `[MISSING]`. |
| **SOP Compliance** | No mandatory step from the Static Context Block was skipped. |
| **Zero-Fluff** | Only the deliverable is returned, with no chatty preamble. |

## When to use it

| Use it when you want to… | Don't use it for… |
| :--- | :--- |
| Standardize a process several people run differently | Measuring how much time the process wastes → use [01 Capacity X-Ray](../01-ops-capacity-xray/README.md) |
| Onboard a new hire onto a recurring deliverable | Summarizing this week's updates → use [02 Executive Rollup](../02-ops-executive-rollup/README.md) |
| Turn a checklist into something AI can run reliably | |
| Cut down on "please re-read the SOP" review comments | |

It triggers when you paste an SOP, playbook, or step-by-step process and ask to **automate or standardize** it.

## Example

> The input below is invented for illustration. The output is shortened to show its shape, not copied from a real run.

**Input**

```text
Standardize this for my team.

Client Kickoff SOP
1. Within 24 hrs of signed contract, send welcome email (use brand tone, no
   pricing details).
2. Create project in Asana from the kickoff template.
3. Draft kickoff agenda: goals, scope, timeline, RACI, open questions.
4. Account lead reviews agenda before sending.
5. Send calendar invite with agenda attached.
6. After the call, send recap with decisions and action items within 4 hrs.
```

**Output (abridged)**

> **1 · Automation Split**
> - *AI handles it:* draft welcome email (1), draft kickoff agenda (3), draft post-call recap (6).
> - *Human sign-off:* account lead approves agenda (4); a human sends all client-facing emails and invites (1, 5, 6); Asana setup stays manual (2).
>
> **2 · Static Context Block** *(save once)*
> ```text
> ROLE: Client kickoff coordinator.
> TONE: Brand voice; never mention pricing.
> AGENDA SCHEMA: Goals | Scope | Timeline | RACI | Open Questions.
> RECAP SCHEMA: Decisions | Action Items (owner + date).
> DEADLINES: Welcome within 24 hrs of signing; recap within 4 hrs of call.
> ```
>
> **3 · Daily Execution Prompt**
> ```text
> Task: [welcome email | kickoff agenda | post-call recap]
> Client: [name]
> Raw input: [paste contract summary / call notes here]
> ```
>
> **4 · Evaluation Gate:** Grounding · SOP Compliance (all five agenda fields present, no pricing) · Zero-Fluff.

## How to roll it out

1. Run the skill on one SOP. Start with the one that generates the most review comments.
2. Paste the **Static Context Block** into a shared Claude Project, ChatGPT Project, or Copilot Agent (see [Copilot & ChatGPT setup](../../docs/COPILOT-AND-GPT-SETUP.md)).
3. Share the **Daily Execution Prompt** with the team, pinned in the project or your wiki.
4. For the first two weeks, compare a few outputs against the SOP yourself. Tighten the Static Context Block wherever the gate misses something.
5. When the SOP changes, update the Static Context Block in one place, not in everyone's chat history.

## Limits

- The output is only as complete as the SOP. If a rule lives in someone's head and not in the document, the skill can't extract it.
- It designs the workflow; it doesn't connect to Asana, your CRM, or email. Sending and system updates stay with a person.
- Review the **human sign-off** list yourself. You know your compliance and client-risk boundaries better than any model.
