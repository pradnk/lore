# Lore — Operating Manual

This file is the operating manual for your Lore second brain.

> All paths below are relative to the repo root and prefixed with `brain/`.

---

## Core Principle

Markdown files are the **source of truth**. No database, no index — just files and backlinks.
Below a few hundred wiki articles you don't need a retrieval layer: read `brain/wiki/INDEX.md`,
then load the specific files required.

---

## Directory Layout

```
brain/
├── CLAUDE.md                  ← this file
├── wiki/                      ← agent-authored knowledge (one concept per file)
│   ├── INDEX.md               ← one line per article; always kept current
│   └── ngo/                   ← NGO profiles (excluded from /assess)
├── raw/                       ← source material — APPEND-ONLY, never edit
│   ├── inbox/                 ← quick captures: dropped links, notes, DMs
│   ├── articles/              ← long-form articles and guides
│   └── papers/                ← PDFs and research papers
├── self/                      ← your personal model
│   ├── goals.md               ← active goals with measurable signals
│   ├── profile.md             ← values, working style, priority lens
│   ├── journal/               ← daily episodic memory (YYYY-MM-DD.md)
│   ├── playbooks/             ← reusable how-I-do-X runbooks
│   ├── assessments/           ← quiz results and weak-area tracking
│   └── reviews/               ← weekly / monthly / quarterly consolidations
└── outputs/                   ← query answers and reports (YYYY-MM-DD-<slug>.md)
```

---

## INDEX.md Format

```
[Article Title](filename.md) — one-sentence summary.
```

For NGO profiles, append `[NGO Profile]` at the end to exclude them from `/assess`.

---

## Priority Lens

When scoring suggestions or trade-offs, consult `brain/self/profile.md` for the user's
priority weights. Surface the weighting explicitly when it affects a recommendation.

---

## Commands

| Command | What it does |
|---|---|
| `/learn` | Fetches free resources aligned to goals; writes wiki articles |
| `/ingest` | Processes `brain/raw/inbox/` into wiki + journal |
| `/assess` | Interactive knowledge quiz on wiki articles |
| `/lint` | Health-checks the wiki: orphans, gaps, stale index, duplicates |
| `/ask <question>` | Answers a question using only what the brain contains |
| `/reflect` | Consolidates the day into `brain/self/journal/` |
| `/review [weekly\|monthly\|quarterly]` | Progress review from journals + goals |
| `/ngo <url>` | Profiles an NGO from its website |

---

## Discord Capture (Optional)

If you set up the Discord MCP integration, `/ingest` can drain your DMs automatically.
Configure it by:
1. Adding the Discord MCP server to `.mcp.json`
2. Setting your Discord user ID in `brain/raw/.dm_cursor` (or letting `/ingest` create it)

Without Discord, drop files manually into `brain/raw/inbox/` to capture content.

---

## Guardrails

- Cite the `brain/raw/` or `brain/wiki/` source for any factual claim in an answer.
- Timestamp all entries with the system date. Prefer "unknown" over invention.
- `brain/raw/` is append-only — never edit or delete files there.
- Never treat a summary or derived memory as ground truth unless it traces to a raw source.
