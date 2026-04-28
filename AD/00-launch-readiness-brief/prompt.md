# Launch Readiness Brief

## Context

I'm Amy, Communications Director at Ripple. I own product communications for two portfolios — **Rail** (our stablecoin payments platform) and **Ripple** (the broader cross-border payments products including RippleNet and custody). Every major launch in either product line lands on me to stitch together the narrative arc: PM roadmap updates, draft press releases, analyst pre-briefing notes, press coverage already in-market, and whatever competitors are doing that could collide with our news window.

We have a Rail launch coming in 5 business days — the **Mexico Corridor expansion**, our second LATAM market for Rail's stablecoin settlement. I report to Stacey Ngo (VP, Comms) and she'll want a brief by EOD Friday so she can walk into Monday's exec sync with a clear ask. I've put four files in `data/` that I want you to read across:

- `launch-checklist.json` — the PM team's launch readiness tracker for the Mexico Corridor (milestones, owners, status, draft assets)
- `press-coverage-tracker.csv` — last 14 days of press hits on Rail, Ripple, and adjacent stablecoin/cross-border stories (publication, headline, sentiment, angle)
- `analyst-prebrief-notes.md` — written notes from pre-briefings I gave to Forrester and Aite-Novarica analysts last week, including their pushback and concerns
- `competitor-moves.csv` — recent announcements from Stripe, Circle, Visa, and Stellar in the stablecoin / cross-border payments space

These files cross-reference each other. A competitor announcement in `competitor-moves.csv` may already be showing up in `press-coverage-tracker.csv` and may have come up in an analyst pre-brief. I want you to find those connections — that's where the narrative risk lives.

## The Ask

Read every file in `data/` and produce a `launch-readiness-brief.md` for me with these sections, in this order:

1. **Launch readiness top-line.** One Green / Yellow / Red status for the Mexico Corridor launch overall, plus one-line status for each major workstream (product, press, analyst, competitive). One sentence each on why.
2. **Narrative risks, with sources.** Pull from all four files. For each risk, cite which sources surface it (e.g., "Forrester pre-brief + Stripe announcement + TechCrunch coverage all point at the same differentiation gap"). Rank by how likely it is to derail the launch news cycle.
3. **Decisions needed from Stacey this week.** Specific calls leadership has to make before the embargo lifts. For each: the decision, the proposed option, the cost of delay, and which source surfaced the need.
4. **Press-collision watch.** Anything in `competitor-moves.csv` happening within 72 hours of our launch window that could steal the news cycle, plus suggested counter-positioning.
5. **Dual-product narrative check.** A 2-3 sentence pass on whether the Mexico Corridor messaging conflicts with or reinforces existing Ripple (XRP / RippleNet / custody) positioning. Where's the audience confusion risk?
6. **Exec summary paragraph.** A 6-10 line plain-prose paragraph I can drop into a Slack DM to Stacey or paste into the Monday leadership note. No bullets, executive-readable, decision-needed first.

## Why This Matters

This is the brief Stacey makes resourcing and embargo-strategy calls from. If I miss a cross-reference — e.g., the analyst flagged a positioning gap on Tuesday, the same gap shows up in this week's press coverage, and a competitor just announced something that lands in the gap — we walk into Monday unprepared, lose narrative control of the launch, and the press cycle defines us instead of us defining it. The synthesis IS the value. Anyone can list the four sources separately. The job is to find the three-source story that nobody noticed yet.

## Iteration Hooks

- Change the "narrative risk" threshold. Default is "surfaced in 2+ sources OR raised by a tier-1 analyst/publication." Try "surfaced in 3+ sources" and see what falls off.
- Re-rank the brief by audience. Default is for Stacey (VP, Comms). Try a CEO-readable version (top-line only, decision-first, ~3 sentences) and a PM-team version (more product detail, less narrative).
- Adjust the time horizon. Default is T-minus 5 business days. Try T-minus 10 to see what would be different (more time for analyst follow-up, less for press shaping).

## Stretch Goals

1. **Make it re-runnable.** Turn this into a script (`launch-brief.md` or a small wrapper) I can run for any future Rail or Ripple launch by dropping fresh files into `data/`. Document the inputs it expects so a colleague could use it.
2. **Press-collision early-warning.** Add a dedicated section that scans `competitor-moves.csv` and flags any announcement happening within 72 hours of the launch date as a HIGH/MEDIUM/LOW collision risk, with suggested counter-positioning for each.
3. **Action-items CSV.** Generate `launch-actions.csv` with columns `owner, action, due_date, source, priority` pulling from decisions needed, narrative risks, and the launch checklist. I should be able to paste it into a project tracker and have a real punch list.
4. **Dual-product narrative diff.** A second pass that explicitly compares Rail's positioning against the existing Ripple (XRP/RippleNet/custody) narrative — where they align, where they conflict, where audiences will get confused. Output 3-5 proposed positioning fixes ranked by impact.
