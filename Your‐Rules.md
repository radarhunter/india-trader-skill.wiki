# Your rules: trader/config.json

Written by `/nse-budget set my rules` (`size.py config --budget-inr ... --paper`). Example in `nse-budget/config.example.json`. Every tool reads it; `/nse-risk` enforces it.

| key | default | what it does |
| --- | --- | --- |
| `budget_inr` | 100000 | only money you can afford to lose; sizing starts here |
| `cash_buffer_pct` | 10 | kept free; sizing uses budget × (1 − buffer) |
| `max_position_pct` | 40 | one position may not exceed this share of the budget |
| `max_order_inr` | 40000 | notional cap on one order |
| `min_order_inr` | 500 | orders under this are refused |
| `max_loss_per_trade_inr` | 1000 | loss at the stop, charges included; decides the share count (1% rule) |
| `max_daily_loss_inr` | 3000 | realised losses + open risk + this order; no new entries beyond it |
| `max_trades_per_day` | 3 | buys a day |
| `max_orders_per_day` | 10 | all orders a day |
| `min_reward_risk` | 1.0 | target distance ÷ stop distance, from the fresh price |
| `require_stop` | true | no bracket, no PASS |
| `no_entries_before` / `no_entries_after` | 09:30 / 14:45 | IST window for MIS entries |
| `flat_by` | 15:10 | the flat-by alert; before the broker's ~15:15 MIS square-off |
| `product` | MIS | or CNC (delivery / swing) |
| `exchange` | NSE | BSE needs `allow_bse` |
| `broker` | paper | angelone, upstox, groww when live |
| `paper` | true | keep it true; `--live` only when you ask |
| `blocked` | [] | symbols never to trade |
| `allow_fno`, `allow_margin`, `allow_short`, `allow_bse` | false | off unless you turn them on |
| `avoid_asm_gsm` | true | surveillance stocks skipped by the scanner and blocked by risk |
| `avoid_results_day` | true | no MIS entry on a stock whose board meets for results today |
| `max_circuit_distance_pct` | 2.0 | no buy within this % of the upper circuit |
| `swing_stop_pct` | 3.0 | default swing stop |
| `swing_max_hold_days` | 5 | time stop for swings; `/nse-picks` lists overdue holds |
| `watch_poll_seconds` | 30 | poll interval for `watch` loops |
| `notify` | true | desktop notification + bell on alerts |
| `holdings_file` | trader/holdings.json | where positions live |
| `brokerage_per_order_inr` / `brokerage_pct_intraday` | 20 / 0.03 | discount-broker defaults for the charge arithmetic |

Sanity checks in `config`: max loss a trade over the daily limit, over 5% of the budget, an entry window that ends after flat-by, or a flat-by after 15:15 on MIS are refused without `--force`.

`TRADER_DIR` (environment) moves the whole `trader/` folder. `TRADER_NOW="YYYY-MM-DD HH:MM"` pins every tool's clock for rehearsals.
