# Brokers

Paper is the default and needs nothing. Live needs `/nse-budget config --live --broker <name>` **and** the broker's credentials in environment variables. The pack never reads a key from a file or the chat.

| broker | env vars | how the bracket works |
| --- | --- | --- |
| Angel One SmartAPI | `ANGEL_API_KEY`, `ANGEL_CLIENT_ID`, `ANGEL_PIN`, `ANGEL_TOTP_SECRET` | one ROBO order carries entry, stop-loss and target; the tool computes the TOTP itself and caches the scrip master for 24 h |
| Upstox API | `UPSTOX_ACCESS_TOKEN` (daily, from the OAuth flow), optional `ISIN_<SYMBOL>` | entry LIMIT first; SL and target legs are returned as `pending_legs` to place right after the fill (no native equity bracket). Order placement moved between v2 and v3 in 2025; compare the printed payload with the current docs before the first live order |
| Groww Trade API | `GROWW_ACCESS_TOKEN` | entry first; SL and target as `pending_legs` after the fill |

`/nse-broker ticket` prints the exact payload for your broker so you can compare it with their documentation. The adapters were written from each broker's public API docs and tested only as far as the docs allow without a funded account.

## Setting keys (macOS / Linux)

```bash
export ANGEL_API_KEY=...        # in ~/.zshrc or ~/.bashrc, never in the repo
```

Set the broker's own app-side limits too: Angel One and Upstox let you cap daily order count and value from their dashboards.

## After a live fill

```
/nse-broker fill <ORDER_ID> --price <fill price>
```

records the real price so the position, stop and P&L are right. On Upstox and Groww, place the SL and target legs immediately after.
