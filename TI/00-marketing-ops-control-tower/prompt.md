# Marketing Ops Control Tower

## Context

I'm Tessa, Director of Marketing Strategy and Operations at Ripple. I run program and project management across marketing AND design — which means every week I'm pulling status from project trackers, design queues, campaign launch checklists, and team standups into a readout that the marcomms leadership team can actually act on. Doing it manually eats 3+ hours every Friday, and by the time I'm done copy-pasting, the data is half-stale and the "so what" only lives in my head.

I've put four real-world-shaped files in `data/`:

- `marketing-projects.csv` — active marketing projects (project, owner, team, status, due, blocker, dependency)
- `design-queue.csv` — open design requests (request, requester, type, status, due, designer)
- `campaign-launches.csv` — in-flight campaign launches (campaign, launch_date, readiness_pct, owner, blockers)
- `team-standup-notes.md` — this week's written standup notes from 3-4 team leads

These sources cross-reference each other (a campaign launch points at a design-queue item; a standup note mentions a blocked project). I want you to read across all of them.

## The Ask

Read every file in `data/` and produce a `friday-readout.md` for me with these sections, in this order:

1. **Top-line RAG roll-up.** One Red / Yellow / Green status per major workstream (campaigns, design, brand, regional). One sentence each on why.
2. **Blocked & At-Risk items, grouped by owner.** Pull from all four sources. If the same project shows up in multiple sources, merge it and cite both. Flag anything blocked >5 business days as escalation-worthy.
3. **Decisions needed this week.** Specific decisions the marcomms leadership team needs to make, with the proposed option and the cost of delay.
4. **Capacity hot-spots.** Owners or teams with too many concurrent in-flight items, or a designer with multiple "due this week" requests.
5. **Week's trend.** What slipped, what unblocked, what's newly at risk.
6. **Exec readout text.** A 6-10 line plain-prose paragraph I can paste directly into the Monday leadership note. No bullets, no jargon, executive-readable.

## Why This Matters

The marcomms leadership team makes resourcing and prioritization calls on Monday morning based on the readout I send Friday afternoon. If I miss a cross-reference (e.g., a campaign launch is at risk because a design queue item is blocked, because a contractor is on PTO — three layers across three files), they make the wrong call and we either ship something half-baked or pull a team off something that was actually on track. The synthesis IS the value. Anyone can list the projects.

## Iteration Hooks

- Change the "at-risk" rule. Default is "blocked >5 business days OR readiness <70% within 7 days of launch." Try "blocked >3 days OR readiness <80%" and see what flips.
- Re-group the readout. Default is by workstream. Try grouping by owner, or by region (US / EMEA / APAC), and tell me which view leadership would find more actionable.
- Tighten the exec paragraph. Re-write it for a CEO reader (top-line only, ~3 sentences) vs. a marcomms-leadership reader (the default).

## Stretch Goals

1. **Make it re-runnable.** Turn this into a script (`weekly-readout.md` or a small bash + Claude wrapper) I can run every Friday by dropping fresh CSVs into `data/`. Document the inputs it expects.
2. **Slack-ready exec block.** Add a final section that outputs a copy-pasteable Slack summary — RAG, top 3 blockers, decisions needed — under 1,500 characters with appropriate emoji indicators.
3. **Action-items CSV.** Generate `action-items.csv` with columns `owner, item, due_date, source_file, priority` that I can paste straight into Asana as new tasks. Pull from blockers, decisions needed, and capacity hot-spots.
4. **Trend memory.** If `last-week-readout.md` exists in the folder, diff against it and call out week-over-week movement explicitly ("Swell launch: yellow → red", "Brand refresh: unblocked, now green").
