# Hackathon Handbook — Research → Design → Build → Scale

Stack: React + Tailwind, FastAPI (Python), OpenAI, FAISS, SQLite.
Team: 4 people, each running their own Claude Code session on their own branch.

This handbook is built around one core discipline borrowed from real production
workflows: **never let an agent jump straight from problem statement to code.**
Every phase writes a short plan file, you review it, THEN a (possibly fresh)
session implements exactly that plan. This is what keeps 4 independent Claude
Code sessions from drifting into 4 incompatible architectures, and it's what
keeps token spend predictable instead of exploratory.

```
Research (15 min) → Plan (10 min) → Design (15 min) → Build v1 (2h) → Polish (1h) → Scale/widen (rest) → Demo prep (last 90 min)
```

---

## Phase -1 — Research (15 min, hard stop)

Goal: turn "we built X" into "X exists nowhere quite like this, here's why, here's
who'd pay." Use `references/research-prompts.md`. Output → `RESEARCH.md`, <40 lines:
prior art (3-5 tools), the gap, why the gap exists, buyer persona + rough market size,
one-line differentiation. This feeds your pitch opener later — don't skip it even
under time pressure.

---

## Phase 0 — Plan (10 min)

Write `PLAN.md`: one-sentence product definition, the ONE demo flow, tech stack
(locked, see above — don't revisit), explicit cut list, milestone timestamps.
This is the file every teammate's session reads at the start of every session,
so keep it short and don't let it drift once building starts.

---

## Phase 1 — Design (15 min, Claude chat or Claude Design)

Use `references/design-prompts.md`. Two options depending on what's available to you:

- **Claude Design** (if available): generate the actual prototype screens
  directly, refine colors/theme interactively, then use the **Share** feature to
  get an importable reference Claude Code can pull via MCP — this is strictly
  better than hand-copying a brief, since Code imports the real components and
  tokens instead of guessing at them from prose.
- **Claude chat artifact** (fallback): generate one reference screen + a written
  `DESIGN.md` brief (palette, type, component voice) per
  `references/design-prompts.md`.

Either way, output is `DESIGN.md` (+ a Claude Design share link, if used) in the
repo root before anyone opens Claude Code.

---

## Phase 2 — Build v1: Plan → Review → Implement (the core loop)

This is the pattern from the workshop, and it's the single highest-leverage habit
in this handbook. Every build task — not just the first one — follows two steps,
ideally as two separate session turns (or two separate sessions if the plan is
big enough to warrant closing and reopening):

**Step A — Plan only.** Prompt Claude Code with the feature/goal, explicit scope,
and an explicit **OUT OF SCOPE** list, and tell it to write the plan to a file
and stop — not implement yet. Example shape:

```
Your job is to turn [reference/design/prior phase output] into [concrete deliverable].

THIS IS FOR A HACKATHON DEMO, NOT PRODUCTION. Keep scope minimal — just enough to
prove [the core mechanic] works end-to-end. Do not add extra features, edge-case
handling, or polish beyond what's listed. If in doubt, cut it and note it as a
"future work" bullet instead of building it.

STEP 1 — PLAN (write to HANDOVER.md, then stop for my review):
- [project structure]
- [minimal schema/data model]
- [screen/route mapping table]
- [what's stubbed vs real]

STEP 2 — IMPLEMENT: do not start until I approve the plan above.

OUT OF SCOPE (do not build): [payment gateways, notifications, admin panels,
search/filter, anything not on the one demo flow].
```

**Step B — Review, then implement.** Read the plan file yourself (30 seconds,
cheap). If it's right, either continue in the same session or — for token
efficiency — close it and reopen fresh with:

```
Read HANDOVER.md — it contains the approved plan. Implement exactly what's
specified. Stay within the scope already defined. If anything is ambiguous or
you need to deviate, stop and ask rather than guessing.

When done, update HANDOVER.md to reflect what was actually built (note
deviations), so it's ready to hand off to the next session.

Give me the exact run/test/deploy commands and confirm it works.
```

Why this two-step pattern earns its cost in a time-boxed hackathon:
- A wrong plan costs you 30 seconds to catch. A wrong *implementation* costs you
  an hour to unwind — and 4 people cannot afford that in parallel.
- The plan file becomes the handover artifact automatically — you get
  token-efficient session handoffs for free, without a separate ritual.
- Explicit OUT OF SCOPE lists stop Claude Code from "helpfully" over-building
  (auth systems, retry logic, admin dashboards) that eat your remaining hours.

---

## Phase 3 — Polish with a skill, not by hand

Don't hand-polish CSS across screens. If a design-polish skill is available
(community or your own), install and run it once, globally, near the end of the
build window rather than continuously:

```
npx skills add <skill-name>
```
then in Claude Code: `/<skill-command> fix all pages`

This is dramatically cheaper than asking Claude Code to eyeball-fix styling
screen by screen, and gives visual consistency across 4 people's independently
built screens — which is exactly the failure mode a 4-person team hits without it.

---

## Phase 4 — Widen / scale narrative (optional, only if time remains)

If your demo flow works with time to spare, the strongest move is *not* more
features — it's proving the architecture scales, using the same plan-then-build
discipline:

```
Read PLAN.md / HANDOVER.md — [current system]. Propose a MINIMAL path to
[scale target], as a plan only, written to ARCHITECTURE.md. Resist adding
resiliency features, retries, monitoring, or extra services beyond what's
needed to demonstrate the pattern — list those as "what production would add."
STOP for my review before implementing.
```

Even a one-paragraph "here's how this becomes a real production system, and here's
the one architectural change that unlocks it" is a strong closing beat for judges
— you don't need to actually build it if time is short; ARCHITECTURE.md alone,
shown on a slide, does the job.

---

## Team coordination (4 people, 4 independent sessions)

- `main` always demoable. Branch per slice: `feat/ingest`, `feat/query-api`,
  `feat/chat-ui`, `feat/deploy-data`.
- Merge to main only at checkpoints (every 90 min–2h), not continuously.
- Shared files everyone reads, rarely edits: `PLAN.md`, `DESIGN.md`, `RESEARCH.md`.
- The frequently-updated file (`PROGRESS.md` or `HANDOVER.md`) uses one section
  per owner so merges stay clean; one rotating "merge captain" resolves conflicts
  there at each checkpoint.
- Point each session at its own directories only — don't let 4 sessions roam
  the whole repo.

---

## Token-efficiency checklist

- [ ] Plan-then-implement for every non-trivial feature, not just the first one
- [ ] Explicit OUT OF SCOPE list in every build prompt
- [ ] New session starts with "read [PLAN/DESIGN/HANDOVER].md and continue" — never re-paste context
- [ ] Point sessions at specific files/dirs, not "the whole repo"
- [ ] Close sessions once the handover file is updated — don't idle a long-running context
- [ ] Compact/reset context after each committed checkpoint
- [ ] Point at file paths + line ranges in handover docs, never paste full code blocks

---

## Last 90 minutes — non-negotiable

Stop building on schedule regardless of what's unfinished. Write `DEMO_SCRIPT.md`
(numbered click-by-click steps + talking points), rehearse against the deployed
URL, record a fallback video. Open the pitch with your Phase -1 research
one-liner — "X exists but fails at Y, here's who'd pay for the fix" — then demo.

---

## Reference files in this kit

- `references/research-prompts.md` — Phase -1 prompts
- `references/design-prompts.md` — Phase 1 prompts (Claude chat + Claude Design)
- `assets/CLAUDE.md.template` — repo-root file Claude Code auto-reads
- `assets/PLAN.md.template`, `DESIGN.md.template`, `RESEARCH.md.template`,
  `PROGRESS.md.template` (or `HANDOVER.md.template`) — copy into repo root at kickoff
