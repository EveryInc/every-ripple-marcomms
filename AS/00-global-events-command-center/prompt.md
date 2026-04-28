# Global Events Command Center — Monday Morning Brief

## Context

I'm Senior Director of Global Events at Ripple. I run field marketing, our flagship corporate event (Swell), regional summits across APAC/EMEA/Americas, third-party sponsorships at the big industry shows (Money 20/20, Sibos, Consensus), and the VIP dinners that orbit all of them. I report to Kiersten Hollars, our CMO.

Every Monday I'm trying to hold six events at six different stages in my head — one is two weeks out and the run-of-show is shaky, one is two months out and the sponsorship pipeline isn't closing, one is a sponsorship booth where I haven't locked the speaker, and the VIP dinner the night before Sibos has a seat count problem nobody has told me about yet. I don't need a run-of-show. I need a portfolio view that tells me what's on fire and what decision I owe somebody this week.

In `data/` I have:
- `event-portfolio.csv` — every event in flight: name, region, date, stage, attendees target, registrations to date, budget status, owner
- `sponsorship-pipeline.csv` — sponsor deals across all events: sponsor, event, package, status, owner, value band, last touch
- `vip-guest-list.csv` — named VIPs (role/firm — no real names), event, RSVP status, dinner seat assignment, travel status
- `speaker-tracker.json` — speakers per event, confirmation status, topic, travel confirmed yes/no

## The Ask

Read the four files and give me a single Monday morning brief with:

1. **Portfolio RAG status** — every event in one table with a Red/Amber/Green call, the one-line reason, and days-until-event. Don't just echo the stage column; reason from registrations vs. target, budget status, sponsorship gap, VIP gaps, and speaker holes.
2. **Top 5 decisions I need to make this week** — ranked. Each one should name the event, the decision, the dollar or relationship stakes, and who I need to loop in (Kiersten? Comms? Legal?).
3. **Sponsorship deals at risk** — any deal in the pipeline where the close date is inside 30 days and the status isn't "Signed" or "Verbal Yes," sorted by value band. Flag any deal that hasn't had a touch in 14+ days.
4. **VIP guest list gaps** — for each event with a VIP dinner, show: dinner seats filled vs. capacity, count of VIPs whose RSVP is still "Pending" inside 21 days of the event, and any VIP whose travel isn't confirmed.
5. **Speaker confirmation tracker** — every event with at least one unconfirmed speaker or unconfirmed speaker travel, ranked by event proximity.
6. **One-paragraph executive summary I can paste into a Slack DM to Kiersten** — what's healthy, what's at risk, what I'm asking her to weigh in on.

## Why This Matters

I'm running a portfolio that can't be held in one person's head reliably, and the cost of missing something is high — a sponsor deal slipping kills a quarter, a VIP RSVP gap embarrasses us in front of the people we most want to court, an unconfirmed speaker two weeks out is a fire drill across three teams. If I can spend ten minutes on Monday and walk into Kiersten's office knowing exactly what's at risk and exactly what I'm asking her to decide, I run my function instead of reacting to it. This is the artifact I want to produce every Monday.

## Iteration Hooks

- "Re-rank the top decisions by stakes — dollar value of the sponsorship pipeline at risk, then VIP relationship risk, then speaker risk."
- "Now show only events in the next 45 days. Anything beyond that goes in a separate 'on the horizon' section."
- "For any event flagged Red, draft the two questions I should be asking the event owner in our 1:1 this week."

## Stretch Goals

- **Monday brief automation:** turn the executive summary into a templated markdown file I can run every Monday — so I just refresh the four data files and re-run the prompt.
- **Sponsor health roll-up:** for every sponsor that appears across multiple events, show total committed dollars, owner, and status across all of them in one row.
- **VIP journey view:** pick any one VIP from the guest list and show me every Ripple event they're invited to in the next 90 days, plus their dinner and travel status across all of them.
- **Risk scoring rubric:** ask Claude to propose a transparent rubric for how Red/Amber/Green is computed so I can defend the calls to Kiersten and the event owners.
