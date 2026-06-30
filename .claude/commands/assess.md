---
description: Test your knowledge of the wiki with open-ended and multiple-choice questions. Only uses articles ingested at least 1 day ago so you've had time to read them.
argument-hint: "[optional: topic focus e.g. finance, Japanese, trivia]"
---

First read `brain/CLAUDE.md` and follow it. Then run the assessment below.

─── Stage 1: Identify eligible articles ──────────────────────────────────────

1. Read `brain/wiki/INDEX.md`. Note every non-stub article (skip lines marked STUB).

2. For each non-stub article, read it and check its `Captured:` date field.
   - Only include articles where the captured date is **strictly before today's date** (at least
     1 full day old). Articles captured today are excluded — give yourself time to read them.
   - Skip: `trivia.md` unless `$ARGUMENTS` explicitly requests trivia.
   - Skip: any article whose INDEX.md entry ends with `[NGO Profile]`.
   - Skip: any article stored under `brain/wiki/ngo/`.
   - If `$ARGUMENTS` is non-empty, further filter to articles relevant to that topic.

3. Count eligible articles (N).
   - If N = 0: tell the user no eligible articles yet, and exit gracefully.
   - If N < 3: generate 5 questions (minimum), drawing repeats from the same articles.
   - If N is 3–6: generate 7 questions.
   - If N > 6: generate 10 questions (maximum).

4. Read `brain/self/assessments/weak-areas.md` if it exists. Weight weak-area articles more
   heavily — give them at least one question each before sampling others randomly.

─── Stage 2: Generate questions ──────────────────────────────────────────────

5. For each question slot, decide the format:
   - **Roughly 60% open-ended** — require the user to recall and articulate an answer.
   - **Roughly 40% multiple choice** — 4 options, exactly one correct, distractors plausible but
     clearly wrong to someone who has read the article.
   - Never ask two consecutive questions from the same article.
   - Vary difficulty: some questions test key facts, some test nuance or application.

─── Stage 3: Run the session interactively ───────────────────────────────────

6. Before starting, print:
   ```
   Assessment — [date]
   Eligible articles: [N] | Questions: [Q]
   Focus: [topic or "all goals"]
   Type /skip to skip a question | /end to finish early
   ```

7. Present questions ONE AT A TIME. After each answer:
   - **Correct**: acknowledge, add one enriching detail if useful.
   - **Partially correct**: say what was right, fill the gap with wiki content.
   - **Incorrect**: give the correct answer, cite the wiki article by name.
   - Show running score: `Score so far: 3/4`

─── Stage 4: Score and save ──────────────────────────────────────────────────

8. After all questions (or `/end`), print:
   ```
   ── Assessment Complete ──
   Score: X / Q ([percent]%)
   Strong: [articles answered well]
   Needs review: [articles with gaps]
   ```

9. Save session to `brain/self/assessments/YYYY-MM-DD.md` (append if exists):
   ```
   ## Session [time or run number]
   Score: X/Q | Focus: [topic]
   ### Per-article performance
   - [article-name.md]: [correct/total] — [brief note on what was missed]
   ```

10. Update `brain/self/assessments/weak-areas.md`:
    - < 70% on an article: ADD or REINFORCE as a weak area with today's date and concept missed.
    - ≥ 90% consistently (two sessions): REMOVE from weak areas.
    - Format: `- [article-name.md] (last missed: YYYY-MM-DD) — [concept gap]`

Guardrails: questions must be grounded in actual wiki content — never invent facts.
Cite the wiki article when giving correct answers.
