# Data sources and limits

Everything is free, unofficial, and can lag or refuse. Every tool says when it fell back.

## Yahoo Finance (`.NS` / `.BO`)

| use | endpoint | notes |
| --- | --- | --- |
| daily closes for the universe | `/v7/finance/spark`, 20 symbols a request | closes only; about 25 requests for 500 symbols |
| full bars | `/v8/finance/chart/<SYM>.NS` | 60 days of 5-minute bars, 7 days of 1-minute, 2 years daily |
| last price | the 1-day/1-minute chart | delayed up to 15 minutes, sometimes a missing bar |

The intraday scanner and entry timer only trust a bar whose 5 minutes have fully elapsed, because the live bar updates every few seconds and a breakout can un-happen. 429s: slow down with `--pause`.

## nseindia.com (needs a cookie handshake; rate-limits)

NSE replaced its public site API in 2025-26. The pack uses the current one, verified on 31 Oct 2026 (`tests/LIVE_CHECKS.md` has the full table):

| use | endpoint |
| --- | --- |
| universe | `NextApi/apiClient/marketWatchApi?functionName=getIndicesData&symbol=NIFTY 500` and `SECURITIES IN F&O` |
| quote, price band, tick, margin, indices | `NextApi/apiClient/GetQuoteApi?functionName=getSymbolData&...` |
| F&O flag, suspension | `GetQuoteApi?functionName=getMetaData` |
| surveillance | `/api/reportASM`, `/api/reportGSM` |
| announcements | `/api/corporate-announcements?index=equities&symbol=` |
| board meetings | `/api/corporate-board-meetings?...` (`bm_desc` holds the purpose) |
| results | `/api/results-comparision?symbol=` (`re_net_sale`, `re_net_profit`, `re_diluted_eps`...) |
| insider filings | `/api/corporates-pit-gg?index=equities` → each filing's XBRL on nsearchives |
| bulk / block / short | `/api/snapshot-capital-market-largedeal` |
| FII / DII | `/api/fiidiiTradeReact` |
| holidays | `/api/holiday-master?type=trading` (segment CM) |

The old `quote-equity`, `equity-stockIndices` and `corporates-pit` endpoints are dead; most NSE scrapers on GitHub still call them.

When NSE refuses: the universe falls back to the archive CSVs, then to the bundled `universe.fallback.txt` (dated in its first line); risk falls back to Yahoo for the price and skips the band check, and says so in `price_source`; news continues with headlines only.

## Others

- Yahoo Finance RSS and Google News India for headlines.
- Broker APIs only when live: Angel One SmartAPI, Upstox API v2, Groww Trade API.
