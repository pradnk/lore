---
description: Fetch top free articles, PDFs, or courses from the web aligned to your goals and ingest them into the brain wiki.
argument-hint: "[optional: focus topic override; defaults to goals.md]"
---

First read `brain/CLAUDE.md` and follow it. Then execute the steps below.

─── Stage 1: Understand goals and current knowledge ──────────────────────────

1. Read `brain/self/goals.md`. Extract:
   - Each active goal, its current status, and measurable signals of progress.
   - Any gaps or "not started" areas that learning could address.

2. Read `brain/wiki/INDEX.md`. Note what's already covered so you don't re-fetch it.

3. If `$ARGUMENTS` is non-empty, treat it as a focus override — narrow the search to that topic
   rather than scanning all goals.

─── Stage 2: Search for learning resources ───────────────────────────────────

For each goal gap identified (or for the focus topic):

4. Use web search to find **3–5 high-quality, free** resources per goal. Prefer in this order:
   - Peer-reviewed or reputable research summaries (HBR, MIT, Stanford, etc.)
   - Free courses (Coursera audit, edX audit, Khan Academy, YouTube lectures from universities)
   - Well-regarded long-form articles or guides (not listicles)
   - Free PDFs or whitepapers from reputable organisations

   Search queries should be specific and goal-oriented. Examples:
   - "startup fundraising guide free"
   - "machine learning fundamentals free course"
   - "nonprofit grant writing best practices"

   Skip anything behind a paywall, requiring signup, or from low-credibility sources.

5. For each candidate resource, fetch its content (or at least abstract/overview) to confirm it is
   substantive and relevant. Discard resources that are thin, promotional, or off-topic.

─── Stage 3: Write raw source files ─────────────────────────────────────────

6. For each confirmed resource, write a file to `brain/raw/inbox/`:
   - Filename: `learn-<slug>.md` where slug is a short kebab-case description
   - Content:
     ```
     source: web-learn
     fetched: <today's date>
     url: <full URL>
     goal: <which goal this serves>

     <title>

     <full content or best available summary — be thorough, this is the raw record>
     ```

─── Stage 4: Ingest into wiki ───────────────────────────────────────────────

Now process each file written in Stage 3 exactly as `/ingest` Stage 2 does:

7. Read `brain/wiki/INDEX.md`.

8. For each new `brain/raw/inbox/learn-*.md` file:
   a. Extract distinct concepts.
   b. Create new `brain/wiki/` articles or APPEND to existing ones — never rewrite a whole article.
      Title articles by concept, not by source. Add backlinks between related articles.
   c. If the resource is a course or curriculum, note the structure in the wiki article so future
      `/ask` queries can recommend specific modules.
   d. If a repeatable learning method or framework emerges, draft/update
      `brain/self/playbooks/<slug>.md`.

9. Update `brain/wiki/INDEX.md` with any new or updated articles.

─── Stage 4b: Daily Trivia ──────────────────────────────────────────────────

After processing goal resources, fetch one trivia item or interesting fact on a random safe topic.
Rotate through these categories — pick whichever feels fresh, avoiding the same category two runs
in a row: Geography, Hollywood, Bollywood, World History, Science, Sport, Food & Culture.

9b. Search for one specific, interesting fact or trivia item in the chosen category. Prefer
    something non-obvious — not the most famous fact everyone knows, but genuinely surprising or
    enriching. Fetch the source page to verify the fact is accurate.

9c. Write it to `brain/raw/inbox/`:
    - Filename: `trivia-<YYYY-MM-DD>-<slug>.md`
    - Content:
      ```
      source: web-trivia
      fetched: <today's date>
      category: <Geography | Hollywood | Bollywood | History | Science | Sport | Food & Culture>
      url: <source URL>

      # <Fact title — one punchy line>

      <2–4 sentences explaining the fact with enough context to be memorable and recallable>
      ```

9d. Create or APPEND to `brain/wiki/trivia.md`:
    - Add the fact as a dated bullet under the relevant category heading.
    - Format: `- **YYYY-MM-DD** — <fact in one sentence>. ([source](<url>))`

─── Stage 5: Report ─────────────────────────────────────────────────────────

10. Save a report to `brain/outputs/YYYY-MM-DD-learn.md` (use the system date) with:
    - Goals scanned
    - Resources found and fetched (title, URL, goal it serves)
    - Resources discarded and why
    - Wiki articles created vs. appended
    - Trivia item fetched (category + one-line fact)
    - Suggested next `/learn` focus topics

11. Print a concise summary in the conversation: goals covered, resources ingested, top 1–2
    recommended starting points, and the trivia item of the day.

Guardrails: only free, publicly accessible resources; cite the `brain/raw/` source for every wiki
claim; surface gaps rather than inventing content.
