# Construction Business Valuation Tool

**Live:** https://gregarious-pika-645c8d.netlify.app

A free, two-minute valuation tool for owners of construction and trades businesses. Owners answer 11 plain-language questions and get an indicative value range, their adjusted EBITDA, and a ranked list of what's holding their number back.

Built by [Stephen Macculloch](https://www.linkedin.com/in/stephen-macculloch-412197200), M&A advisor focused on construction and the trades.

![Hero](docs/hero.png)

## The problem

Most owner-operators have no idea what their company would sell for. Valuation calculators online are generic, ask for numbers owners don't track, and spit out one number with no explanation. That leaves owners either anchored to an unrealistic figure or unwilling to start the conversation at all.

This tool is built around how buyers actually price trades businesses, and it explains the *why* behind the range.

## How it works

1. **Trade.** Searchable picker across 18 construction and trades categories.
2. **The numbers.** Revenue, pre-tax income, then the add-backs a new owner wouldn't carry (owner pay above market, personal expenses, one-time costs, interest, D&A). Adjusted EBITDA updates live as they type.
3. **Six value drivers.** Track record, revenue trend, recurring work, backlog, owner dependence, customer concentration and management depth.
4. **Results dashboard.** Value range with midpoint, the multiple, margin, how each answer moved the multiple, and the biggest opportunities ranked in dollars.

![Questionnaire](docs/questionnaire.png)

## Valuation logic

- Owner-operated companies are valued at **3.0–4.0x adjusted EBITDA**.
- A higher multiple unlocks only when **all three** are true: a complete management team, revenue over **$5.5M**, and an adjusted EBITDA margin of **15% or more**.
- Below that bar, strengths like recurring revenue or a deep backlog are shown as *locked* value, so owners see exactly what it takes to sell for more.
- Weaknesses (declining revenue, a customer over 25% of revenue, thin backlog, short track record, sub-$500K EBITDA) pull the multiple down to a floor of 2.0–2.5x.

![Results dashboard](docs/results.png)

## Built with

- A single self-contained HTML/CSS/JavaScript page with no framework and no build step
- Live calculations, input validation and sanity checks (e.g. pre-tax income can't exceed revenue, warnings on unusually high margins or add-backs)
- Lead capture through Netlify Forms, with a Google Calendar booking link on the results screen
- Open Graph preview image so it unfurls properly on LinkedIn
- Designed, built, tested and iterated with AI (Claude), from UI critique of an existing tool through to production

<img src="docs/mobile.png" width="300" alt="Mobile view">

## Run it yourself

No install needed. Open `index.html` in a browser, or deploy the folder to any static host. Lead capture requires Netlify with form detection turned on.

## Disclaimer

Indicative opinion only, not a formal valuation. Multiples are general ranges for owner-operated and professionally managed trades businesses, not data from specific transactions.

© 2026 Stephen Macculloch. All rights reserved.
