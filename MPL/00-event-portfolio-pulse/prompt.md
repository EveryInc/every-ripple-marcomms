# Event Portfolio Pulse

## Context

I'm Maggie, Senior Global Event Marketing Manager at Ripple. I own most of our external events — Swell (our flagship annual customer/partner conference), industry tradeshows (Sibos, Money 20/20, Consensus, Token2049), partner sponsorships, VIP customer dinners, and exec speaking slots at industry events. At any given moment I'm running 3-5 concurrent events, each with its own sponsorship contract, vendor confirmations, exec calendar, booth logistics, speaker prep, BD pre-event target lists, and lead capture flow.

Every Monday I sit down with my manager Andrea (Senior Director, Global Events) and have to answer one question: "what's at risk this week across all our in-flight events?" Today that means I spend half my morning cross-referencing a sponsorship deliverables tracker, a vendor email thread, the exec EAs' speaking calendar, BD's pre-event target lists, and a folder of speaker prep docs. The data lives in 4+ places, the formats don't match, and the cross-event view ("Sibos and Money 20/20 are both leaning on the CFO the same week") only exists in my head.

I've put four real-shaped files in `data/`, covering four concurrent events: **Swell** (Ripple's flagship), **Sibos**, **Money 20/20**, and **Consensus**:

- `sponsorship-deliverables.csv` — every sponsorship deliverable across all four events (event, deliverable, vendor, due_date, status, owner, $cost)
- `vendor-confirmations.csv` — vendor-side confirmation status for each deliverable (vendor, deliverable, contract_signed, payment_status, last_contact, notes)
- `exec-speaking-calendar.json` — exec speaking commitments (CEO, CFO, CTO, SVP Marketing) across all four events with prep status, run-of-show lock, and EA contact
- `bd-vip-targets.csv` — BD's pre-event target lists per event (event, account, contact, title, target_meeting_type, status, owner)
- `speaker-prep-status.md` — written notes from the speaker-prep workstream lead on where each exec is in their prep cycle

These sources cross-reference each other — a sponsorship deliverable points at a vendor confirmation; an exec speaking slot appears in both the calendar and the prep doc; a VIP on the BD target list maps to a sponsored VIP dinner. I need you to read across all of them.

## The Ask

Read every file in `data/` and produce a `monday-pulse.md` for me with these sections, in this order:

1. **Portfolio RAG roll-up.** One Red / Yellow / Green status per event (Swell, Sibos, Money 20/20, Consensus), with a one-sentence "why" for each. Sort with the soonest-event first.
2. **Top 5 risks across the portfolio, ranked.** Each risk names the event, what's at stake, the source files it pulls from, days-to-event, and the suggested owner. If a single event has multiple compounding risks (vendor + speaker + BD), call that out as an escalation.
3. **Decisions Andrea owns this week.** Specific calls Andrea needs to make, with the proposed option and the cost of delay. Things like: approve the over-budget VIP dinner, swap a speaker, kill a sponsorship asset that's not going to land in time.
4. **Cross-event collisions.** Anywhere two events compete for the same exec, the same vendor, or the same week of BD bandwidth. Flag the calendar conflicts explicitly.
5. **Lead-capture & BD readiness.** Per event, are we set up to capture leads at the booth (badge scanner confirmed?), and does BD have confirmed exec-meeting slots for their top VIP targets?
6. **Andrea-ready paragraph.** A 6-10 line plain-prose paragraph I can paste directly into Slack to Andrea before our 1:1. No bullets, no jargon — exec-readable, "here's what I need from you this week."

## Why This Matters

Andrea makes resourcing, escalation, and exec-time-allocation calls on Monday morning based on what I bring her. If I miss a cross-reference — say, the badge scanner for Sibos is unconfirmed (vendor file), the CFO's Sibos keynote has no run-of-show locked (speaker prep + exec calendar), AND BD has 12 VIPs targeted for that same event with no confirmed meeting slots (BD targets) — that's not three small problems, that's one event that is about to ship cold. Andrea needs to know to escalate now, not Thursday. The synthesis IS the value. Anyone can list the events.

## Iteration Hooks

- Change the "at-risk" rule. Default is "any deliverable with status != Confirmed within 14 days of event OR exec speaking slot with no run-of-show within 10 days OR vendor with payment_status = Outstanding." Try tighter (10 days / 7 days) and see what flips Red.
- Re-group the briefing. Default groups by event. Try grouping by exec (CEO load this week, CFO load this week, CTO load this week) and tell me whether that view is more actionable for Andrea.
- Adjust the audience. Re-write the Andrea paragraph for the CMO instead — tighter, top-line only, dollar figures, pipeline-impact framing.

## Stretch Goals

1. **Make it re-runnable.** Turn this into something I run every Monday morning by dropping fresh CSV/JSON exports into `data/`. Document exactly what each input file should contain so my coordinator can refresh the data without me.
2. **Per-event T-minus brief.** A single-event view I can pull on demand. Input: event name (Swell, Sibos, Money 20/20, Consensus). Output: T-minus countdown, deliverables outstanding, exec prep status, BD readiness, go/no-go recommendation. Should work for any of the four events in the portfolio.
3. **Slack-ready Andrea block.** A copy-pasteable Slack summary under 1,500 characters with emoji indicators (🔴🟡🟢) — RAG by event, top 3 risks, decisions Andrea owns this week. This is what I actually send before our 1:1.
4. **Sponsorship ROI side-by-side (post-event view).** Add a section that, given a `post-event-roi/` folder with lead-capture exports and BD follow-up notes, produces a comparison across two completed events (Money 20/20 vs. Sibos) on cost-per-qualified-lead, exec-meeting yield, and pipeline-influenced $. Output a renew/cut recommendation per sponsorship line item for next year's budget cycle.
