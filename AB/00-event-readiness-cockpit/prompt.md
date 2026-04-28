# Event Readiness Cockpit

## Context

I'm Ashley, Senior Internal Events Specialist at Ripple. I own all of Ripple's internal events — company all-hands, leadership offsites, team summits, ERG events, regional gatherings, kickoffs. Every event runs the same way: a different stakeholder set (HR, exec staff, ERG leads, regional managers), the same scattered set of sources (vendor confirmations, AV checklists, run-of-show, RSVP rosters, BEOs from catering, exec asks landing in Slack the night before), and the same T-minus 3 days panic where I'm the only person who can see what could blow up.

Right now I'm three days out from the **Q2 Ripple Leadership Offsite** (May 1, San Francisco — ~80 attendees, exec staff + senior leadership + ERG co-chairs). I need to walk into Rachel's office tomorrow morning with a clean go/no-go briefing, and I need it to surface the cross-references — the things that are only a problem because two sources disagree.

I've put five real-world-shaped files in `data/`:

- `run-of-show.md` — the agenda for the offsite (sessions, owners, AV needs, catering breaks)
- `vendor-confirmations.csv` — confirmed vendors (venue, AV, catering, photographer, transport, etc.) with status, contact, and what they've committed to deliver
- `av-checklist.csv` — AV equipment and setup checklist by session/room
- `rsvp-roster.csv` — RSVP status by attendee, including dietary restrictions and accessibility needs
- `slack-exec-asks.md` — this week's Slack thread where exec staff and the CHRO have been dropping last-minute asks and changes

These sources cross-reference each other (a vendor confirmation should match a line on the run-of-show; an exec ask in Slack might require a change to the AV checklist or BEO that hasn't been made yet). The synthesis is the value.

## The Ask

Read every file in `data/` and produce a `t-minus-3-briefing.md` for me with these sections, in this order:

1. **Top-line go/no-go.** Green / Yellow / Red overall, with a one-paragraph rationale. Then a small RAG roll-up by workstream: Venue & AV, Catering, Attendees, Run-of-Show, Exec/Stakeholder.
2. **Risks & cross-source conflicts.** The things that are only a problem because two sources disagree, or because a Slack ask hasn't been propagated into the AV checklist / BEO / run-of-show yet. For each: what the conflict is, which files it spans, the impact if not resolved, and the decision/owner needed.
3. **Decisions needed before EOD today.** Specific decisions I need from Rachel, the exec sponsor, or a vendor today — with the proposed option and cost of delay if it slips to tomorrow.
4. **Capacity & attendee hot-spots.** Anything unusual in the RSVP roster — accessibility needs not yet reflected in the venue/AV setup, dietary restrictions catering hasn't accounted for, no-show risk among speakers, ERG co-chairs not yet confirmed.
5. **Same-day action list.** A flat numbered list of the next 24 hours of actions, in priority order, each with owner, deadline, and the source file that triggered it. This is what I'll work from when I sit down at my desk tomorrow morning.
6. **Briefing block for Rachel.** A 6-10 line plain-prose paragraph I can paste into Slack or read aloud in our 1:1 tomorrow. Executive-readable. No bullets, no jargon. Includes the go/no-go call, the top 2 risks, and the top 2 decisions needed.

## Why This Matters

Rachel and the exec sponsor make resourcing and last-minute calls based on what I tell them three days out. If I miss a cross-reference — like a CHRO Slack ask that requires an AV change that nobody's added to the checklist yet, or a vendor confirmation that doesn't match the time block on the run-of-show — we either ship a broken event experience in front of senior leadership, or we burn a vendor relationship by calling in a panic same-day. The synthesis IS the value. Anyone can read one file. The job is connecting them.

## Iteration Hooks

- **Adjust the risk threshold.** Default flags any cross-source conflict and any item below 80% readiness. Try tightening to "blocking conflicts only" for an exec audience, or loosening to "anything I should know" for my own pre-walkthrough.
- **Re-group the briefing.** Default is by workstream. Try grouping by owner (who needs to do what), or by venue location/room (so the day-of walkthrough flows physically). Tell me which view a day-of stakeholder would find more actionable.
- **Tighten the briefing block.** Re-write the Rachel paragraph for a 30-second hallway readout (~2 sentences) vs. the default 6-10 line version, and a longer 15-line version if the exec sponsor wants more detail.

## Stretch Goals

If I finish early, I want to try:

1. **Make it re-runnable for the next event.** Turn this into a re-usable cockpit I can point at *any* event — all-hands, ERG summit, holiday party — by dropping fresh files into `data/`. Document the file naming convention it expects, and what it should do gracefully if a file is missing (e.g., no Slack thread yet for a small event).
2. **Same-day action list as a CSV.** Generate `t-minus-3-actions.csv` with columns `priority, owner, action, deadline, source_file, blocker_if_skipped` so I can paste straight into my event tracker and assign in one shot.
3. **Slack-ready exec update.** Add a final section that outputs a copy-pasteable Slack block — RAG indicator, top 3 risks, decisions needed — under 1,500 characters with appropriate emoji. One block I can drop into the #q2-offsite-prep channel and the exec sponsor channel.
4. **Post-event debrief mode.** Add a `--mode debrief` switch that flips the same cockpit into a post-event readout — same input files plus a `survey-responses.csv` and `budget-actuals.csv` — and outputs what worked, what to change for the next event, and a recommendations memo for Rachel. Same files, different lens.
