# Range-Scalp Bot

*Updated Sat Dec 19 05:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91129 | 79504 | 11625 (235) | 0 | $-24402.88 | -4.3% |
| **+10¢** | 67567 | 53968 | 13599 (292) | 0 | $-22950.93 | -5.4% |
| **+15¢** | 56563 | 41924 | 14639 (373) | 0 | $-20613.63 | -5.8% |
| **+20¢** | 50328 | 34941 | 15387 (457) | 0 | $-18467.75 | -5.9% |
| **+10¢ (15¢ stop)** | 110179 | 109870 | 309 (188) | 0 | $-39904.37 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 05:58 | +10 stop | NEAR | UP | 0.48 | 0.94 | 4.37 |
| 12-19 05:55 | +5 | NEAR | UP | 0.68 | 0.94 | 2.43 |
| 12-19 05:53 | +10 stop | NEAR | UP | 0.65 | 0.48 | -2.04 |
| 12-19 05:53 | +15 | NEAR | UP | 0.64 | 0.94 | 2.84 |
| 12-19 05:53 | +10 | NEAR | UP | 0.64 | 0.94 | 2.84 |
| 12-19 05:53 | +5 | NEAR | UP | 0.64 | 0.73 | 0.59 |
| 12-19 05:50 | +10 stop | NEAR | DOWN | 0.46 | 0.26 | -2.32 |
| 12-19 05:47 | +10 stop | NEAR | UP | 0.64 | 0.43 | -2.45 |
| 12-19 05:47 | +20 | NEAR | UP | 0.64 | 0.94 | 2.82 |
| 12-19 05:47 | +15 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-19 05:47 | +10 | NEAR | UP | 0.64 | 0.79 | 1.21 |
| 12-19 05:47 | +5 | NEAR | UP | 0.64 | 0.73 | 0.59 |
| 12-19 05:43 | +10 stop | DOGE | UP | 0.56 | 0.69 | 0.97 |
| 12-19 05:43 | +10 stop | HYPE | DOWN | 0.68 | 0.94 | 2.36 |
| 12-19 05:43 | +10 stop | NEAR | UP | 0.47 | 0.23 | -2.71 |
| 12-19 05:43 | +20 | NEAR | UP | 0.47 | no | -4.88 |
| 12-19 05:43 | +15 | NEAR | UP | 0.48 | no | -4.98 |
| 12-19 05:43 | +10 | NEAR | UP | 0.46 | no | -4.78 |
| 12-19 05:43 | +5 | NEAR | UP | 0.46 | 0.55 | 0.54 |
| 12-19 05:42 | +10 stop | BTC | DOWN | 0.55 | 0.74 | 1.58 |
| 12-19 05:40 | +5 | BTC | UP | 0.68 | no | -6.96 |
| 12-19 05:40 | +10 stop | BNB | DOWN | 0.44 | 0.56 | 0.86 |
| 12-19 05:39 | +10 stop | DOGE | UP | 0.56 | 0.70 | 1.07 |
| 12-19 05:39 | +10 stop | BNB | DOWN | 0.70 | 0.55 | -1.83 |
| 12-19 05:38 | +10 stop | HYPE | DOWN | 0.71 | 0.53 | -2.13 |
| 12-19 05:36 | +10 stop | XRP | UP | 0.61 | 0.44 | -2.05 |
| 12-19 05:36 | +10 stop | HYPE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-19 05:36 | +10 stop | DOGE | UP | 0.70 | 0.48 | -2.53 |
| 12-19 05:36 | +20 | DOGE | UP | 0.70 | no | -7.15 |
| 12-19 05:36 | +15 | DOGE | UP | 0.70 | no | -7.15 |
| 12-19 05:36 | +10 | DOGE | UP | 0.70 | no | -7.15 |
| 12-19 05:36 | +5 | DOGE | UP | 0.70 | no | -7.15 |
| 12-19 05:36 | +10 stop | BTC | UP | 0.65 | 0.44 | -2.44 |
| 12-19 05:36 | +20 | BTC | UP | 0.65 | no | -6.66 |
| 12-19 05:36 | +15 | BTC | UP | 0.65 | no | -6.66 |
| 12-19 05:36 | +10 | BTC | UP | 0.65 | no | -6.66 |
| 12-19 05:36 | +5 | BTC | UP | 0.65 | 0.73 | 0.50 |
| 12-19 05:36 | +10 stop | BNB | UP | 0.65 | 0.47 | -2.14 |
| 12-19 05:36 | +10 | BNB | UP | 0.65 | no | -6.66 |
| 12-19 05:36 | +5 | BNB | UP | 0.65 | no | -6.66 |
