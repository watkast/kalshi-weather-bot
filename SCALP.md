# Range-Scalp Bot

*Updated Mon Dec 28 07:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104405 | 91118 | 13287 (271) | 0 | $-27838.85 | -4.2% |
| **+10¢** | 77177 | 61600 | 15577 (330) | 1 | $-26585.96 | -5.5% |
| **+15¢** | 64550 | 47815 | 16735 (414) | 2 | $-23716.25 | -5.9% |
| **+20¢** | 57451 | 39842 | 17609 (514) | 2 | $-21318.42 | -5.9% |
| **+10¢ (15¢ stop)** | 125630 | 125263 | 367 (219) | 1 | $-44509.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 07:17 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-28 07:17 | +20 | NEAR | DOWN | 0.70 | open |  |
| 12-28 07:17 | +15 | NEAR | DOWN | 0.70 | open |  |
| 12-28 07:17 | +10 | NEAR | DOWN | 0.70 | open |  |
| 12-28 07:17 | +5 | NEAR | DOWN | 0.70 | 0.78 | 0.52 |
| 12-28 07:17 | +10 stop | BNB | UP | 0.40 | 0.54 | 1.05 |
| 12-28 07:17 | +20 | BNB | UP | 0.42 | open |  |
| 12-28 07:17 | +15 | BNB | UP | 0.42 | open |  |
| 12-28 07:17 | +10 | BNB | UP | 0.42 | 0.54 | 0.84 |
| 12-28 07:17 | +5 | BNB | UP | 0.42 | 0.54 | 0.84 |
| 12-28 07:16 | +10 stop | BTC | DOWN | 0.58 | 0.75 | 1.38 |
| 12-28 07:16 | +20 | BTC | DOWN | 0.57 | 0.82 | 2.21 |
| 12-28 07:16 | +15 | BTC | DOWN | 0.57 | 0.75 | 1.48 |
| 12-28 07:16 | +10 | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-28 07:16 | +5 | BTC | DOWN | 0.56 | 0.64 | 0.45 |
| 12-28 07:16 | +10 stop | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 07:16 | +20 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-28 07:16 | +15 | XRP | DOWN | 0.62 | 0.82 | 1.72 |
| 12-28 07:16 | +10 | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 07:16 | +5 | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-28 07:16 | +10 stop | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-28 07:16 | +20 | ZEC | DOWN | 0.57 | 0.80 | 2.00 |
| 12-28 07:16 | +15 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-28 07:16 | +10 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-28 07:16 | +5 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-28 07:15 | +10 stop | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-28 07:15 | +20 | HYPE | DOWN | 0.62 | 0.86 | 2.14 |
| 12-28 07:15 | +15 | HYPE | DOWN | 0.62 | 0.80 | 1.51 |
| 12-28 07:15 | +10 | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-28 07:15 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-28 07:09 | +10 stop | HYPE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 07:09 | +10 | HYPE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-28 07:09 | +5 | HYPE | DOWN | 0.70 | 0.77 | 0.42 |
| 12-28 07:09 | +10 stop | HYPE | UP | 0.53 | 0.65 | 0.86 |
| 12-28 07:09 | +15 | HYPE | UP | 0.53 | no | -5.48 |
| 12-28 07:09 | +10 | HYPE | UP | 0.53 | 0.65 | 0.86 |
| 12-28 07:09 | +5 | HYPE | UP | 0.54 | 0.65 | 0.76 |
| 12-28 07:07 | +10 stop | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-28 07:07 | +10 stop | ZEC | DOWN | 0.69 | 0.85 | 1.31 |
| 12-28 07:07 | +10 | ZEC | DOWN | 0.69 | 0.85 | 1.36 |
