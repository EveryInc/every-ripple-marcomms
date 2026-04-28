# Three-Principal Daily Brief

## Context

I'm Amanda, Senior Executive Assistant at Ripple supporting three executives across two organizations:

- **Kiersten Hollars** — SVP, Corporate Marketing & Communications
- **Mariel Kelley** — SVP, People & Places
- **Lara Owen** — VP, Places (reports into Mariel)

Every morning I'm reconciling three calendars, three inboxes, three sets of aging action items, and travel that overlaps in unhelpful ways (Kiersten and Mariel both in NYC next week; Lara routing through London on a real-estate trip). I'm the human glue between Marcomms and People/Places — board prep cycles on one side, headcount approvals and office decisions on the other. The pain isn't any single one — it's the context switch. By 9am I've usually re-read the same Slack thread twice because I forgot whose ask it was.

I want to stop reconstructing the picture every morning and start the day with one document that tells me, per principal: what's happening, what needs them, what needs *me*, and what's at risk.

In `data/` you'll find:

- `calendars.csv` — next 48h of meetings across all three principals
- `inbox-action-items.csv` — asks landing in each principal's inbox/Slack with age and urgency
- `travel-itineraries.json` — upcoming trips with segments and statuses
- `open-requests-tracker.csv` — things people are waiting on (briefing docs, approvals, intros, etc.) with due dates

## The Ask

Read the four files in `data/` and produce a **Three-Principal Daily Brief** for today (Tuesday). Structure it as a single Markdown document with these sections:

1. **Top of the Morning — What Needs Attention First**
   - 3–5 bullets across all principals: scheduling conflicts, decisions blocked on me or them, anything aging past 5 days, travel issues. Ordered by what blows up first if ignored.

2. **Per-Principal Daily Brief** (one section each: Kiersten, Mariel, Lara)
   - **Today's calendar** — meetings with prep status flagged (ready / missing brief / no agenda)
   - **Inbox needs you** — top 3 action items by urgency × age, with a one-line "what they're asking"
   - **You owe somebody** — open requests where this principal is the bottleneck
   - **Heads up** — travel changes, VIP meetings tomorrow, anything sensitive (board, exec offsite, RIF, lease)

3. **Cross-Principal Flags**
   - Conflicts where two principals need me in the same window
   - Travel overlap (same city, same dates — opportunity or collision?)
   - Requests that touch more than one of them (e.g., a Marcomms ask routing through People)

4. **Aging Asks — Escalation List**
   - Everything in `open-requests-tracker.csv` or `inbox-action-items.csv` older than 5 days, grouped by principal, with my recommended next move (nudge / escalate / kill / I handle it)

5. **Travel & Logistics — Next 14 Days**
   - One row per trip with status, gaps (no hotel, no ground transport, visa pending), and which principal's EA peer I need to coordinate with

Keep it skimmable. An SVP should be able to read their own section in 60 seconds. Use bold for things that need a decision today.

## Why This Matters

Three principals across two orgs means I'm the only person with the full picture, and the picture lives in my head. When I'm out, things slip. When I'm in, I spend the first 45 minutes of every day rebuilding context that I already had yesterday. A reliable morning brief means I start the day acting on the picture instead of reconstructing it — and my execs get a 60-second read of their own day before their first meeting.

## Iteration Hooks

- After the first pass, ask me which sections are too long. Kiersten wants two bullets; Mariel reads everything; Lara wants travel up top.
- Try a tighter format: a single "decision needed today" callout box at the very top, then everything else.
- Add a confidence/uncertainty marker — if you're inferring urgency from sparse data, say so. I'd rather you flag "unclear" than guess wrong.

## Stretch Goals

- **Conflict radar:** scan the next 14 days of calendars and surface any window where two of my principals need me simultaneously, or where a meeting on one calendar should pull in another (e.g., a Marcomms board prep that Mariel should weigh in on).
- **Friday pre-mortem:** same data, different lens — end-of-week rollup of what slipped, what's coming Monday, and what each principal owes someone external.
- **Run this every morning at 7am.** Show me how to schedule this so a fresh brief is sitting in my folder before I open my laptop.
- **Per-principal output styles:** generate three separate one-pagers (one per exec) in addition to the master brief, each in that exec's preferred format.
