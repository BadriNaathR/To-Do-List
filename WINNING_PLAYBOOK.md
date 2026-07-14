# The Winning Playbook — Problem Statement to Trophy

Use this as the literal runbook on the day. Each step has the action, a
technique, and a trap to avoid. Times assume a ~24h hackathon — compress
proportionally for shorter ones.

---

## Step 0 — Before the problem statement drops (prep, not the event itself)

**Action:** Have the boilerplate repo, `.md` templates, and skill installed and
tested. Know the judging criteria in advance if published.

**Technique:** Read the judging rubric like a spec, not a suggestion. If it's
weighted "technical difficulty 30%, business viability 30%, presentation 20%,
completeness 20%" — that tells you exactly how to spend your last 90 minutes.
Most teams guess; you should know.

**Trap:** Don't over-customize the boilerplate to a guessed theme. Keep it
generic (ingest→index→retrieve→reason→UI) so it fits whatever drops.

---

## Step 1 — First 15 minutes: read the problem statement as a team, out loud

**Action:** One person reads it aloud. Everyone writes down, independently, one
sentence: "I think the core ask is ___." Compare.

**Technique:** Disagreement here is cheap to resolve now, expensive to
discover at hour 10. If two people read it differently, that's a signal the
problem statement is ambiguous — pick the interpretation that's most
demoable and most judgeable, not the most technically interesting one.

**Trap:** Don't start coding during this step, even a "quick prototype." Ideas
that feel obvious in minute 3 are often wrong by minute 20.

---

## Step 2 — Research (15 min, hard timer)

**Action:** Run `references/research-prompts.md` prompts. Produce `RESEARCH.md`.

**Technique:** Search for the problem statement's exact domain terms plus
"tool," "startup," "open source" — not generic phrasing. If you find a strong
existing competitor, don't panic — that's evidence of market demand. Your job
is to find the specific gap, not prove nobody's tried.

**Trap:** Don't let research become validation-seeking for an idea you already
committed to. If research reveals your instinct is wrong, change the instinct —
you have 15 min invested, not 5 hours.

---

## Step 3 — Plan (10 min, hard timer)

**Action:** Write `PLAN.md` — one demo flow, cut list, milestones, ownership.

**Technique:** Define the demo flow by working backward from the pitch: "In 3
minutes, I will click X, then Y, then show Z." If a feature isn't in that
click-path, it's not in v1 — full stop, no exceptions, put it on the cut list.

**Trap:** The most common team failure is scope creep disguised as ambition.
"It would be cool if it also did ___" is how teams arrive at hour 20 with
three half-working features instead of one polished one. Judges reward depth
on one flow over breadth across five.

---

## Step 4 — Design (15 min)

**Action:** Claude Design (or chat artifact) → `DESIGN.md` + reference screen.

**Technique:** Pick a visual identity that matches the *problem domain's
emotional register* — FinOps tools read as precise/data-dense, consumer tools
read as warm/simple. This isn't decoration; judges' gut reaction to "does this
look real" happens in the first 3 seconds of seeing your screen.

**Trap:** Don't spend more than 15 min here. A merely-good design shipped is
worth more than a perfect design half-implemented.

---

## Step 5 — Scaffold + core slice (T+40min → T+2-3h)

**Action:** Each teammate opens Claude Code in their own branch, reads
`CLAUDE.md`/`PLAN.md`/`DESIGN.md`, builds their owned slice using the
plan→review→implement loop from the handbook.

**Technique — the single highest-value habit:** For every feature, first
prompt Claude Code to write a plan to `HANDOVER.md` and stop. Read the plan
(30 sec). Only then say "implement exactly what's in HANDOVER.md." This costs
you almost nothing and saves you from the single most expensive failure mode:
an agent confidently building the wrong thing for an hour.

**Technique:** Give explicit OUT OF SCOPE lists in every build prompt
("don't add retries, auth beyond stub, admin panels — note as future work
instead"). Agents left unconstrained will "helpfully" gold-plate.

**Trap:** Don't let 4 sessions edit overlapping files. Assign directories, not
just features. Merge to `main` at fixed checkpoints, not continuously.

---

## Step 6 — First integration checkpoint (~T+3h)

**Action:** Merge all branches to `main`. Run the full demo flow, even ugly.

**Technique:** This is your canary. If the full flow doesn't work end-to-end
by roughly 25-30% of your total time, you're behind — cut scope now, not later.
Teams that catch this at hour 3 recover; teams that discover it at hour 15 don't.

**Trap:** Don't skip this because "everyone's individual piece works." Pieces
that work in isolation and fail on integration is the most common late-stage
hackathon disaster.

---

## Step 7 — Widen (T+3h → ~75% of total time)

**Action:** Add secondary features from the cut list, in priority order, using
the same plan→review→implement loop. Stop the moment you hit your polish
milestone from `PLAN.md`.

**Technique:** Prioritize by "judge-visible impact per hour," not personal
interest. A feature that's invisible in the 3-minute demo isn't worth an hour
right now, no matter how technically interesting.

**Trap:** "Just one more feature" is the sentence that kills demo rehearsal
time. Treat your polish milestone timestamp as a hard wall.

---

## Step 8 — Polish pass (~1h)

**Action:** Run a UI-polish skill globally (`/minimalist-ui fix all pages` or
equivalent) rather than hand-fixing CSS screen by screen. Seed realistic demo
data — never demo on an empty state.

**Technique:** Consistency reads as competence to judges even when the
underlying code isn't. A visually coherent app with 3 features beats a
visually inconsistent app with 6, almost every time.

**Trap:** Don't run the polish skill before Step 6/7 are done — you'll just
have to re-run it, wasting the pass.

---

## Step 9 — Deploy + pre-flight risk check (before last 90 min starts)

**Action:** Confirm the live deployed URL works, not just localhost. Check:
- API keys not committed to a public repo (rotate if they are)
- OpenAI/API rate limits won't choke during a live demo burst
- Venue wifi is a risk — have a local/offline fallback path if possible
- Record a full screen-capture video of the working demo as backup

**Technique:** Test the deployed URL on a different device/network than the
one you built on — this catches env-var and CORS issues before judges do.

**Trap:** "It works on my machine" is not deployed. Verify on the actual URL
you'll present from.

---

## Step 10 — Last 90 minutes: STOP building, build the story

**Action:** Write `DEMO_SCRIPT.md` — numbered click-by-click steps + exact
talking points per step. Rehearse against the live URL, twice, with a timer.
Build the presentation (see below).

**Technique — pitch structure that works:**
1. Open with the research one-liner: "[Problem] is usually solved by [status
   quo], but that fails at [gap], because [why]." (10-15 sec)
2. State who feels this pain (buyer persona), concretely — a role, not
   "everyone." (10 sec)
3. Live demo of the ONE flow — no narrating architecture mid-demo, just the
   user journey. (90 sec)
4. One slide: what's real vs. stubbed, and the one architectural idea that
   shows it scales (this is where FAISS/microservices-style thinking earns
   points without needing to be fully built). (20 sec)
5. Close on the market one-liner + ask (what you'd build next). (10 sec)

**Technique for the interactive presentation specifically:** if the format
allows it, let a judge click something live rather than only watching you
click — interactivity is memorable, a static slide deck isn't. A live URL
open in a second tab, ready for a judge to poke at, is a strong closer.

**Trap:** Don't demo on localhost with the audience unable to verify it's
real. Don't let the pitch run over — judges reward respecting the time limit
almost as much as content.

---

## Step 11 — During Q&A

**Technique:** When asked "what would you do with more time," answer from
your cut list and ARCHITECTURE.md (if you wrote one) — this proves you scoped
deliberately, not because you ran out of time by accident. That distinction
matters to judges evaluating engineering judgment.

**Trap:** Don't get defensive about what's stubbed/fake. Naming it
confidently ("checkout is mocked, here's exactly what real payment
integration would take") reads as competence; hiding it and getting caught
reads as dishonesty.

---

## The five habits that separate winning teams from the rest

1. **Plan before every build step, not just the first one.** This is the
   single highest-leverage technique in this entire playbook.
2. **A hard-scoped, fully-working demo beats an ambitious, half-working one.**
   Every time. Judges can't score what doesn't run.
3. **Stop building on schedule and rehearse.** Losing teams are still coding
   at T-10min. Winning teams have run the demo twice by then.
4. **Know why the gap exists, not just that it exists.** This is what makes a
   pitch sound like judgment rather than a feature list.
5. **Own your stubs out loud.** Confidently scoped fakes beat panicked real
   attempts at features you didn't have time for.

---

## What this playbook does NOT do

- It doesn't guarantee a good idea — that's still on your team's judgment in
  Step 1-2.
- It doesn't replace rehearsal — a great build with a fumbled pitch loses to a
  decent build with a sharp pitch, often.
- It doesn't account for hackathon-specific quirks (sponsor-mandated tech,
  unusual judging formats) — adapt Step 0 to whatever's actually published.

Combine this with `HACKATHON_HANDBOOK.md` (the detailed how-to for each phase)
and the `references/` + `assets/` templates for the actual prompts and files.
