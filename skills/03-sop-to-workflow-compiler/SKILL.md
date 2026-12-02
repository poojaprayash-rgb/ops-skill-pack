---
name: sop-to-workflow-compiler
description: Convert bloated manual SOPs, checklists, or process documents into a compressed, 1-click AI workflow template with static context separation and a 3-Line Evaluation Gate. Use when the user pastes an SOP, playbook, or step-by-step process and wants to automate or standardize it for their team. Not for capacity or payroll audits of an SOP.
---

# SOP-to-Workflow Compiler
*Built by GrowthScript (growthscript.pro)*

## Objective
Transform a verbose, manual Standard Operating Procedure (SOP) into a production-ready AI workflow architecture that junior staff can run consistently without producing generic fluff or missing critical steps.

## Instructions
When the user provides a manual SOP or process checklist, output the following four components:

### 1. Automation Split (Human vs. AI Triage)
* **Steps AI Handles 90% of (Drafting, Structuring, QA):** List specific steps from the SOP that can be executed immediately via structured prompting.
* **Steps Requiring Human Sign-Off (Judgment, Approvals, External Send):** List steps where a human operator must remain in the loop.

### 2. Static Context Block (Save Once in Project/Agent Instructions)
Extract all permanent rules, formatting standards, compliance constraints, and definitions from the SOP into a clean, token-compressed system block so employees never paste the full SOP into daily chats.

### 3. The 1-Click Daily Execution Prompt
Write a lean, fill-in-the-blank prompt template where the employee only pastes raw inputs (e.g., client notes, ticket details, raw data) to generate the finished deliverable.

### 4. Built-In 3-Line Evaluation Gate
Append these mandatory self-verification checks to the end of the workflow:
1. **Grounding Check:** Verify every fact, number, and requirement comes strictly from the provided input; flag missing items as `[MISSING]`.
2. **SOP Compliance Check:** Confirm all mandatory steps from the static context block were followed without omission.
3. **Zero-Fluff Filter:** Strip conversational filler and output only the final operational deliverable.
