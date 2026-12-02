# GrowthScript Ops Skill Pack (`v1.1`)
**Production-grade AI Skills for COOs, VPs of Operations, and Chiefs of Staff at 40 to 500 person companies.**

A pattern we see again and again in mid-market teams: they buy Microsoft Copilot, ChatGPT Team, or Claude licenses, then end up with low weekly usage, overlapping subscriptions, and managers rewriting generic AI drafts every week.

**The problem isn't the AI model. It's the lack of operational architecture.**

This open-source Skill Pack replaces blank-chat prompting with **Context Compression**, **Shared Team Memory**, and **3-Line Evaluation Gates**, so your operations team gets stakeholder-ready outputs on the first try without burning tokens or hiring extra coordinator headcount.

---

## Contents

- [What's inside the pack](#whats-inside-the-pack)
- [Which skill should I use?](#which-skill-should-i-use)
- [Test examples](#test-examples)
- [What is a Skill?](#what-is-a-skill)
- [Installation](#installation)
- [How the skills work together](#how-the-skills-work-together)
- [The tags you'll see in outputs](#the-tags-youll-see-in-outputs)
- [The architecture behind these skills](#the-architecture-behind-these-skills)
- [Customizing a skill](#customizing-a-skill)
- [FAQ](#faq)
- [About GrowthScript](#about-growthscript)

---

## What's inside the pack

Each skill has its own detailed guide covering what it does, what to paste, a worked example, tips, and limits. Click the skill name.

| Skill | What It Does | Best Input to Test First |
| :--- | :--- | :--- |
| **[`01-ops-capacity-xray`](skills/01-ops-capacity-xray/README.md)** | Runs a candid operational audit on your real workflows, estimating weekly rework hours and payroll leakage with every assumption shown, plus what basic prompting misses. | Paste an open **Operations Coordinator job posting** or a **messy internal SOP** and ask for an audit. |
| **[`02-ops-executive-rollup`](skills/02-ops-executive-rollup/README.md)** | Turns chaotic Friday Slack threads, meeting notes, and CRM updates into a 60-second **Wins / Blockers / Margin Risks** brief, flagging `[MISSING: KPI/Owner]` inline. | Paste last week's raw **department status updates**. |
| **[`03-sop-to-workflow-compiler`](skills/03-sop-to-workflow-compiler/README.md)** | Compresses bloated 10-page manual SOPs into lean, repeatable AI templates with built-in grounding checks so junior staff stop making handoff errors. | Paste any repetitive **onboarding or client delivery checklist**. |
| **[`04-ai-seat-and-spend-auditor`](skills/04-ai-seat-and-spend-auditor/README.md)** | Analyzes your current AI software invoices and seat counts to flag duplicate tools, shelfware waste, and consolidation savings. | Paste a bullet list of **every AI tool & seat count** your org pays for. |

---

## Which skill should I use?

| If you're asking… | Use |
| :--- | :--- |
| "Where is my team's time going, and what does it cost us?" | **01 Capacity X-Ray** |
| "Do we really need to hire another coordinator?" | **01 Capacity X-Ray** (paste the job posting) |
| "What actually happened this week, and what should I worry about?" | **02 Executive Rollup** |
| "Everyone runs this process differently. How do I standardize it?" | **03 SOP Compiler** |
| "How do I get AI to follow our SOP without pasting it every time?" | **03 SOP Compiler** |
| "Why are we paying for three AI tools that do the same thing?" | **04 Seat & Spend Auditor** |

Each skill's description says what it's *not* for, so Claude picks the right one even when several are installed.

---

## Test examples

The [`examples/`](examples/README.md) folder has a ready-to-paste test for **every use case**: 9 for the Capacity X-Ray, 6 for the Executive Rollup, 7 for the SOP Compiler, and 5 for the Seat & Spend Auditor. Each file has the prompt, the sample input, and what a good result should contain. All of the data is invented, so it's safe to paste anywhere.

---

## What is a Skill?

A Skill is a folder with a `SKILL.md` file: plain-language instructions plus a short description of when to use them. In Claude, installed skills sit in the background. When you paste something that matches a skill's description, Claude loads that skill and follows its instructions, with no prompt to copy and paste.

Because a skill is just Markdown, the same instructions also work as the system prompt for a **Copilot Agent**, a **ChatGPT Project**, or a **Custom GPT**.

Each folder in [`/skills`](skills) contains:

| File | Purpose |
| :--- | :--- |
| `SKILL.md` | The instructions the AI follows. This is the only file inside the `.zip`. |
| `README.md` | The human guide you're reading on GitHub. Not needed by the AI. |

---

## Installation

### Option A: Claude.ai (Pro, Max, Team, or Enterprise)

1. Download the `.zip` for the skill you want from [`/skills`](skills). On GitHub, click the file, then **Download raw file**.
2. In Claude, go to **Settings → Capabilities → Skills** and upload the `.zip`.
3. Make sure the skill is toggled on.
4. Start a new chat and paste your input. Claude picks the matching skill automatically.

> On Team and Enterprise plans, an admin may need to enable Skills for the organization first.

### Option B: Claude Code

Copy the skill folders into your personal skills directory:

```bash
git clone https://github.com/poojaprayash-rgb/ops-skill-pack.git
mkdir -p ~/.claude/skills
for d in ops-skill-pack/skills/*/; do cp -R "${d%/}" ~/.claude/skills/; done
```

To share them with everyone working in one repository, copy them into that repo's `.claude/skills/` folder instead.

### Option C: Microsoft Copilot or ChatGPT

Follow [`docs/COPILOT-AND-GPT-SETUP.md`](docs/COPILOT-AND-GPT-SETUP.md). It takes about 2 minutes per skill: copy the instructions from `SKILL.md` into an Agent or Project.

---

## How the skills work together

Each skill works on its own, but together they make a practical 4-week program for an ops leader:

| Week | Skill | Outcome |
| :--- | :--- | :--- |
| **1 · Diagnose** | 01 Capacity X-Ray | Pick your 3 most expensive bottlenecks, with the math to back them up. |
| **2 · Cut waste** | 04 Seat & Spend Auditor | Free up budget by consolidating duplicate AI tools. |
| **3 · Standardize** | 03 SOP Compiler | Turn the top bottleneck's SOP into a shared workflow template. |
| **4 · Run it weekly** | 02 Executive Rollup | Make the weekly brief a habit and track `[MISSING]` tags as a measure of update quality. |

---

## The tags you'll see in outputs

These skills never quietly fill gaps. They label them, so you can see what came from your data and what didn't.

| Tag | Meaning | What to do |
| :--- | :--- | :--- |
| `[MISSING: Metric]` / `[MISSING: Owner]` / `[MISSING: Date]` | Your input didn't contain this. The skill won't invent it. | Ask the team that owns it, or fix the update template so it's always included. |
| `[ASSUMED: ...]` | The skill needed a number you didn't provide, used a conservative default, and showed the math. | Reply with your real number and the skill will recalculate. |
| `[MISSING DATA]` | Used in the X-Ray's live rebuild to mark a gap in the original section. | Same as `[MISSING]`. |

---

## The architecture behind these skills

Every skill in this pack applies the four pillars of **[The GrowthScript Method](docs/THE-GROWTHSCRIPT-METHOD.md)**:

1. **Context Compression:** Separating static rules and schemas from daily inputs so teams stop pasting 40-page documents into blank chats.
2. **Zero-Hallucination Grounding:** Locking outputs strictly to source facts, tagging gaps inline as `[MISSING]` and estimates as `[ASSUMED]`.
3. **3-Line Evaluation Gates:** Forcing the model to self-audit for accuracy, brevity, and executive readiness before outputting a single word.
4. **No Custom Agent Fragility:** Built to run natively inside the enterprise workspaces your managers already own and can maintain themselves.

Outputs are yours: no Skill adds GrowthScript branding or promotional text to the briefs, audits, or templates it produces.

---

## Customizing a skill

Every skill is plain Markdown, so edit it like any document:

- **01 Capacity X-Ray:** change the default hourly cost ($55), team size, or working weeks to match your company.
- **02 Executive Rollup:** rename the brief sections to match your leadership meeting, or change the 350-word limit.
- **03 SOP Compiler:** add your company's compliance rules to the Evaluation Gate.
- **04 Seat & Spend Auditor:** add functional layers your stack uses (e.g., design, support).

Keep the `name:` and `description:` lines at the top of `SKILL.md`. The description is how Claude decides when to use the skill.

### Re-packaging after edits

Claude expects the zip to contain the skill folder with `SKILL.md` inside it. From the `skills/` directory:

```bash
cd skills
zip -r 01-ops-capacity-xray.zip 01-ops-capacity-xray/SKILL.md
```

Then upload the new `.zip` in Claude, replacing the old version.

---

## FAQ

**Does my data leave my workspace?**
The skills are instructions only. They contain no code, make no network calls, and send nothing anywhere. Your data goes wherever your AI tool normally sends it (Claude, Copilot, or ChatGPT), under your existing plan's data terms.

**Do I need all four?**
No. Install only the ones you need. Most teams start with **02 Executive Rollup**, because it pays off in the first week.

**Will the outputs say "GrowthScript" on them?**
No. Briefs, audits, and templates are clean and ready to forward as your own.

**How accurate are the dollar estimates?**
They're directional. The Capacity X-Ray shows every calculation and tags every assumption, so you can check and replace them. The Seat & Spend Auditor is only as accurate as the spend figures you give it.

**Claude didn't use the skill. Why?**
Check the skill is toggled on under **Settings → Capabilities → Skills**, and start a new chat. Skills trigger on intent. For example, the X-Ray runs when you ask for an *audit* or *diagnosis*, not when you just paste notes. You can also name it directly: *"Use the ops-capacity-xray skill on this."*

**Can I use these commercially or modify them?**
Yes. The pack is [MIT licensed](LICENSE).

---

## About GrowthScript

Built by **Pooja Kalita** (12+ yrs Product Leader at Microsoft, Splunk, and Axway; Certified AI Trainer) at **[GrowthScript](https://growthscript.pro)**.

In a recent 4-week operational enablement sprint with a 600-person client organization, applying these principles **cut AI token spend by 60%**, **consolidated 30% of redundant AI tools**, and **lifted active weekly adoption by 40%**, all without building fragile custom agents. (Results from one engagement; yours will depend on your starting stack.)

### Want Us to Audit Your Stack & Standardize Your Top 3 Workflows?

If this Skill Pack exposes bottlenecks in your operations and you want hands-on help rolling out standardized workflows across your departments:

* **The 14-Day Ops Workflow & AI Seat Cleanup:** Full license waste audit + 3 custom-engineered departmental workflows + manager rollout training.
* **Live 60-Minute Ops AI Working Lab:** Bring one messy workflow and build a clean template live with our team. → [Learn more at growthscript.pro](https://growthscript.pro)
