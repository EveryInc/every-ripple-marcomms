# MQL → Pipeline Weekly Brief

## Context

I'm Dara, a Revenue Ops Specialist on the GTreasury / Ripple Treasury marketing team. My job is to make sense of the marketing funnel — MQLs, MQL→SQL conversions, marketing-sourced pipeline, ABM target-account performance, campaign ROI for our B2B SaaS treasury platform (we sell to corporate finance and treasury teams at Fortune 1000 companies).

The data lives in at least four disconnected places: marketing automation (form fills + MQL flags), the CRM (lead status, opportunity creation, $ pipeline), a campaign performance export (paid + content + events spend and engagement), and SDR activity notes (qualitative context on which accounts are warming or stalling). Every Monday a marketing leader wants to know: what's converting, where are we leaking, and what should we do this week. Today I stitch that together by hand in spreadsheets and the "so what" only lives in my head.

I've put four real-world-shaped exports in `data/`:

- `marketing-automation-mqls.csv` — last 14 days of form fills + MQL flags (lead, account, campaign, MQL date, MQL score, source, UTM)
- `crm-leads-opps.csv` — CRM record per lead: status, MQL→SQL date, SAO date, opp $, stage, owner
- `campaign-performance.csv` — campaigns active in the last 30 days: spend, leads, MQLs, cost per MQL, channel
- `target-accounts.md` — Tier 1 / Tier 2 ABM target account list with industry, fit notes, and current status
- `sdr-notes.md` — this week's qualitative notes from the two SDRs covering inbound MQLs

These cross-reference each other: a campaign in the performance CSV has leads in the MQL export; an MQL has (or should have) a CRM record; an SDR note mentions accounts that appear in the target list. I want you to read across all of them.

## The Ask

Read every file in `data/` and produce a `weekly-brief.md` for me with these sections, in this order:

1. **Funnel snapshot.** Last 14 days: total MQLs, MQL→SQL conversion %, SAOs created, marketing-sourced pipeline $. One-line trend note vs. what a "normal" week looks like (assume ~80 MQLs / 25% MQL→SQL is baseline).
2. **Channel ROI rollup.** For each channel in `campaign-performance.csv` (paid search, paid social, content syndication, webinars, events, organic), show spend, MQLs, cost per MQL, MQLs that became SQLs (join to CRM), and sourced pipeline $. Rank by $ pipeline per $ spent. Call out the top performer and the worst.
3. **Top warming accounts (Tier 1 ABM).** Cross-reference target-accounts list against MQL export and SDR notes. Surface the 3-5 Tier 1 accounts with the most multi-touch engagement this week, what they touched, and the recommended SDR or AE next move.
4. **Top stalling accounts.** Tier 1/2 accounts that had high engagement in prior weeks but went quiet — pull from SDR notes plus MQL export. Recommend an action.
5. **Funnel leak points (data-quality + process).** Surface 3-5 specific issues hurting conversion. Examples to look for: orphan MQLs (in marketing automation but no CRM record), MQLs with no SLA contact within 48 hours, campaigns with leads but missing UTMs / unattributable, duplicate leads at the same account, SDR coverage gaps. Rank by estimated $ pipeline impact.
6. **Decisions / actions for this week.** A short numbered list of specific actions for the marketing leader and SDR manager. Each item: owner, what, why, and what it costs to delay.
7. **Exec paragraph.** A 6-10 line plain-prose paragraph the marketing leader can paste into the Monday note. No bullets, no jargon.

## Why This Matters

The reason a weekly readout has value isn't the individual numbers — those exist in every dashboard. The value is the synthesis: the campaign that's lighting up the funnel but blowing budget, the Tier 1 account quietly accumulating touches that nobody's flagged for the AE, the orphan MQLs that mean we're paying for leads we never contact. Anyone can list the campaigns. I need you to connect the marketing-automation export to the CRM to the SDR notes to the target list — and tell me what actually needs attention before I walk into Monday's meeting.

## Iteration Hooks

- Change the "warming account" rule. Default is "3+ touches across 2+ channels in 14 days." Try "2+ touches across 2+ channels in 7 days" and tell me which list is more useful.
- Re-rank Channel ROI by a different metric — e.g., MQL→SQL conversion rate instead of $ pipeline per $ spent — and tell me whether the recommendation changes.
- Tighten the exec paragraph. Re-write it for the CMO (top-line, ~3 sentences) vs. the marketing-ops leader (the default).

## Stretch Goals

1. **Make it re-runnable.** Turn this into a script (`weekly-brief.md` template + a small wrapper) I can run every Monday by dropping fresh exports into `data/`. Document the expected column schemas so a teammate could swap in their own CSVs without breaking it.
2. **Data-quality flag list.** Generate `data-quality-flags.csv` with columns `flag_type, lead_or_account, source_file, $_pipeline_impact_estimate, recommended_fix`. Pull from orphan MQLs, missing UTMs, duplicate leads, missed-SLA contacts. Sort by impact.
3. **Account-level pivot.** Re-cut the brief from channel-first to account-first for the ABM target list. For each Tier 1 account: total touches this week, channels touched, current opp stage, last SDR action, recommended next step. Tell me which view (channel vs. account) the marketing leader should see first.
4. **Slack-ready exec block.** A copy-pasteable Slack summary under 1,500 characters: MQLs this week, MQL→SQL %, sourced pipeline $, top channel, top warming account, top leak point. Use emoji status indicators.
5. **Trend memory.** If `last-week-brief.md` exists in the folder, diff against it and call out movement explicitly — channels that flipped, accounts that newly warmed or stalled, leak points that closed or opened.
