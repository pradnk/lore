---
description: Answer a question from the brain (wiki + self), and save the answer to brain/outputs/ with sources.
argument-hint: "<your question>"
---

First read `brain/CLAUDE.md` and follow it. Then answer the question below using ONLY what the
brain contains, plus clearly-labelled reasoning.

Question: $ARGUMENTS

Steps:
1. Locate relevant material:
   - Read `brain/wiki/INDEX.md` and pick the relevant articles from it.
   - Also consider `brain/self/` (goals, journal, playbooks) — many questions are answered by
     the intersection of external knowledge and personal context.
2. Read the chosen files IN FULL. Loading full context beats stitching fragments.
3. Synthesize a direct answer. For each substantive claim, note the source file it came from.
4. If the brain doesn't contain enough to answer well, say so plainly, give your best partial
   answer, and suggest what to drop into `brain/raw/inbox/` to close the gap.
   Do not invent facts.
5. Save the result to `brain/outputs/YYYY-MM-DD-<slug>.md` (slug from the question):
   - The question
   - The answer with inline source citations
   - A `## Sources` section listing the files used
6. Print the answer in the conversation as well.

Guardrails: trace every factual claim to a `brain/raw/` or `brain/wiki/` source; prefer
"the brain doesn't cover this yet" over speculation presented as fact.
