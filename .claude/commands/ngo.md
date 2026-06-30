---
description: Research one or more NGOs/nonprofits from their websites and save structured profiles to the wiki. Accessible via /ask; excluded from /assess.
argument-hint: "<url1> [url2] [url3] ... — e.g. smilefoundation.org diyaghar.org"
---

First read `brain/CLAUDE.md` and follow it. Then research and profile each NGO below.

Input: $ARGUMENTS

─── Stage 0: Parse inputs ────────────────────────────────────────────────────

0. Split `$ARGUMENTS` on whitespace to get a list of one or more URLs.
   Process each URL independently through Stages 1–3 before moving to the next.
   After all NGOs are processed, run Stage 4 once as a combined report.

─── Stage 1: Normalise the URL ───────────────────────────────────────────────

1. Resolve to a clean base URL (strip trailing slashes). This is `BASE_URL`.

─── Stage 2: Fetch and extract ───────────────────────────────────────────────

2. Fetch these pages using WebFetch (skip gracefully if 404/403):
   - `BASE_URL` — homepage
   - `BASE_URL/about` or `BASE_URL/about-us`
   - `BASE_URL/team` or `BASE_URL/leadership` or `BASE_URL/our-team`
   - `BASE_URL/programs` or `BASE_URL/our-work` or `BASE_URL/what-we-do`
   - `BASE_URL/annual-report` or `BASE_URL/reports`

3. Extract the following. Write `Not found on website.` if a field is missing:
   a. NGO Name
   b. Year Founded
   c. Headquarters
   d. Mission Statement (verbatim if available; paraphrase if only implied)
   e. What They Do (2–3 sentence summary)
   f. Key Programs (name, 1–2 line outcome, direct URL)
   g. Key Team Members (name, title, 1-line background)
   h. Annual Report link
   i. Geographic Reach
   j. Sector / Focus Areas

─── Stage 3: Write the wiki article ─────────────────────────────────────────

4. Check if `brain/wiki/ngo/<slug>.md` exists (slug = domain without TLD).
   - If it exists: UPDATE with new information found; note what changed.
   - If not: CREATE using the template below.

```markdown
# [NGO Name]

**Website:** [BASE_URL]
**Captured:** [YYYY-MM-DD]
**Category:** ngo-profile

## At a Glance

| Field | Detail |
|---|---|
| Founded | [year] |
| HQ | [city, country] |
| Sector | [focus areas] |
| Geographic Reach | [where they work] |

## Mission

> [mission statement]

## What They Do

[2–3 sentence summary]

## Key Programs

### [Program Name]
[1–2 line outcome]
[URL]

## Leadership

- **[Name]**, [Title] — [1-line background]

## Annual Report

[Link or "Not found on website."]

## Should You Connect?

[2–3 sentences grounded in the user's goals from brain/self/goals.md:
Is this NGO relevant given the user's current goals, networks, and skills?
Be direct and specific — not generic.]

## Related

[[[backlinks]] to relevant wiki articles]
```

5. Add to `brain/wiki/INDEX.md` (skip if already present):
   ```
   [NGO Name](ngo/<slug>.md) — [one-sentence summary] [NGO Profile]
   ```

─── Stage 4: Report ──────────────────────────────────────────────────────────

6. For each NGO print:
   - Name, founded, HQ, sector
   - Programs profiled (count)
   - Leadership / annual report found (yes/no)
   - "Should You Connect?" recommendation (verbatim)
   - File path saved

Guardrails: only use information from the NGO's own website or clearly attributed public sources.
Do not invent team members, programs, or statistics.
