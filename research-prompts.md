# Research Prompts (Phase -1, 15 min hard stop)

Use with web_search enabled in Claude chat. Goal: `RESEARCH.md`, under 40 lines.

---

## Prompt 1 — Prior art

```
Problem statement: [PASTE PROBLEM STATEMENT]

Search for 3-5 existing products/tools/open-source projects that solve something
adjacent to this. For each: name, one-line what it does, one-line what it's
missing relative to this specific problem statement's framing. Prioritize recent
(last 12 months) and well-known players over obscure ones.
```

## Prompt 2 — Gap and "why"

```
Based on the prior art above: what's the specific gap none of them close for
[problem statement]? Then reason about WHY that gap likely exists — technical
constraint, cost structure, incentive misalignment, or just underexplored.
Be honest if you're not sure; a genuine "probably underexplored, no strong
technical blocker" is more credible than a forced justification.
```

## Prompt 3 — Market / buyer

```
For a tool that closes this gap: who's the buyer (name a persona/role, not just
"companies")? Give a rough order-of-magnitude market size reasoning in 2-3
sentences — don't build a TAM/SAM/SOM model, just a plausible number and how
you'd defend it if a judge asks.
```

## Prompt 4 — Differentiation one-liner

```
Combine the above into one sentence I can open my pitch with: "[Problem] is
usually solved by [status quo], but that fails at [gap], because [why] — we
built [product] for [buyer]."
```
