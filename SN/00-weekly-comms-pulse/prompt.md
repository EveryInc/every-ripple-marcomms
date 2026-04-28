# Weekly Comms Pulse

## Context

I'm Stacey Ngo, VP of Communications at Ripple. I run corporate and product PR, our XRP community comms, and executive social (Brad Garlinghouse, Monica Long, and a handful of other exec voices). Every Monday I need to walk into our comms standup with a clear point of view on three things: what the press is saying about us, what the XRP community is reacting to, and how our exec social posts are landing — and where those three surfaces are reinforcing each other or pulling apart.

Right now this is a manual stitch-together: a Cision export of press hits, a screenshot folder of XRPL Twitter / Reddit / Discord signals, and whatever I can scroll through on Brad's and Monica's accounts. By the time I've synthesized it I've burned the morning, and reactive moments are already late.

I'm dropping three files in `data/`:
- `press-hits.csv` — last 7 days of corporate and product press coverage with outlet, journalist, sentiment, urgency
- `community-signals.json` — XRPL / crypto Twitter / Reddit signals with reach, sentiment, and theme
- `exec-social.csv` — what our execs posted, engagement, and tone

## The Ask

Read all three files and produce a **Weekly Comms Pulse brief** with these sections:

1. **Top 3 narratives this week** — What threads are showing up across press, community, AND exec social? Cross-reference them. If "regulatory clarity" is in 4 press hits and a viral community thread, call it out as a converged narrative.
2. **Needs a response today** — Specific items that are hot: a hostile reporter, a community misread, an exec post that's getting weird traction. For each, tell me who owns it (PR lead, community lead, exec comms lead) and a recommended next move.
3. **Who to brief** — Which execs should I proactively prep, and on what? E.g., "Brad has a Bloomberg interview Wed — brief him on the ODL Latam press momentum and the community pushback on the X feature."
4. **Quiet wins** — Positive coverage or community moments that didn't get amplified by exec social. Flag the gap.
5. **One thing I'd miss** — Something non-obvious from cross-referencing the three sources. The kind of insight that justifies this exercise vs. just reading each feed separately.

Keep it tight. I read this on the way to standup. Markdown, scannable, no fluff.

## Why This Matters

This is the brief I should be writing every Monday but never have time to. If Claude can produce a defensible first draft in under two minutes, I get my morning back AND we stop catching reactive moments late. The PR team, community team, and exec social team all currently work from their own feeds — this is the connective tissue.

## Iteration Hooks

- After the first pass, ask Claude to **re-rank "Needs a response today" by reputational risk** — not just urgency.
- Ask it to **rewrite the brief in Kiersten's voice** (my manager, CCO) so I can forward it up without retouching.
- Ask it to flag any **contradictions between exec social tone and press sentiment** — those are the dangerous ones.

## Stretch Goals

- **Make it Monday-recurring:** wrap the prompt in a Claude CoWork script and schedule it to run every Monday at 7am, dropping the brief into a Slack DM or email.
- **Add an exec talking-points mode:** given a specific upcoming press hit or earnings call, generate 3 bullets for Brad/Monica based on the week's pulse.
- **Add a "narrative drift" check:** compare this week's top 3 narratives to last week's brief (saved alongside) and flag what's shifted.
- **Plug in a real source:** swap synthetic CSVs for a Cision export + a saved X search + an exec social CSV and re-run.

