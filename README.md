# GrowthScript Ops Skill Pack (`v1.1`)
**Production-grade AI Skills for COOs, VPs of Operations, and Chiefs of Staff at 40 to 500 person companies.**

A pattern we see again and again in mid-market teams: they buy Microsoft Copilot, ChatGPT Team, or Claude licenses, then end up with low weekly usage, overlapping subscriptions, and managers rewriting generic AI drafts every week.

**The problem isn't the AI model. It's the lack of operational architecture.**

This open-source Skill Pack replaces blank-chat prompting with **Context Compression**, **Shared Team Memory**, and **3-Line Evaluation Gates**, so your operations team gets stakeholder-ready outputs on the first try without burning tokens or hiring extra coordinator headcount.

---

## What’s Inside the Pack

| Skill | What It Does | Best Input to Test First |
| :--- | :--- | :--- |
| **`01-ops-capacity-xray`** | Runs a candid operational audit on your real workflows, estimating weekly rework hours and payroll leakage with every assumption shown, plus what basic prompting misses. | Paste an open **Operations Coordinator job posting** or a **messy internal SOP** and ask for an audit. |
| **`02-ops-executive-rollup`** | Turns chaotic Friday Slack threads, meeting notes, and CRM updates into a 60-second **Wins / Blockers / Margin Risks** brief, flagging `[MISSING: KPI/Owner]` inline. | Paste last week's raw **department status updates**. |
| **`03-sop-to-workflow-compiler`** | Compresses bloated 10-page manual SOPs into lean, repeatable AI templates with built-in grounding checks so junior staff stop making handoff errors. | Paste any repetitive **onboarding or client delivery checklist**. |
| **`04-ai-seat-and-spend-auditor`** | Analyzes your current AI software invoices and seat counts to flag duplicate tools, shelfware waste, and consolidation savings. | Paste a bullet list of **every AI tool & seat count** your org pays for. |

---

## Quick Start (60 Seconds)

### Option A: Claude (Claude.ai, Claude Team/Enterprise, or Claude Code)
1. Download or clone this repository:
   ```bash
   git clone https://github.com/poojaprayash-rgb/ops-skill-pack.git
   ```
2. Grab the ready-made `.zip` for any skill inside `/skills/` (e.g., `skills/01-ops-capacity-xray.zip`).
3. Go to **Claude → Settings → Capabilities → Skills** and upload the `.zip` file.
4. Paste any raw SOP, job posting, or team update. Claude picks the matching Skill automatically.

### Option B: Microsoft Copilot or ChatGPT Team
Using Copilot Agents or Custom GPTs? Open [`docs/COPILOT-AND-GPT-SETUP.md`](docs/COPILOT-AND-GPT-SETUP.md) to copy-paste the system instructions in 2 minutes.

---

## The Architecture Behind These Skills

Every Skill in this pack applies the four pillars of **[The GrowthScript Method](docs/THE-GROWTHSCRIPT-METHOD.md)**:

1. **Context Compression:** Separating static rules and schemas from daily inputs so teams stop pasting 40-page documents into blank chats.
2. **Zero-Hallucination Grounding:** Locking outputs strictly to source facts, tagging gaps inline as `[MISSING]` and estimates as `[ASSUMED]`.
3. **3-Line Evaluation Gates:** Forcing the model to self-audit for accuracy, brevity, and executive readiness before outputting a single word.
4. **No Custom Agent Fragility:** Built to run natively inside the enterprise workspaces your managers already own and can maintain themselves.

Outputs are yours: no Skill adds GrowthScript branding or promotional text to the briefs, audits, or templates it produces.

---

## About GrowthScript

Built by **Pooja Kalita** (12+ yrs Product Leader at Microsoft, Splunk, and Axway; Certified AI Trainer) at **[GrowthScript](https://growthscript.pro)**.

In a recent 4-week operational enablement sprint with a 600-person client organization, applying these principles **cut AI token spend by 60%**, **consolidated 30% of redundant AI tools**, and **lifted active weekly adoption by 40%**, all without building fragile custom agents. (Results from one engagement; yours will depend on your starting stack.)

### Want Us to Audit Your Stack & Standardize Your Top 3 Workflows?

If this Skill Pack exposes bottlenecks in your operations and you want hands-on help rolling out standardized workflows across your departments:

* **The 14-Day Ops Workflow & AI Seat Cleanup:** Full license waste audit + 3 custom-engineered departmental workflows + manager rollout training.
* **Live 60-Minute Ops AI Working Lab:** Bring one messy workflow and build a clean template live with our team. → [Learn more at growthscript.pro](https://growthscript.pro)
