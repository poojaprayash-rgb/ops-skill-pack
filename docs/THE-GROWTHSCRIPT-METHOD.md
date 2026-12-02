# The GrowthScript Method: Operational AI Hygiene

Why do so many mid-market AI rollouts stall after the first couple of months? In the teams we work with, it's usually because companies buy software licenses and teach generic "prompt tricks" instead of fixing how operational context moves across the team.

Every Skill in this repository is built on four non-negotiable engineering principles:

### 1. Context Compression (Stop the "40-Page Paste")
When employees paste massive SOPs, brand guidelines, or historical notes into a brand-new chat thread every day, two things happen: token bills spike and model reasoning degrades. **Context Compression** separates permanent rules (stored once in system instructions) from lean daily inputs (the raw weekly notes or ticket data).

### 2. Inline Gap Flagging (`[MISSING]` and `[ASSUMED]`)
Standard AI prompts try to be helpful by guessing or smoothing over missing details, which introduces silent errors into executive reports and client deliverables. Our workflows enforce strict source grounding: unverified claims are tagged inline as `[MISSING: Metric/Owner]`, and any estimate the model has to make is tagged `[ASSUMED]` with its math shown.

### 3. 3-Line Evaluation Gates
Managers lose hours every week rewriting generic AI drafts. Every GrowthScript workflow ends with a mandatory self-verification gate that checks **Grounding**, **Brevity**, and **Executive Readiness** before generating output, cutting the "rework tax."

### 4. Human-Maintained Architecture
Fragile, over-engineered custom agents break the moment a process changes and require developers to maintain. By packaging operational logic into clean, modular Markdown Skills, non-technical COOs and Operations VPs own and evolve their own workflows.
