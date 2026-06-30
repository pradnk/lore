---
description: Drain new captures (Discord DMs if configured, then brain/raw/inbox/) and process them into wiki + self/journal.
argument-hint: "[optional: path under brain/raw/; defaults to brain/raw/inbox/ + new DMs]"
---

First read `brain/CLAUDE.md` and follow it. Then ingest new material in two stages.

Target (for manual file ingestion): $ARGUMENTS

─── Stage 1: Drain Discord DMs (optional) ────────────────────────────────────

Skip this stage if the Discord MCP server is not configured or unavailable.

1. Call `get-bot-user-id` to confirm the Discord bot is live. If this fails, skip Stage 1.
2. Read `brain/raw/.dm_cursor` if it exists — this file contains the Discord message ID of the
   last DM already ingested. If the file doesn't exist, fetch the last 50 DMs only.
3. Call `read-dms` with your Discord user ID and `after_id` set to the cursor (if any).
   - Messages where `from_self` is true are bot replies — skip them.
   - Messages where `from_self` is false are your captures — process these.
4. For each new capture message, write it as a file into `brain/raw/inbox/`:
   - Filename: `dm-<message-id>.md`
   - Content:
     ```
     source: discord-dm
     captured: <timestamp>
     id: <message-id>

     <message content>
     ```
5. After writing all new DM files, update `brain/raw/.dm_cursor` with the ID of the newest
   message processed.

─── Stage 2: Process raw files ───────────────────────────────────────────────

Target: $ARGUMENTS
If no target is given, process everything in `brain/raw/inbox/` AND `brain/raw/papers/`.

**Paper deduplication:** `brain/raw/.papers_ingested` lists one filename per line of papers
already processed. Before ingesting a PDF, check this file — if listed, skip it. After
successfully ingesting a new paper, append its filename to this file.

1. Read `brain/wiki/INDEX.md`. Create it if missing.
2. For each new source file:
   a. Read it fully; extract the distinct concepts.
   b. External knowledge (article, paper, link): create new `brain/wiki/` articles or APPEND to
      existing ones — never rewrite a whole article. Add backlinks between related articles.
   c. Personal material (decision, reflection, meeting note, quick capture): append to today's
      `brain/self/journal/YYYY-MM-DD.md`. Add to wiki only if it also contains reusable knowledge.
   d. If a repeatable method emerges, draft/update `brain/self/playbooks/<slug>.md`.
3. Update `brain/wiki/INDEX.md`: `[Title](filename.md) — one-sentence summary.`
4. Do NOT edit or move anything in `brain/raw/` — it is append-only.
5. Report: DMs drained (count), files processed, articles created vs. appended, new backlinks,
   anything flagged or skipped.

Guardrails: cite `brain/raw/` source for factual claims; surface contradictions rather than
resolving them silently; `brain/raw/` is append-only.
