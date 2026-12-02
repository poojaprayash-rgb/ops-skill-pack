# Running GrowthScript Ops Skills in Microsoft Copilot & ChatGPT

While `.zip` Skill uploads are native to Claude, every Skill in `/skills/` is written in clean, model-agnostic Markdown so you can deploy them inside **Microsoft Copilot Agents** or **ChatGPT Projects / Custom GPTs** in under 2 minutes.

---

## Setup for ChatGPT Team / Enterprise (Projects or Custom GPTs)

1. Open any `SKILL.md` file inside `/skills/` (for example, `skills/01-ops-capacity-xray/SKILL.md`).
2. Copy everything **below** the top `---` YAML frontmatter block.
3. In ChatGPT, click **Projects → New Project** (or **Explore GPTs → Create**).
4. Paste the copied instructions into **Project Instructions** (or the **Configure → Instructions** box).
5. Save and share the Project with your Operations leads. Now any manager can paste raw notes, SOPs, or job descriptions directly into the Project without re-prompting.

---

## Setup for Microsoft 365 Copilot (Copilot Studio / Agent Builder)

1. Open **Microsoft Copilot** and select **Create an Agent** (in Copilot Chat or Copilot Studio).
2. Name the Agent after the Skill (e.g., `GrowthScript Ops Capacity X-Ray`).
3. Open the corresponding `SKILL.md` file in this repo and copy everything **below** the top `---` YAML block.
4. Paste the text into the Agent's **Instructions** field.
5. *(Optional)* Toggle off general web search if you want strict document-only grounding on internal SOPs and weekly updates.
6. Click **Create / Publish** and share with your department managers.

---

## Pro Tip for Team Rollouts
Do not email raw prompts to your staff. Employees forget to copy-paste them after week one. Always save these instructions inside a **shared workspace** (Claude Project, ChatGPT Project, or Copilot Agent) so every manager runs the exact same standardized schema.
