---
description: Consolidate today into a brain/self/journal entry (episodic memory).
argument-hint: "[optional: freeform notes about the day to fold in]"
---

First read `brain/CLAUDE.md` and follow it. Then write today's journal entry as episodic memory.

Optional notes to fold in: $ARGUMENTS

Steps:
1. Determine today's date from the system. The file is `brain/self/journal/YYYY-MM-DD.md`.
2. Gather signal from: notes passed above, items added to `brain/raw/inbox/` today, and anything
   already in today's journal file.
3. Write the entry covering:
   - Decisions made today and the reasoning behind each.
   - What worked / what stalled.
   - Signals: energy, focus, mood, friction (brief, honest, specific).
   - Open loops: unfinished threads to carry forward.
4. When updating an existing entry, decide per item: ADD / UPDATE / DELETE / NO-OP. No blind appends.
5. If a repeatable method emerged, promote it to `brain/self/playbooks/<slug>.md` and link it.
6. Keep it concise. Report the path written and a one-line summary.

This command writes only under `brain/self/`.
