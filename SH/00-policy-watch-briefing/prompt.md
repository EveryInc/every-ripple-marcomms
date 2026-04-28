# Weekly Policy Watch Briefing

## Context Frame

I'm Susan Hendrick, Senior Director of Policy Communications at Ripple. I lead public policy and government relations communications — every week brings new SEC rulemakings, MiCA implementation guidance from ESMA, FCA consultations, MAS notices in Singapore, FSA Japan circulars, and increasingly LATAM developments. I'm also fielding reporter inquiries from Bloomberg, Reuters, Politico, The Block, CoinDesk, and FT — usually on tight deadlines, often during the exact moments the regulatory news is landing.

My Monday morning routine right now is roughly 90 minutes of manual triage: skim the policy trackers, read the GR team's meeting notes from last week, check the press inbox, cross-reference everything against Ripple's published positions, and produce a brief for our leadership team and adjacent comms partners. I want to replace that with a Claude CoWork workflow.

I'm giving you four files in `data/`:

- `regulatory-developments.csv` — what moved this past week across SEC, ESMA/MiCA, FCA, MAS, FSA, and LATAM regulators, with a `ripple_relevance` score and `action_needed` flag
- `reporter-inquiries.csv` — open press inquiries, including reporter, outlet, topic, deadline, and current status
- `gov-relations-meetings.json` — notes from this week's government relations meetings: attendees, what officials asked, follow-ups Ripple owes
- `ripple-policy-positions.md` — Ripple's current public policy positions, organized by jurisdiction (the doc I check before approving any external statement)

## The Ask

Read all four files and produce a single, exec-readable **Weekly Policy Watch Briefing** with these sections:

1. **Top Line (3 bullets, ≤25 words each):** What an executive needs to know before their first Monday meeting. Lead with what's most consequential for Ripple.
2. **Jurisdiction-by-Jurisdiction Roundup:** For US/SEC, EU/MiCA, UK/FCA, Singapore/MAS, Japan/FSA, and LATAM — what moved, why it matters to Ripple, and our current public position (cite from `ripple-policy-positions.md`). If we don't have a position on file, say so explicitly.
3. **Needs a Ripple Statement (ranked):** Which developments require a public statement or proactive comms — ranked by urgency. For each: the development, recommended posture (lean in / hold / decline to comment), and a 1-sentence rationale tied to our existing positions.
4. **Press Watch:** Open reporter inquiries grouped by deadline urgency (today / this week / next week). For each, flag which regulatory development from the CSV the reporter is likely asking about, and whether our current position covers their question or we need a Legal/GR sync first.
5. **Government Relations Follow-Ups:** What Ripple owes regulators or staff after this week's GR meetings. Pull from the meetings JSON. Flag any items that intersect with reporter inquiries or pending statements.
6. **Brief Leadership On (top 3):** What I should personally walk Kiersten and the exec team through this week, and the one-line "so what" for each.

Keep total length to roughly one screen of an exec inbox — call it 600-800 words. No preamble. Use clear headers. Be opinionated about ranking.

## Why This Matters

This brief is the difference between Ripple getting ahead of a policy story and reacting to it on someone else's timeline. Reporters work in hours; regulators work in months; my leadership works in 15-minute meetings. A reusable, fast synthesis layer between those three clocks is the highest-leverage thing I can build. It also keeps our public statements consistent with our published positions across five-plus jurisdictions, which is where most policy comms incidents come from.

## Iteration Hooks

- After v1, ask me which sections felt off and tighten — I usually want the "Needs a Statement" ranking sharper, and the "Press Watch" cross-references more aggressive.
- Try a second pass with the rule: "If a reporter inquiry has a deadline today AND no Ripple position on file, surface it as P0 in the Top Line."
- Show me your reasoning for any "needs a statement" call where the development is below `ripple_relevance` of 7 — I want to pressure-test the threshold.

## Stretch Goals

- **Auto-classify needs-a-statement:** Build a small decision tree — relevance score, jurisdiction, presence of a Ripple position, reporter inquiry attached — and apply it as a pre-pass before writing the briefing. Output the classification table so I can audit it.
- **Reporter response starter pack:** For each P0/P1 press inquiry, draft a 3-sentence on-the-record starter aligned to our positions doc, with a `[LEGAL REVIEW]` tag on any sentence that goes beyond what's in `ripple-policy-positions.md`.
- **Slack-ready exec digest:** Collapse the full brief into a 5-bullet Slack message for `#leadership-policy` — emoji-free, link-ready, under 80 words.
- **Make it a weekly job:** Save this whole flow as a reusable command I can re-run every Monday by dropping new versions of the four files into `data/`.
