# Indian market primer

What the pack assumes about NSE cash equities, and where it is encoded.

## Hours (IST)

| session | time | notes |
| --- | --- | --- |
| pre-open | 09:00-09:08 | orders collected, matched at 09:08; not part of the opening range |
| continuous | 09:15-15:30 | the session every tool means by "open" |
| closing session | 15:40-16:00 | at the closing price only |
| broker MIS square-off | ~15:15-15:20 | at market, with a charge; `flat_by` 15:10 keeps you ahead |

Muhurat trading on Diwali evening is a one-hour special session. Holidays for 2026 are bundled from NSE's own list; `/nse-alerts holidays --refresh` pulls the live one.

## Products

- **MIS** (intraday): leverage, auto-squared by the broker. STT 0.025% on the sell.
- **CNC** (delivery): full cash, settles T+1, STT 0.1% on buy and sell. Swing plans use CNC.

## Charges the pack counts (`/nse-budget charges`)

| | MIS | CNC |
| --- | --- | --- |
| STT | 0.025% sell | 0.1% buy and sell |
| stamp duty (buy) | 0.003% | 0.015% |
| NSE transaction charge | 0.00297% both sides | same |
| SEBI fee | 0.0001% both sides | same |
| brokerage | min(0.03%, ₹20) an order (config) | ₹0 at discount brokers |
| GST | 18% on brokerage + exchange + SEBI | same |

A 0.3% target on an intraday trade is a loss after charges; `reward_risk_after_charges` in the order shows it.

## Tick size (by price band, since 2025)

below ₹250: ₹0.01 · ₹250-1,000: ₹0.05 · ₹1,000-5,000: ₹0.10 · ₹5,000-10,000: ₹0.50 · ₹10,000-20,000: ₹1 · above: ₹5. Stops round down, limits round up (`nse_common.tick_for`).

## Price bands and circuits

Non-F&O stocks carry 2/5/10/20% daily bands; F&O stocks have no fixed band but a dynamic 10% one. At the upper band there are no sellers; `/nse-risk` blocks a buy within `max_circuit_distance_pct` (2%) of it, read live from NSE's quote (`priceBand`).

## ASM / GSM

Additional and Graded Surveillance Measures: 100% margin, trade-for-trade settlement, price bands. Intraday is pointless or impossible. The universe tags them from NSE's `reportASM` / `reportGSM`; the scanner skips them and risk blocks them (`avoid_asm_gsm`).

## Margin

SEBI peak-margin rules require VAR+ELM, with a floor of 20% of trade value, collected upfront; that is what allows roughly 5x intraday. The pack sizes from cash, not from leverage, because the loss is paid in cash; `allow_margin` only unblocks a notional above the cash buffer.

## Disclosure rules the tools lean on

- **SEBI LODR Reg 30**: material events filed with the exchange within 30 minutes of the board meeting's close for decisions taken there, 12 hours for events originating in the company, 24 hours otherwise. The NSE announcement usually beats the headline (`/nse-news`).
- **SEBI LODR Reg 33**: quarterly results within 45 days of the quarter end (annual audited within 60 days of 31 March) (`/nse-results`).
- **SEBI PIT Reg 7(2)**: insiders disclose trades over ₹10 lakh in a quarter within two trading days; the company passes it on within two more (`/nse-insider`).
- **Bulk deals**: a client trading 0.5%+ of equity in a day. **Block deals**: the 08:45-09:00 and 14:05-14:20 windows, minimum ₹10 crore. NSE posts them after the close.
