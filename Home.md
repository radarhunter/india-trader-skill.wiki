# india-trader-skill

**Twelve skills for the Indian stock market (NSE and BSE), paper by default. Look before you risk a rupee.**

A skill is a folder with a `SKILL.md` (instructions Claude Code reads) and one Python tool. Each skill does one job, reads what the previous one wrote into a `trader/` folder, and never places an order on its own.

> **Not financial advice.** This is software that reads public data and does arithmetic. It cannot see the future. The author is an advocate, not a SEBI-registered investment adviser or research analyst. SEBI's own study found 7 in 10 individual intraday traders lose money. Stay on paper until you have watched it work for weeks.

## Start here

1. [Install](Install)
2. [Your first paper trade](Your-First-Paper-Trade) - ten minutes, nothing at risk
3. [The evening routine](The-Evening-Routine) - what to run after 16:00 and at 09:35
4. [Your rules](Your-Rules) - every key in `trader/config.json`

## The twelve skills

| skill | job |
| --- | --- |
| [nse-scanner](nse-scanner) | Chart Scanner: Nifty 500 + F&O universe, daily setups, opening-range breakouts |
| [nse-news](nse-news) | News Monitor: NSE filings (SEBI LODR), board meetings, headlines, tagged |
| [nse-entry](nse-entry) | Entry Timer: the bar that closes above the range |
| [nse-exit](nse-exit) | Exit Planner: the stop and the target, before you enter |
| [nse-timemachine](nse-timemachine) | 10,000 replays of the trade from the stock's own bars |
| [nse-budget](nse-budget) | Budget Manager: shares that fit your max loss, charges counted |
| [nse-risk](nse-risk) | Risk Manager: PASS or BLOCK, with every reason |
| [nse-broker](nse-broker) | Order Executor: paper by default; Angel One, Upstox, Groww |
| [nse-alerts](nse-alerts) | Price Alerts: stop, target, flat-by, bell, holidays |
| [nse-results](nse-results) | Results Analyst: quarterly numbers QoQ and YoY |
| [nse-insider](nse-insider) | Insider Tracker: SEBI PIT filings, bulk/block deals, FII/DII |
| [nse-picks](nse-picks) | Tomorrow's shortlist: 5 swing + 5 intraday, and the exit list |

## Reference

- [Indian market primer](Indian-Market-Primer) - hours, charges, ticks, bands, ASM/GSM, MIS vs CNC
- [Data sources and limits](Data-Sources-and-Limits) - what is read from where, and what breaks
- [Brokers](Brokers) - Angel One, Upstox, Groww setup, keys in env vars only
- [Files in trader/](Files-in-trader) - the contract between skills
- [Safety](Safety) - the three locks before any order
- [FAQ](FAQ)
