# Files in trader/

Each skill reads what the previous one wrote. All JSON, all in `trader/` under the working directory (or `$TRADER_DIR`).

| file | written by | read by | holds |
| --- | --- | --- | --- |
| `config.json` | nse-budget config | everyone | your rules |
| `universe.txt` | nse-scanner universe | scanner, picks, risk | `SYMBOL\|Name\|Industry\|TAGS`, tags N500 / FNO / ASM / GSM |
| `watchlist.json` | nse-scanner daily / orb | news, entry, picks, insider | `hits[]` with symbol, setups, why, score |
| `news.json` | nse-news | picks, risk | quotes, `results_due`, tagged items |
| `news_seen.json` | nse-news | nse-news | ids already shown |
| `entry.json` | nse-entry (on trigger) | exit | symbol, entry, or_high, or_low, trigger_time |
| `plan.json` | nse-exit | timemachine, budget, alerts | entry, stop, target, R, stop_rule, horizon, flat_by |
| `timemachine.json` | nse-timemachine | you | odds, history rows, verdict |
| `orders.json` | nse-budget size, nse-broker close | risk, broker | one bracket order; consumed on place |
| `risk.json` | nse-risk | broker | verdicts by `order_id`, `checked_at` (20-minute TTL) |
| `trades_log.json` | nse-broker, paper closes | risk, broker status | placed / open / closed / rejected rows, the yes, fills, P&L |
| `holdings.json` | nse-broker, paper closes, you | picks, alerts, risk, insider, news | `positions[]`: symbol, qty, avg_price, stop, target, product, entered, horizon, paper |
| `alerts.json` | nse-alerts | nse-alerts | armed and fired alerts |
| `prices.json` | nse-alerts watch | risk, budget | last poll's quotes |
| `picks.json` | nse-picks tomorrow | you | swing, intraday, exits, avoid |
| `exits.json` | nse-picks exits | you | live holdings check |
| `results_<SYM>.json` | nse-results | you | quarters, TTM, board meetings |
| `insider.json`, `deals.json`, `flows.json`, `insider_seen.json` | nse-insider | you | filings, deals, FII/DII |
| `nse_holidays.json` | nse-alerts holidays --refresh | everyone | NSE's own holiday list |
| `angel_scrip_master.json` | nse-broker (live Angel One) | nse-broker | cached symbol tokens, 24 h |

Positions taken outside the pack are added to `holdings.json` by hand: `symbol`, `qty`, `avg_price`, `stop`, `target`, `product` (MIS/CNC), `entered` (YYYY-MM-DD), `horizon` (intraday/swing).
