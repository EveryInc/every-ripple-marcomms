# Marketing Ops Brief — Monday Morning Synthesis

## Context

I'm Lauren Vroom, VP of Marketing at Ripple, running corporate marketing — brand design, content, video/photo, campaigns, and the program management that holds it all together. Every week I'm staring at five production trackers, a campaign calendar, stakeholder requests from across the company (product, partnerships, comms, exec), and a creative team that needs me unblocking things — not status-reporting them. By the time I've read everything, it's Tuesday and I haven't actually decided anything.

I want a Monday-morning brief I can read in five minutes that tells me what's on fire, what only I can unblock, and where to point my team this week.

In `data/` you'll find:
- `creative-production-tracker.csv` — every active project across video, print, web, and event (owner, status, due date, blocker)
- `brand-campaign-calendar.csv` — Q2 brand campaigns with launch dates, channel mix, asset readiness %, and current status
- `stakeholder-requests.json` — incoming asks from other teams (some of which map to projects already in the production tracker — flag those)
- `team-capacity-snapshot.md` — who's at what % capacity by function (design, content, video, PM)

## The Ask

Read all four files and produce a Monday-morning VP brief with the following sections:

1. **Production RAG Summary** — A single table by discipline (Brand Design / Content / Video & Photo / Campaigns / PMO) showing how many projects are Green, Amber, Red. One sentence per discipline on the dominant theme.

2. **Top 5 Decisions I Owe the Team This Week** — Specific blockers or asks from the data where my call is the gating step. Format: *Decision needed → Project/campaign → Who's waiting → Cost of waiting another week.* Rank by leverage (what unblocks the most).

3. **Stakeholder Request Triage** — All inbound requests grouped into: *Already-In-Flight* (maps to an existing project — surface the match), *Accept* (capacity exists, deadline reasonable), *Negotiate* (deadline or scope needs work), *Decline / Defer* (no capacity or off-strategy). One line of reasoning each.

4. **Campaign Risk Register** — Of the active brand campaigns, which are at risk of slipping launch and why. Tie each risk back to a specific tracker row or capacity gap so I can see the chain of causation.

5. **Recommended Week-Ahead Focus** — In 3 bullets, what should I personally spend my time on this week, what should I delegate, and what should I explicitly let drop. Be opinionated.

## Why This Matters

I lead the team that makes Ripple look and sound like Ripple — across the XRPL launch narrative, Swell, the Treasury launch, and every regional campaign. If I'm spending Monday compiling status, I'm not spending it leading. This brief is the difference between reactive program management and actually steering my org.

## Iteration Hooks

- "Cut the brief in half — give me only the things that need a VP, not a coordinator."
- "Reformat sections 1 and 4 as a single Slack post for #marketing-leads — under 200 words."
- "Add a column to the decisions section: which of these can I delegate to a lead instead of owning myself?"

## Stretch Goals

- Generate a 1-slide exec summary (text only, slide-shaped) I can paste into Kiersten's leadership review
- Produce a "what I'd say in standup" 60-second talk track for my Tuesday leads sync
- Write a Claude CoWork script that re-runs this brief every Monday at 7am — I drop new CSVs into `data/` and the brief regenerates
- Add an "escalation note" — draft the Slack DM I'd send to the CMO about the single biggest risk this week, in my voice
