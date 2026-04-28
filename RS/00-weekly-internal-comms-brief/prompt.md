# Weekly Internal Comms Pulse Brief

## Context

I'm Rachel Struxness, Director of Corporate Communications at Ripple, leading employee communications and internal events. Every week I'm prepping all-hands content, queueing exec announcements, planning internal events across SF / NYC / London / Singapore, and watching employee sentiment move in Slack. The synthesis across those four streams currently lives in my head — which means things slip: an exec ask misses its window, a sentiment theme bubbles for two weeks before a leader addresses it on stage, an event prep gap surfaces 48 hours before the event.

I want a Monday-morning pulse brief that pulls all of this into one operational view I can act on before my 10am staff meeting.

In the `data/` folder you'll find four files representing my real weekly inputs:

- `exec-announcement-pipeline.csv` — announcements queued from execs, with target dates, audiences, and draft status
- `all-hands-topic-queue.csv` — topics in the running for all-hands, with owners, priority, and last-covered date
- `employee-slack-signals.csv` — themes from employee Slack channels with sentiment and mention volume
- `upcoming-internal-events.json` — internal events on deck (offsites, AMAs, town halls, launches) with prep status

## The Ask

Read all four files and produce a **Week-Ahead Internal Comms Pulse Brief** with these sections:

1. **Week-Ahead Editorial Calendar** — Day-by-day view (Mon–Fri) of what's going out, to which audience, on which channel, with timezone-aware send windows for our 4 offices. Flag anything that needs a draft from me before it can ship.

2. **All-Hands Agenda Recommendations** — Top 3–5 topics for this week's all-hands, ranked. Justify each with a cross-reference: which Slack sentiment theme it addresses, which exec announcement it pairs with, or how long since it was last covered. Call out 1–2 topics I should *cut* from the queue.

3. **Sentiment Themes Execs Haven't Addressed** — Slack themes with rising mention volume or negative sentiment that don't yet map to a topic in the all-hands queue or a queued announcement. These are my comms gaps. For each, suggest which exec should address it and the right surface (all-hands, Slack post, town hall, written memo).

4. **Exec Announcement Queue — At Risk** — Announcements where target_date is within 7 days but draft_status is "not started" or "draft 1," or where audience prep hasn't happened. Rank by how exposed I am if it slips.

5. **Event Prep Gaps** — Upcoming events (next 14 days) where prep_status is behind. What's the single next action for each, and who owns it.

6. **The One Thing** — If I only do one thing today off this brief, what is it? One sentence.

Format the brief as clean markdown I could paste into a Notion doc or send to Kiersten.

## Why This Matters

Internal comms at Ripple is the connective tissue between what leadership is doing and what 900+ employees actually feel and believe about the company. When the four streams above stay siloed, employees hear about the Ripple Treasury launch from a press release before they hear it from Brad, sentiment about the London office expansion festers for three weeks, and an exec announcement misses the window where it would have actually landed. Synthesizing this in 10 minutes instead of two hours every Monday gives me back the time to do the part only I can do — the judgment calls and the writing.

## Iteration Hooks

- If the brief feels generic, push back: "What's the *non-obvious* connection across these files? What would a smart new hire miss?"
- Ask for a Kiersten-ready version vs. a my-staff-meeting version — different audiences, different framing
- Force a "what's at risk of being missed" cut — the brief should make me uncomfortable about at least one thing

## Stretch Goals

- **Automate it.** Schedule this as a recurring agent that runs every Monday at 7am, reads updated versions of these files from a Drive folder, and drops the brief into my inbox before my 10am staff meeting.
- **All-hands run-of-show generator.** Take the agenda recommendations and auto-draft a 30-minute all-hands run-of-show with timing, owner, and talking points per segment.
- **Slack intake → pipeline.** Build a flow where an exec DMs me a Slack message with `/announce` and it appends a row to `exec-announcement-pipeline.csv` with sensible defaults.
- **Sentiment-to-message draft.** For the top "execs haven't addressed" theme, generate a 150-word Slack post draft in Brad's voice that I can edit.
