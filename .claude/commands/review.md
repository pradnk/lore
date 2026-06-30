---
description: Standalone progress review — consolidate journals + goals into brain/self/reviews/. Independent of any other workflow.
argument-hint: "[weekly|monthly|quarterly] (defaults to weekly)"
---

First read `brain/CLAUDE.md` and follow it. Then produce a progress review.

This command reads from `brain/self/` and writes to `brain/self/reviews/`.

Period: $ARGUMENTS  (if empty, default to `weekly`)

### weekly
1. Read the last 7 days of `brain/self/journal/` + `brain/self/goals.md`.
2. Write `brain/self/reviews/weekly/YYYY-MM-DD.md` with:
   - **Moved**: what progressed, tied to specific goals and measurable signals.
   - **Stalled**: what didn't, and the likely reason.
   - **Patterns**: recurring signals across the week.
   - **Next week**: 1–3 focus areas, each scored through the priority lens in `brain/self/profile.md`
     (show the weighting explicitly).

### monthly
1. Read the 4 most recent `brain/self/reviews/weekly/` reports + `brain/self/goals.md`.
2. Write `brain/self/reviews/monthly/YYYY-MM-DD.md`: progress against each goal's signals,
   themes, and start/stop/continue recommendations.
3. MAY propose an UPDATE to `brain/self/profile.md` only on clear, repeated evidence of drift —
   show the proposed diff and the evidence; never rewrite it wholesale.

### quarterly
1. Read the 3 most recent `brain/self/reviews/monthly/` reports + `brain/self/goals.md`.
2. Write `brain/self/reviews/quarterly/YYYY-MM-DD.md`: honest assessment of progress, where
   goals should evolve, and highest-leverage focus next quarter.

Always: be specific and evidence-based; trace claims to journal entries or goals; prefer
"insufficient signal this period" over inventing progress. Print the full report to the
conversation AND save it. Report the path written.
