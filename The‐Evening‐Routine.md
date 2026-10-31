# The evening routine

The pack is built around one loop a day.

## After 16:00 IST

1. `/nse-scanner universe` - weekly, or when NSE reshuffles an index.
2. `/nse-news` - results dates land in `trader/news.json`; `/nse-picks` and `/nse-risk` read them.
3. `/nse-picks tomorrow` - the shortlist and the exit list. For anything you want to pursue:
4. `/nse-exit SYMBOL --entry PRICE --swing` with the printed level, then `/nse-timemachine`, `/nse-budget size`, `/nse-risk`. A swing (CNC) order checked after the close passes with a warning that it will go as an after-market order; an intraday (MIS) order is blocked until the window opens.
5. `/nse-insider deals` and `/nse-insider flows` - bulk/block deals and FII/DII, posted by NSE around 18:00.

## 09:00 - 09:35 IST

- `/nse-news` again for the overnight filings.
- `/nse-alerts market` - is it a trading day; `/nse-alerts add bell` if you want the 09:15 ring.

## 09:35 onward

- `/nse-scanner orb --watchlist trader/watchlist.json` on the intraday names.
- `/nse-entry SYMBOL --watch` on the one that looks best; the rest of the chain follows the trigger.
- `/nse-picks exits --watch` or `/nse-alerts holdings` + `watch` in the background all day for same-day sell alerts.

## 15:05 IST

- Flat-by rings at 15:10. `/nse-broker close SYMBOL` → `/nse-risk` → yes. Brokers auto-square MIS around 15:15 at market and with a charge; do not rely on it.

## Weekly

- `/nse-results SYMBOL` on anything you hold through a results date.
- `/nse-insider insider --mine` for promoter activity in your names.
- `/nse-alerts holidays --refresh` once a quarter.
