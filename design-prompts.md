# Design Prompts (use in Claude chat, not Claude Code)

Goal: produce a short, specific `DESIGN.md` + ONE reference screen artifact —
not a full mockup set. Claude Code builds the rest from the brief, so precision
beats volume here.

---

## Prompt 1 — Design brief

```
I'm building [ONE-SENTENCE PRODUCT DEFINITION FROM PLAN.md] for a hackathon.
Stack: React + Tailwind + shadcn/ui.

Give me a design brief I can hand to a dev team, covering:
1. Color palette — 4-6 hex colors max (primary, secondary, background, surface,
   success/error/warning if relevant). Pick something distinctive, not generic
   SaaS-blue, appropriate to the problem domain.
2. Typography — 2 fonts max (heading + body), with a size scale for h1/h2/h3/body/small.
3. Component voice — one line each: corner radius (sharp/soft/pill), shadow depth
   (flat/subtle/elevated), spacing rhythm (tight/comfortable/spacious), and overall
   tone in 2-3 words (e.g. "clinical and precise" vs "warm and approachable").
4. One layout principle for this specific product (e.g. "chat-first, sidebar for
   history" or "dashboard-first, drill-down on click").

Keep it under 30 lines total — I'm handing this to a coding agent, not a designer,
so specificity matters more than prose.
```

## Prompt 2 — One reference screen

```
Using the design brief above, build ONE reference screen as an HTML artifact:
[NAME THE SINGLE MOST IMPORTANT SCREEN — e.g. "the main chat/query interface"
 or "the results dashboard"].

Make it fully static (no real data needed, use realistic placeholder content for
the problem domain). This is a visual reference for a dev team to match, not a
functional app — optimize for being an accurate, copy-able pattern, not completeness.
```

## Prompt 3 — Component pattern extraction (optional, if brief alone isn't enough)

```
From the reference screen above, list the reusable component patterns a dev would
need to implement the rest of the app consistently: e.g. card style, button
variants (primary/secondary/ghost), input/form style, empty states, loading
states. One line each, referencing the visual choices already made — don't
introduce new colors/styles not in the brief.
```

---

## Handoff to Claude Code

Save the brief as `DESIGN.md` in the repo root, and save the artifact's HTML/JSX
as `design-reference.html` (or `.jsx`) alongside it. Then in Claude Code:

```
Read DESIGN.md and design-reference.html. Build [the actual feature/screen] in
React + Tailwind, matching this palette, type scale, and component voice exactly.
Don't introduce new colors or fonts not in DESIGN.md.
```
