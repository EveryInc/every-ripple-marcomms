# Weekly Growth Brief — Monday Readout

## Context

I'm Polina, Senior Director of Growth Marketing at Ripple. I run demand gen, website strategy, performance marketing, and regional marketing across AMER, EMEA, and APAC. Our products in market right now are Ripple Payments and Ripple Treasury, plus developer demand for XRPL — our ICP is mid-market and enterprise fintech, treasury teams at multinationals, and crypto-native institutional players.

Every Monday I'm trying to pull together five different channel reports (LinkedIn, Google Search, programmatic display, SEO/organic, content syndication), a website analytics view of our top conversion pages, pipeline contribution by campaign from SFDC, and regional team updates from my AMER/EMEA/APAC leads — into a single readout I can send to Kiersten (CMO) and walk through in our Monday GTM staff meeting. It currently eats 3-4 hours before I've made a single decision. The readout shouldn't be the work — the reallocation decisions should.

In `data/` you have:
- `paid-channel-performance.csv` — channel × region weekly performance (spend, leads, MQLs, SQLs, CPL, vs. target)
- `website-analytics.csv` — top conversion pages with WoW change
- `pipeline-contribution.csv` — campaigns rolled up to MQL/SQL/oppty value
- `regional-updates.md` — Friday narrative dumps from my three regional leads

## The Ask

Read all four files and produce a one-page Monday readout for Kiersten with these sections, in this order:

1. **Headline (3 bullets max)** — the most important things that changed this week. Lead with the number, then the "so what." No throat-clearing.
2. **Channel pacing summary** — table by channel: spend, leads, CPL, vs. weekly target, and a flag column (on-track / watch / intervene). Call out anomalies in plain English under the table.
3. **Pipeline contribution** — top 5 campaigns by SQL-weighted oppty value, with region attribution. Note any campaign where MQL→SQL conversion is materially off the portfolio average.
4. **Website performance highlights** — top 3 movers (good and bad) on conversion pages, with hypothesis for the change pulled from the data (source, content type) — not generic SEO commentary.
5. **Regional splits + intervention recs** — one paragraph per region (AMER / EMEA / APAC) synthesizing the channel data with the regional lead's narrative. End each paragraph with one specific intervention (or "no intervention needed" if that's true).
6. **Top 3 budget reallocation recommendations** — each with: source channel/region, destination channel/region, dollar amount, expected MQL lift based on current CPL deltas, and confidence level (high/med/low) with the reason.

## Why This Matters

If I can get this readout to a 30-minute exercise instead of 3-4 hours, I get my Monday morning back to actually make reallocation calls and coach my regional leads, instead of being a human ETL pipeline. More importantly, the recommendations get sharper — I'm pattern-matching across channels and regions in a single pass instead of holding fragments of five reports in my head.

## Iteration Hooks

- If the headline bullets feel generic, push back: "rewrite the headline so each bullet names a specific channel or region and includes a number — no 'overall performance was strong' filler."
- If a reallocation rec is vague: "give me the exact dollar amount, the channel I'm pulling from, the channel I'm moving to, and the MQL math."
- If the regional paragraphs don't tie the narrative to the numbers: "for EMEA, quote the specific number from the channel CSV that supports or contradicts what the regional lead said in their update."

## Stretch Goals

- **Budget reallocation simulator**: ask Claude to take a hypothetical ("move $20k from programmatic AMER to LinkedIn APAC") and project the MQL/SQL impact using current CPL and conversion rates. Stress-test your top recommendation.
- **Region-specific Slack DMs**: generate a 4-line DM for each regional lead with their two highest-leverage actions for the week, written in a tone that's direct but not condescending.
- **Lock the prompt as a Monday automation**: save the working prompt and instruct Claude how to re-run it each Monday against fresh CSVs in `data/` — same structure, new numbers. (Hint: tell Claude what filename pattern to expect and have it fail loudly if a file is missing.)
- **Anomaly auto-flag**: extend the prompt so any channel/region combo more than 25% off target gets an automatic "intervene" flag plus a one-line root-cause hypothesis pulled from the regional update narrative.
