# Ripple Treasury Pulse — Weekly VP Briefing

## Context Frame

I'm VP of Marketing for Ripple Treasury, the corporate-treasury-management business line at Ripple (the BU built on the GTreasury acquisition — treasury workstation software for corporate finance teams: multi-bank cash visibility, payments, ERP integrations, forecasting). I joined four months ago and I'm running demand gen, content, and events for the BU.

Every week I'm trying to make sense of a pipeline tracker, a content calendar, an event slate, and feedback from the sales team — across systems that are still partially siloed from the acquisition. I don't need another dashboard. I need a synthesized VP-level briefing I can read in five minutes, act on, and use to brief my peers (and Kiersten / parent-co Marcomms) on what's happening in the Treasury BU this week.

The four files in `data/` are this week's inputs:

- `bu-pipeline.csv` — campaign-level demand gen: channel, leads, MQLs, opps, opp value, stage
- `content-calendar.csv` — content/asset pipeline: type, status, owner, due date, target persona (CFO / Treasurer / Controller)
- `event-slate.json` — upcoming events with audience, registrations, status, and which content asset is the supporting deck
- `sales-feedback.md` — note from the AE team lead summarizing what's resonating and what's not in the field

Some assets in the content calendar are referenced as decks in the event slate — cross-reference them.

## The Ask

Read all four files, then produce a single **Ripple Treasury Pulse** memo with these sections:

1. **Pipeline pacing** — Which campaigns/channels are over- and under-performing on MQL→opp conversion? What's the BU's total open opp value this week and is the mix healthy across persona (CFO / Treasurer / Controller)?
2. **Content & campaign performance** — Which assets are landing? Which are stuck (status = drafting/blocked) and at risk of missing event-tied deadlines? Flag any content that's behind owner or behind schedule.
3. **Sales feedback themes** — Summarize the 2–3 dominant themes from the AE note. For each, say: is marketing already addressing it (point to a campaign or asset), or is it a gap?
4. **Event readiness** — For each upcoming event in the next 30 days: registrations vs. target, deck/asset confirmed (cross-reference content calendar), and a green/yellow/red call. Call out any event missing a confirmed asset owner.
5. **Top 5 decisions for me this week** — The five things sitting on my desk where my call is needed. Prioritized. Each one should be a sentence: the decision, the context, and the recommendation.
6. **One-paragraph "brief my peers" summary** — Plain English, no jargon, that I could paste into a Slack DM to Kiersten or drop into a leadership readout.

## Why This Matters

I'm four months in. I'm still building my mental model of which campaigns and which content motions actually move the needle for the Treasury ICP. A weekly synthesized pulse — that I can rerun every Monday — does three things at once: it forces me to actually *read* the four trackers (instead of skimming), it gives me a peer-readable artifact, and it builds my own pattern recognition for the BU faster. The fastest way for a new VP to get smart is to get reps reading the same shape of briefing every week.

## Iteration Hooks

- After the first pass, ask Claude: "Which of these claims are you most confident in, and which are inferences from thin data?" — then have it tag each claim.
- Ask it to rewrite the "Top 5 decisions" section in the voice of a peer VP — punchier, no hedging.
- Push back on any item that feels like a tactical task and ask Claude to re-elevate it to a decision.

## Stretch Goals

- **Week-over-week delta memo (automation).** Save this week's pulse, then next week have Claude diff against it and produce a 1-pager of *only what changed* — new opps, content shipped, new sales themes, event status changes.
- Have Claude write a 4-line Slack note to the AE team lead acknowledging the feedback and naming the 1–2 things marketing is changing in response.
- Generate a 10-question "what I should be asking" list — questions Claude flags as gaps in the data I'm getting (e.g., no win/loss data, no segment-level pipeline, no MQL aging).
- Re-run the pulse with a real exported CSV/JSON from your actual systems and see what breaks — that's your tell for which trackers are clean and which need cleanup.
