# Range-Scalp Bot

*Updated Fri Dec 25 17:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100270 | 87479 | 12791 (263) | 2 | $-26881.49 | -4.3% |
| **+10¢** | 74183 | 59207 | 14976 (321) | 5 | $-25547.48 | -5.5% |
| **+15¢** | 62074 | 45979 | 16095 (404) | 7 | $-22822.75 | -5.9% |
| **+20¢** | 55210 | 38271 | 16939 (503) | 7 | $-20571.54 | -5.9% |
| **+10¢ (15¢ stop)** | 120763 | 120403 | 360 (214) | 1 | $-43184.38 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 17:55 | +10 stop | BTC | DOWN | 0.57 | open |  |
| 12-25 17:55 | +20 | BTC | DOWN | 0.54 | open |  |
| 12-25 17:55 | +15 | BTC | DOWN | 0.54 | open |  |
| 12-25 17:55 | +10 | BTC | DOWN | 0.54 | open |  |
| 12-25 17:55 | +5 | BTC | DOWN | 0.54 | 0.60 | 0.25 |
| 12-25 17:55 | +10 stop | BTC | UP | 0.28 | 0.62 | 3.08 |
| 12-25 17:55 | +20 | BTC | UP | 0.28 | 0.62 | 3.08 |
| 12-25 17:55 | +15 | BTC | UP | 0.28 | 0.62 | 3.08 |
| 12-25 17:55 | +10 | BTC | UP | 0.28 | 0.62 | 3.08 |
| 12-25 17:55 | +5 | BTC | UP | 0.28 | 0.62 | 3.08 |
| 12-25 17:55 | +10 stop | XRP | UP | 0.17 | 0.56 | 3.62 |
| 12-25 17:55 | +5 | XRP | UP | 0.17 | 0.56 | 3.62 |
| 12-25 17:55 | +10 stop | ZEC | UP | 0.65 | 0.84 | 1.64 |
| 12-25 17:55 | +20 | ZEC | UP | 0.65 | open |  |
| 12-25 17:55 | +10 | ZEC | UP | 0.64 | 0.74 | 0.69 |
| 12-25 17:55 | +5 | ZEC | UP | 0.64 | 0.72 | 0.48 |
| 12-25 17:54 | +10 stop | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-25 17:54 | +5 | HYPE | DOWN | 0.53 | 0.59 | 0.26 |
| 12-25 17:54 | +5 | XRP | UP | 0.69 | 0.75 | 0.31 |
| 12-25 17:53 | +5 | XRP | UP | 0.63 | 0.69 | 0.28 |
| 12-25 17:53 | +5 | HYPE | UP | 0.42 | 0.57 | 1.14 |
| 12-25 17:53 | +5 | DOGE | UP | 0.63 | open |  |
| 12-25 17:53 | +10 stop | DOGE | UP | 0.60 | 0.32 | -3.13 |
| 12-25 17:53 | +10 stop | HYPE | UP | 0.58 | 0.30 | -3.13 |
| 12-25 17:53 | +10 | HYPE | UP | 0.58 | open |  |
| 12-25 17:53 | +5 | HYPE | UP | 0.58 | 0.63 | 0.15 |
| 12-25 17:52 | +10 stop | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-25 17:52 | +10 | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-25 17:52 | +5 | HYPE | UP | 0.53 | 0.58 | 0.14 |
| 12-25 17:51 | +10 stop | HYPE | UP | 0.48 | 0.61 | 0.95 |
| 12-25 17:51 | +10 | HYPE | UP | 0.48 | 0.61 | 0.95 |
| 12-25 17:51 | +5 | HYPE | UP | 0.48 | 0.61 | 0.95 |
| 12-25 17:51 | +5 | SOL | UP | 0.59 | open |  |
| 12-25 17:50 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-25 17:50 | +5 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-25 17:49 | +10 stop | NEAR | DOWN | 0.52 | 0.37 | -1.85 |
| 12-25 17:49 | +10 stop | ZEC | UP | 0.71 | 0.85 | 1.16 |
| 12-25 17:49 | +15 | ZEC | UP | 0.71 | open |  |
| 12-25 17:49 | +10 | ZEC | UP | 0.71 | 0.85 | 1.16 |
| 12-25 17:49 | +5 | ZEC | UP | 0.71 | 0.76 | 0.22 |
