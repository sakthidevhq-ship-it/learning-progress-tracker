title:: Portfolio news app with Claude insights (Indian stocks)
type:: project
state:: collected
ingested:: [[2026-12-05]]
note:: Invite-only web app for me and a few friends: news that moves my holdings (NSE/BSE filings plus a ranked list of outlets), and a daily pre-market Claude card per holding with what changed, bull/base/bear cases and dated sources. Inform, don't instruct: no buy/sell calls. Prices, PE and financials via tools. Brainstormed 2026-12-05; prototype brief at ~/.t3/scratch/2026-12-05-project-idea-an-application-that-44109c1e/spike/
domain:: [[ML/Agents]]
topic:: [[Agentic Systems]]
complexity:: intermediate
size:: deep-dive
concepts:: [[Tool Use]], [[Source Grounding]], [[Prompt Engineering Fundamentals]]
prerequisites:: [[LLM Basics]], [[Tool Use]]

## Summary
An invite-only web app that shows news moving the stocks a user holds, with a daily pre-market Claude card per holding: what changed, bull, base and bear cases, and dated sources. It informs rather than instructs (no buy or sell calls), uses exchange filings plus a ranked list of outlets, and pulls prices and financials through tools.

## Key Takeaways
- A claim needs an official filing or two agreeing approved outlets, or the app shows made-up news with a citation
- A portfolio-level 'what's moving your holdings' view beats single-stock cards
- Thinly covered stocks get a visible label instead of padded content
- Cost scales with stocks covered, not users

## Learnings
- 2026-12-05 · The prototype brief on 10 real holdings showed unreliable sources are the main risk: three sites reported an Infosys buyback with three different sizes. So show a claim only when an exchange filing confirms it or two approved outlets agree, and name the firm behind every analyst call (drop auto-generated ratings).
- 2026-12-05 · The most useful part of the brief was portfolio-level: one RBI rate decision touched 5 of 10 holdings, more useful than any single stock card. Thinly covered stocks (Mrs. Bectors) need a visible 'thin coverage' label, quiet days should say 'no significant news', and research cost scales with the number of stocks covered, not with users.
