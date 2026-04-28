# Fintech Growth Pulse

## Context

I'm Binita, Senior Manager of Growth Marketing at Ripple. I run demand gen for the **fintech segment** — banks, payment processors, neobanks, and embedded-finance companies — across our payments products (Ripple Payments, RLUSD stablecoin, Ripple Custody). My week is a perpetual reconciliation across four systems that don't talk to each other:

- Campaign performance (HubSpot + ad platforms)
- SDR pipeline notes (Salesforce + Slack chatter from the SDR team)
- Website + content engagement (GA + webinar tools like ON24)
- PMM/product launch context my product marketing peers throw over the wall

Every Monday morning I have a 1:1 with my manager Polina, and she wants the "so what" — what's pulling pipe, where the funnel is leaking, which fintech ICPs are heating up, and what we should do this week. Right now that synthesis lives in my head and a half-finished Google Doc until late Sunday night. I want a tool that does the join for me.

I've put four real-world-shaped files in `data/`:

- `campaigns.csv` — active fintech-segment campaigns with spend, MQLs, SQLs, CPL, pipeline $, status
- `pipeline-accounts.csv` — top fintech ICPs in active pipeline with stage, intent score, last touch, owner
- `sdr-slack.md` — this past week's chatter from the SDR Slack channel (#fintech-pipeline) about lead quality, hot accounts, blockers
- `web-content-engagement.csv` — top-performing pages, webinars, gated assets this week (sessions, conversions, source campaign)
- `pmm-launch-context.md` — PMM brief on what's launching this quarter for the fintech segment, key messages, supporting assets

These cross-reference each other (a campaign in `campaigns.csv` is mentioned by name in the SDR Slack thread; an at-risk account shows up in both Slack and the pipeline file; a webinar in `web-content-engagement.csv` ties to a campaign launch in the PMM brief). I want you to read across all of them.

## The Ask

Read every file in `data/` and produce a `monday-growth-brief.md` for me with these sections, in this order:

1. **Headline.** One sentence. What's the single most important thing Polina needs to know this week about fintech-segment growth.
2. **Funnel snapshot.** A small table — by campaign — showing spend, MQLs, SQLs, MQL→SQL conversion %, CPL, and pipeline $ generated. Sort by pipeline $ descending. Flag conversion rates that are notably above or below the segment average.
3. **What's working.** Top 2-3 campaigns or content assets pulling real pipe. Cite the cross-references — if SDRs are saying good things in Slack about leads from a campaign, name that. If a webinar is converting attendees to SQLs above average, say so.
4. **What's leaking.** Campaigns where top-of-funnel is strong but mid-funnel is broken (high MQLs, low SQL conversion). Pull from SDR Slack any lead-quality complaints and tie them back to specific campaigns. Give me 1-2 concrete hypotheses for each leak — not just "leads are bad."
5. **Hot accounts this week.** Top 5-7 fintech accounts with momentum — high intent score, recent meaningful activity, or named in SDR Slack as heating up. For each: account, stage, why-now (one line), suggested next play.
6. **Decisions / asks for Polina.** 2-4 specific things I want from this 1:1 — budget shift, message change, SDR routing change, PMM ask, etc. Each with the proposed call and the cost of not deciding.
7. **Polina-ready exec paragraph.** 5-7 sentences of plain prose I can paste directly into the Monday 1:1 doc. No bullets, no jargon, executive-readable. This is the only section Polina will actually read first.

## Why This Matters

Polina makes budget reallocation, SDR routing, and PMM-coordination calls on Monday morning based on what I bring her. If I miss a cross-reference — e.g., a campaign is generating MQLs at a great CPL but the SDRs are quietly trashing the lead quality in Slack and the SQL rate is collapsing — she makes the wrong call (pour more money into a leaky funnel) and we burn a quarter of fintech-segment budget. The synthesis IS the value. Anyone can pull a HubSpot report. The thing I need is the join across campaign data, SDR field signal, content engagement, and product context — and a clear point of view on what to do.

## Iteration Hooks

- **Re-tune the "leaking" rule.** Default is MQL→SQL conversion below 60% of segment average. Try 50% (more conservative) or 75% (more aggressive) and tell me which threshold surfaces the right campaigns to act on.
- **Re-group the brief.** Default is by funnel stage (working / leaking / hot accounts). Try grouping by ICP type (banks vs. payment processors vs. neobanks vs. embedded-finance) and tell me which view drives better budget decisions.
- **Sharpen the hypotheses.** For each "leaking" campaign, push beyond "lead quality is bad" — pull the specific SDR Slack quotes and connect them to the campaign's targeting, message, or asset to give me a real hypothesis I can test.

## Stretch Goals

1. **Make it re-runnable.** Turn this into a script (`weekly-pulse.md` or a small shell + Claude wrapper) I can run every Monday morning by dropping fresh exports into `data/`. Document exactly what files and columns it expects so I can hand it to a future me at 8am Monday without thinking.
2. **Account-priority queue.** Generate `account-priority.csv` with columns `account, icp_type, stage, intent_score, why_now, suggested_play, owner` — a top-15 ranked list our SDRs can route off this week. Pull `why_now` from BOTH pipeline data and SDR Slack chatter.
3. **Funnel-leak deep-dive.** For the top 1-2 leaking campaigns, generate a separate `funnel-leak-{campaign}.md` with: hypothesis, evidence (SDR quotes, conversion math), 2-3 specific tests to run this week (e.g., audience swap, asset swap, message change), and a kill/fix/double-down recommendation.
4. **Run it every Monday.** Wrap the whole thing in something I can schedule or trigger weekly — `Claude CoWork` invocation + a one-line cron line — so by 9am every Monday a fresh brief is sitting in my inbox before my 10am with Polina.
