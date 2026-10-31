# FAQ

**Does this tell me what to buy?**
No. `/nse-picks` ranks charts and filings by rules and prints the levels to plan a trade from. It is a shortlist to do your own work on. Nobody can honestly supply "five stocks that will go up tomorrow".

**Why is my order BLOCKed?**
`/nse-risk` prints every reason. The common ones: outside 09:30-14:45 IST, market shut, loss at the stop over `max_loss_per_trade_inr`, a stock under ASM/GSM, results due today, within 2% of the upper circuit, already a position in that symbol. Change `trader/config.json` if the rule is wrong for you; the tool never suggests ways around it.

**Why "Too early" on the ORB scan?**
The 15-minute opening range ends at 09:30 and the first 5-minute bar after it closes at 09:35. Nothing can be a breakout before that.

**NSE "did not answer".**
nseindia.com rate-limits. Wait a minute and retry. The universe and risk checks fall back automatically and say so.

**Can I use BSE?**
Prices yes (`RELIANCE.BO` via `--exchange BSE` on entry; `allow_bse` for orders). Filings, results, insider trades and surveillance come from NSE.

**Can I run it on a schedule?**
Yes: `/nse-alerts watch --once`, `/nse-insider watch --once` and `/nse-picks exits` do one pass and exit, which is what a scheduled task wants. `watch` without `--once` is a foreground loop that stops at 15:35.

**Where do my positions go if I bought outside the pack?**
Add them to `trader/holdings.json` by hand (see [Files in trader](Files-in-trader)). The exit list, the alerts and the risk gate then see them.

**What does the Time Machine's verdict mean?**
"Close to a coin flip" means target-first and stop-first came out within a few points of each other across 10,000 replays and the history. "The edge is there on this data, and it is small" is as good as it gets. Negative expectancy means the plan loses on average. A simulation, not a prediction.

**Paper P&L looks wrong.**
Paper stops and targets are booked only when a watcher (`/nse-alerts watch` or `/nse-picks exits --watch`) sees the level print, or when you `close`. If no watcher ran, the position is still open in `holdings.json`.

**Windows?**
Everything runs; alerts print and beep instead of a desktop notification. Output is forced to UTF-8 so the rupee sign does not crash the tool.
