# Your first paper trade

Ten minutes. Nothing at risk. Every command is a slash command in Claude Code; Claude runs the Python for you.

## 1. Set your rules

```
/nse-budget set my rules
```

Claude asks eight questions (budget, max loss a trade, daily loss limit, trades a day, entry window, flat-by time, product, broker) and writes `trader/config.json`. Defaults: ₹1,00,000 budget, ₹1,000 max loss a trade, ₹3,000 a day, 3 trades, 09:30-14:45 window, flat by 15:10, MIS, paper.

## 2. Build the universe (once a week)

```
/nse-scanner universe
```

About 500 symbols: the Nifty 500 plus every F&O stock, with ASM/GSM surveillance tags. Takes a few seconds.

## 3. Evening: the shortlist

```
/nse-picks tomorrow
```

Five swing candidates, five intraday watch names, each with reasons and levels, plus the exit list for anything in `trader/holdings.json`. Read the disclaimer Claude prints; it means it.

## 4. Morning: the chain

| time (IST) | command | what you get |
| --- | --- | --- |
| 09:00 | `/nse-news` | what moved the watchlist overnight, results due |
| 09:35 | `/nse-scanner orb` | which names closed above their opening range |
| 09:40 | `/nse-entry RELIANCE --watch` | the bar that triggers, or "waiting" |
| on trigger | `/nse-exit` | stop at the range midpoint, target 2R |
| | `/nse-timemachine` | 10,000 replays: the odds, and a verdict |
| | `/nse-budget size` | how many shares, charges counted |
| | `/nse-risk` | PASS or BLOCK, with reasons |
| | `/nse-broker ticket` | the plain ticket; say yes; paper fill |
| after fill | `/nse-alerts plan` then `/nse-alerts watch` | rings on the stop, the target, 15:10 |
| 15:05 | `/nse-broker close RELIANCE` → `/nse-risk` → yes | flat before the broker squares you off |

## 5. Rehearse when the market is shut

```bash
export TRADER_NOW="2026-11-03 10:20"      # pins every tool's clock
/nse-risk --allow-closed
```

Everything else works on saved data; `/nse-entry --offline FILE` and `/nse-timemachine --offline FILE` read a saved Yahoo chart.

## What "paper" means here

A paper fill is recorded at the limit price in `trader/holdings.json` and `trader/trades_log.json`. The stop and target are booked automatically when `/nse-alerts watch` or `/nse-picks exits --watch` sees the level print, so the daily-loss gate in `/nse-risk` is real even on paper. Nothing touches a broker until `"paper": false` and a broker key in the environment.
