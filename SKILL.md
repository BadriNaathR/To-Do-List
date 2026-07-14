---
name: hackathon-buildkit
description: Use this skill whenever building a hackathon project from a problem statement under time pressure. Covers rapid scoping, tech-stack lock-in, scaffolding, build-in-slices workflow, demo-readiness checks, and session handovers to survive context resets. Trigger on phrases like "hackathon", "problem statement", "build a working product fast", "MVP for demo", or when resuming a hackathon project from a HANDOVER.md.
---

# Hackathon Buildkit

A reusable playbook for turning a fresh problem statement into a working, demo-ready
product inside a fixed time window (typically 6–36 hrs), while keeping token/context
usage low across multiple Claude Code sessions.

## Core principle: build in slices, not layers

Never build "all backend, then all frontend, then integrate." Build one vertical
slice (one user flow, end-to-end, ugly-but-real) first, get it running, THEN widen.
This guarantees you always have a demoable product, even if time runs out early.

## Phase -1 — Research (10-15 min, before locking the plan)

Before writing PLAN.md, spend one short, bounded research pass. This is what turns
"we built a chatbot" into "we built a chatbot because X, Y, Z exist but fail at A, B,
and here's who'd pay for it fixed" — a materially stronger judge narrative for near-zero
extra time.

Use `references/research-prompts.md` for the exact prompts. Output goes into
`RESEARCH.md` (keep it under ~40 lines — bullet points, not essays):

1. **Prior art** — 3-5 existing tools/products that solve something adjacent. Search,
   don't guess (`web_search`).
2. **Gap** — what they don't do, or do badly, specific to the problem statement's
   framing (e.g. "context limitation" tools exist but are dev-only, not analyst-facing).
3. **Why the gap exists** — genuine technical/business reason, if findable (cost,
   data access, incentive misalignment) — this is what makes the pitch credible
   instead of naive.
4. **Who'd pay / addressable market** — one or two sentences, order-of-magnitude only.
   Don't burn time on a rigorous TAM/SAM/SOM; judges want a plausible number and a
   named buyer persona, not a spreadsheet.
5. **One-line differentiation** — feeds directly into PLAN.md's product definition.

Time-box this hard — set a timer, stop at 15 min regardless of how deep the rabbit
hole goes. This phase is a force-multiplier on the pitch, not the product itself.

## Phase 0 — Intake (5–10 min, do this first, every time)

When given a problem statement, immediately produce `PLAN.md` in the repo root with:

1. **One-sentence product definition**: "A tool that [verb]s [what] for [who]."
2. **The ONE demo flow** — the single user journey the judges will see. Everything
   not on this path is optional.
3. **Tech stack lock** (don't revisit this later — indecision burns hours):
   - Frontend: React + Tailwind + shadcn/ui (fast, looks polished by default)
   - Backend: Node/Express or Python/FastAPI — pick whichever the team knows better
   - DB: SQLite or Supabase/Postgres if auth/realtime needed; avoid new infra you don't know
   - Deploy target: Vercel/Render/Railway — pick ONE now
4. **Cut list**: 3-5 features you are explicitly NOT building. Write them down so
   nobody "just quickly adds" them later.
5. **Milestones with timestamps** (e.g. "T+2h: slice 1 works locally", "T+6h: deployed",
   "T+8h: polish + slides"), so you know when to stop building and start rehearsing.

Ask the user only for what's genuinely ambiguous (team's language/framework
preference, any mandated APIs/sponsor tech). Otherwise pick sensible defaults and
state them — don't stall on questions.

## Phase 1 — Scaffold

- Initialize the repo with the locked stack. Use standard scaffolding tools
  (`create-vite`, `create-next-app`, `fastapi` starter) rather than hand-rolling config.
- Set up one working "hello world" deploy immediately (even before real features) —
  this validates the deploy pipeline early, when it's cheap to fix.
- Create `PROGRESS.md` (see Handover Protocol below) and commit it alongside the scaffold.

## Phase 2 — Build the ONE demo flow end-to-end

- Wire the full slice: UI → API → DB → back to UI, for the single demo flow only,
  before touching a second feature. Hardcode/stub anything not on the critical path.
- Commit working checkpoints often (every 20–30 min of real progress). A hackathon
  repo's git log is a cheap, free handover mechanism — use it.
- Prefer boring, well-known libraries over clever ones. Judges reward working demos,
  not architecture.

## Phase 3 — Widen

Only after the core slice works: add secondary features from the cut list back in,
in priority order, stopping the moment you hit your polish milestone.

## Phase 4 — Demo readiness

- Seed realistic-looking demo data (never demo on an empty DB).
- Add basic error handling on the exact paths you'll click during the demo — nowhere else.
- Write a `DEMO_SCRIPT.md`: numbered click-by-click steps + what to say at each step.
  Rehearse it against the actual deployed URL, not localhost.
- Have a fallback: screen recording of the working demo, in case of live wifi/deploy failure.

## Handover Protocol (critical for token efficiency, and for a 4-person team)

Claude Code sessions don't carry memory forward, and with each teammate running
their **own** Claude Code session against their own branch, a single shared
live-edited file becomes a merge-conflict and context-noise magnet. Use this
three-file split instead, all committed to the repo root:

- **`PLAN.md`** — written once at kickoff, rarely edited. Product definition, demo
  flow, tech stack, cut list, milestones. Every session reads this once, at start.
- **`DESIGN.md`** — written once after the Claude-chat design pass. Palette, type,
  component voice, one reference screen. Every session reads this once, at start.
- **`PROGRESS.md`** — the only file that changes often. Structure it with one
  section per owner so 4 people editing it on 4 branches merge cleanly:

```markdown
# PROGRESS.md — updated T+<hours>

## Demo status: <one line — what's demoable right now>

## Alice — ingestion + FAISS
- [x] /ingest route + chunking
- [ ] embedding cache — mid-edit in backend/ingest.py, batching not done yet
- Next: wire to /query

## Bob — FastAPI query + OpenAI wrapper
...

## Carol — React chat UI
...

## Dave — demo data + deploy
...

## Decisions made (don't re-litigate)
- SQLite over Postgres: no scale need for demo
- Cut: multi-user auth, only single-session demo

## Known issues
- <bug> in <file> — repro steps
```

Rules:
- Each person only edits their own section. One person (rotate or fix a "merge
  captain") resolves PROGRESS.md conflicts at each checkpoint merge to main.
- At the **start** of a new session: "Read PLAN.md, DESIGN.md, and the [Name]
  section of PROGRESS.md, then continue." This is far cheaper than re-explaining
  the project, and Claude Code reads the files directly rather than you pasting them.
- Update your section as the **last action** before closing a session, even if
  the work is unfinished — point to the exact file/function you were mid-edit on.
- Keep PROGRESS.md under ~120 lines total (4 people × ~25 lines). Prune finished
  detail at each merge checkpoint — git history is the full log, this is working memory.
- Never paste large code blocks into any .md file — point to file paths + line ranges.

## Token-efficiency habits during the session itself

- Point Claude Code at specific files/directories instead of asking it to "look
  through the whole repo."
- Batch related asks into one prompt turn instead of many small back-and-forths.
- Use `/compact` (or equivalent context-compaction command) once a working slice is
  committed, rather than carrying the whole build conversation forward.
- Prefer diffs/patches over "rewrite the whole file" once a file is mostly correct.
- Close the session (don't let it idle) once PROGRESS.md is updated — reopen fresh
  next time rather than keeping one long-running context alive.

## Team git model (4 independent Claude Code sessions)

- `main` stays always-demoable. Everyone branches per slice: `feat/ingest`,
  `feat/query-api`, `feat/chat-ui`, `feat/deploy-data`.
- Merge to main only at agreed checkpoints (roughly every 90 min–2h), not
  continuously. Continuous merging with 4 concurrent Claude Code sessions causes
  conflict churn that burns real time and tokens re-resolving.
- One "merge captain" (rotate if you like) owns resolving PROGRESS.md conflicts at
  each checkpoint — since it's the only file everyone touches, conflicts there are
  the main friction point.
- Each session should be pointed at its own slice's directories only
  ("work in `backend/ingest/` and don't touch `frontend/`") to avoid cross-editing.

## Reference

- `references/design-prompts.md` — ready-made prompts for generating the design
  brief (via Claude chat) before handing it to Claude Code to implement.
- `references/research-prompts.md` — ready-made prompts for the Phase -1 research
  pass (prior art, gap analysis, market sizing).
- `assets/CLAUDE.md.template` — drop into repo root as `CLAUDE.md`; Claude Code
  reads this automatically at the start of every session in that repo.
- `assets/PLAN.md.template`, `assets/DESIGN.md.template`, `assets/PROGRESS.md.template`,
  `assets/RESEARCH.md.template` — copy into repo root and fill in at kickoff.
