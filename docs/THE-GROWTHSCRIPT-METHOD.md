# The GrowthScript Method: Operational AI Hygiene

Why do 80%+ of mid-market AI rollouts stall after 60 days? Because companies buy software licenses and teach generic "prompt tricks" instead of fixing how operational context moves across the team.

Every Skill in this repository is built on four non-negotiable engineering principles:

### 1. Context Compression (Stop the "40-Page Paste")
When employees paste massive SOPs, brand guidelines, or historical notes into a brand-new chat thread every day, two things happen: token bills spike and model reasoning degrades. **Context Compression** separates permanent rules (stored once in system instructions) from lean daily inputs (the raw weekly notes or ticket data).

### 2. Inline Gap Flagging (`[MISSING]`)
Standard AI prompts try to be helpful by guessing or smoothing over missing details—which introduces silent errors into executive reports and client deliverables. Our workflows enforce strict source grounding and force the model to tag unverified claims inline as `[MISSING: Metric/Owner]`.

### 3. 3-Line Evaluation Gates
Mid-market managers spend an average of 4+ hours per week rewriting generic AI drafts. Every GrowthScript workflow ends with a mandatory self-verification gate that checks **Grounding**, **Brevity**, and **Executive Readiness** before generating output—eliminating the "rework tax."

### 4. Human-Maintained Architecture
Fragile, over-engineered custom agents break the moment a process changes and require developers to maintain. By packaging operational logic into clean, modular Markdown Skills, non-technical COOs and Operations VPs own and evolve their own workflows.
