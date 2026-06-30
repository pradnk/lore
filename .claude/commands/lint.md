---
description: Health-check brain/wiki/ — flag contradictions, gaps, stale index lines, orphans, duplicates. Report to brain/outputs/.
argument-hint: "[optional: subpath under brain/wiki/ to limit the scan; defaults to all of brain/wiki/]"
---

First read `brain/CLAUDE.md` and follow it. Then run a linting (health-check) pass over the wiki.
This audits existing knowledge — it does NOT ingest new sources.

Scope: $ARGUMENTS  (if empty, scan all of `brain/wiki/`)

Steps:
1. Read `brain/wiki/INDEX.md` and the articles in scope.
2. Detect and categorize issues:
   - **Contradictions** — articles that disagree on a fact.
   - **Missing entries** — concepts referenced or backlinked but lacking their own article.
   - **Stale/missing index lines** — `INDEX.md` out of sync with the actual files.
   - **Orphans** — articles with no inbound backlinks.
   - **Duplicates** — multiple articles covering the same concept.
3. Fix the safe, mechanical issues directly:
   - Create stubs for genuinely missing articles (clearly marked as stubs).
   - Repair/refresh `INDEX.md` lines and add missing backlinks.
4. Do NOT auto-resolve factual **contradictions** or auto-merge **duplicates**. Surface those for
   human judgment.
5. Write a short report to `brain/outputs/YYYY-MM-DD-lint.md` (use the system date) listing:
   what was fixed automatically, and what needs your decision (contradictions, duplicate merges),
   each with the file paths involved and a one-line description.
6. Print a concise summary in the conversation (counts per category + the items needing review).

Guardrails: never edit or delete anything in `brain/raw/` (append-only). Prefer flagging over
silently changing meaning.

Cadence: run weekly, or after roughly every 10 ingested sources.
