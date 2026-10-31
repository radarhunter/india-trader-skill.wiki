# Safety

## Three locks before any order

1. A fresh **PASS** from `/nse-risk` for that exact order (`order_id`), checked within the last 20 minutes and never future-dated.
2. The user's **typed yes**, passed word for word to `place --yes "..."` and recorded in the log. "Looks good" is not yes.
3. **Claude Code's own Allow once / Deny card** on the `place` command. The SKILL.md tells Claude never to ask for "Always allow" on it.

A close goes through the same three locks. `close` only writes the SELL; `place` sends it. A SELL larger than the position, or with no position, is BLOCKed.

## Paper by default

`"paper": true` ships in the config and `set my rules` never turns it off. Live needs `--live` in so many words, a broker name, and that broker's credentials in environment variables. A paper buy in a symbol already held is refused; paper stops and targets are booked by the watchers so the daily-loss gate is real.

## Keys

Never in chat, never in files. `ANGEL_API_KEY`, `ANGEL_CLIENT_ID`, `ANGEL_PIN`, `ANGEL_TOTP_SECRET`, `UPSTOX_ACCESS_TOKEN`, `GROWW_ACCESS_TOKEN` are read from the environment only. If a key is ever pasted into the chat: delete the message, revoke the key, make a new one.

## What the software cannot do

- A stop is a plan, not a promise. Gaps at 09:15, circuits and fast markets fill past it or not at all. Size for the gap.
- The Time Machine replays the last 60 sessions. A results surprise, an RBI announcement or a global shock can do what those sessions never did.
- `/nse-picks` is a ranking by rules, not a tip sheet. The SKILL.md tells Claude to say so every time and never to call a pick a buy.
- Yahoo data is delayed up to 15 minutes; NSE's site rate-limits. Anything that matters is checked with the broker.

## Disclaimer

Not financial advice. The author is an advocate, not a SEBI-registered investment adviser or research analyst; giving individual stock recommendations for a fee in India requires that registration. SEBI's study of FY22-24 found about 7 in 10 individual intraday traders lost money. MIT licence; no warranty.
