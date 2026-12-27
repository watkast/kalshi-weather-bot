# Range-Scalp Bot

*Updated Sun Dec 27 19:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103661 | 90489 | 13172 (270) | 2 | $-27476.64 | -4.2% |
| **+10¢** | 76613 | 61167 | 15446 (329) | 4 | $-26226.01 | -5.4% |
| **+15¢** | 64077 | 47482 | 16595 (413) | 4 | $-23387.92 | -5.8% |
| **+20¢** | 57003 | 39537 | 17466 (513) | 4 | $-21063.78 | -5.9% |
| **+10¢ (15¢ stop)** | 124702 | 124335 | 367 (219) | 0 | $-44262.86 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 19:12 | +10 stop | SOL | DOWN | 0.48 | 0.27 | -2.42 |
| 12-27 19:12 | +10 | SOL | DOWN | 0.48 | 0.75 | 2.38 |
| 12-27 19:12 | +5 | SOL | DOWN | 0.48 | 0.56 | 0.44 |
| 12-27 19:11 | +10 stop | NEAR | UP | 0.56 | 0.71 | 1.17 |
| 12-27 19:11 | +20 | NEAR | UP | 0.56 | 0.78 | 1.89 |
| 12-27 19:11 | +15 | NEAR | UP | 0.57 | 0.78 | 1.79 |
| 12-27 19:11 | +10 | NEAR | UP | 0.57 | 0.71 | 1.07 |
| 12-27 19:11 | +5 | NEAR | UP | 0.57 | 0.71 | 1.07 |
| 12-27 19:10 | +10 stop | SOL | DOWN | 0.53 | 0.71 | 1.47 |
| 12-27 19:09 | +10 stop | NEAR | UP | 0.59 | 0.78 | 1.60 |
| 12-27 19:09 | +20 | NEAR | UP | 0.59 | 0.82 | 2.02 |
| 12-27 19:09 | +15 | NEAR | UP | 0.59 | 0.78 | 1.60 |
| 12-27 19:09 | +10 | NEAR | UP | 0.59 | 0.78 | 1.60 |
| 12-27 19:09 | +5 | NEAR | UP | 0.59 | 0.64 | 0.16 |
| 12-27 19:08 | +10 stop | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-27 19:08 | +10 stop | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-27 19:08 | +15 | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-27 19:08 | +10 | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-27 19:08 | +5 | ZEC | UP | 0.67 | 0.75 | 0.50 |
| 12-27 19:08 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-27 19:08 | +15 | XRP | UP | 0.65 | open |  |
| 12-27 19:08 | +5 | XRP | UP | 0.65 | 0.71 | 0.29 |
| 12-27 19:07 | +10 | XRP | UP | 0.68 | open |  |
| 12-27 19:07 | +5 | XRP | UP | 0.68 | 0.76 | 0.51 |
| 12-27 19:07 | +10 stop | BTC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-27 19:06 | +10 stop | DOGE | UP | 0.56 | 0.35 | -2.44 |
| 12-27 19:06 | +10 stop | XRP | UP | 0.69 | 0.42 | -3.03 |
| 12-27 19:05 | +10 stop | BTC | DOWN | 0.70 | 0.55 | -1.83 |
| 12-27 19:05 | +10 | BTC | DOWN | 0.70 | 0.83 | 1.05 |
| 12-27 19:05 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-27 19:04 | +20 | DOGE | DOWN | 0.68 | 0.93 | 2.24 |
| 12-27 19:04 | +10 | DOGE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-27 19:04 | +10 stop | XRP | DOWN | 0.59 | 0.44 | -1.85 |
| 12-27 19:03 | +5 | BTC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-27 19:03 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.92 |
| 12-27 19:03 | +10 stop | SOL | DOWN | 0.57 | 0.35 | -2.54 |
| 12-27 19:03 | +20 | SOL | DOWN | 0.57 | 0.81 | 2.11 |
| 12-27 19:03 | +15 | SOL | DOWN | 0.57 | 0.75 | 1.48 |
| 12-27 19:03 | +10 | SOL | DOWN | 0.57 | 0.71 | 1.07 |
| 12-27 19:03 | +5 | SOL | DOWN | 0.57 | 0.71 | 1.07 |
