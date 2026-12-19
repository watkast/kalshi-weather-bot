# Range-Scalp Bot

*Updated Sat Dec 19 05:38 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91120 | 79499 | 11621 (235) | 4 | $-24380.39 | -4.3% |
| **+10¢** | 67559 | 53966 | 13593 (292) | 5 | $-22917.19 | -5.4% |
| **+15¢** | 56555 | 41922 | 14633 (373) | 5 | $-20579.88 | -5.8% |
| **+20¢** | 50321 | 34940 | 15381 (457) | 5 | $-18433.66 | -5.8% |
| **+10¢ (15¢ stop)** | 110166 | 109857 | 309 (188) | 2 | $-39899.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 05:38 | +10 stop | HYPE | DOWN | 0.71 | open |  |
| 12-19 05:36 | +10 stop | XRP | UP | 0.61 | 0.44 | -2.05 |
| 12-19 05:36 | +10 stop | HYPE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-19 05:36 | +10 stop | DOGE | UP | 0.70 | 0.48 | -2.53 |
| 12-19 05:36 | +20 | DOGE | UP | 0.70 | open |  |
| 12-19 05:36 | +15 | DOGE | UP | 0.70 | open |  |
| 12-19 05:36 | +10 | DOGE | UP | 0.70 | open |  |
| 12-19 05:36 | +5 | DOGE | UP | 0.70 | open |  |
| 12-19 05:36 | +10 stop | BTC | UP | 0.65 | open |  |
| 12-19 05:36 | +20 | BTC | UP | 0.65 | open |  |
| 12-19 05:36 | +15 | BTC | UP | 0.65 | open |  |
| 12-19 05:36 | +10 | BTC | UP | 0.65 | open |  |
| 12-19 05:36 | +5 | BTC | UP | 0.65 | open |  |
| 12-19 05:36 | +10 stop | BNB | UP | 0.65 | 0.47 | -2.14 |
| 12-19 05:36 | +10 | BNB | UP | 0.65 | open |  |
| 12-19 05:36 | +5 | BNB | UP | 0.65 | open |  |
| 12-19 05:35 | +5 | HYPE | UP | 0.62 | open |  |
| 12-19 05:35 | +10 stop | HYPE | UP | 0.60 | 0.28 | -3.52 |
| 12-19 05:35 | +10 | HYPE | UP | 0.59 | open |  |
| 12-19 05:34 | +5 | HYPE | UP | 0.61 | 0.68 | 0.37 |
| 12-19 05:34 | +10 stop | ZEC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-19 05:34 | +20 | ZEC | DOWN | 0.59 | 0.79 | 1.71 |
| 12-19 05:34 | +15 | ZEC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-19 05:34 | +10 | ZEC | DOWN | 0.59 | 0.70 | 0.78 |
| 12-19 05:34 | +5 | ZEC | DOWN | 0.59 | 0.66 | 0.37 |
| 12-19 05:34 | +5 | XRP | UP | 0.61 | 0.66 | 0.17 |
| 12-19 05:33 | +10 stop | XRP | UP | 0.63 | 0.46 | -2.05 |
| 12-19 05:33 | +15 | XRP | UP | 0.63 | open |  |
| 12-19 05:33 | +10 | XRP | UP | 0.63 | open |  |
| 12-19 05:33 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-19 05:31 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
| 12-19 05:31 | +10 stop | XRP | UP | 0.56 | 0.69 | 0.97 |
| 12-19 05:31 | +10 | XRP | UP | 0.56 | 0.69 | 0.97 |
| 12-19 05:31 | +5 | XRP | UP | 0.56 | 0.65 | 0.56 |
| 12-19 05:31 | +10 stop | BTC | UP | 0.53 | 0.71 | 1.47 |
| 12-19 05:31 | +20 | BTC | UP | 0.53 | 0.73 | 1.68 |
| 12-19 05:31 | +15 | BTC | UP | 0.52 | 0.71 | 1.57 |
| 12-19 05:31 | +10 | BTC | UP | 0.54 | 0.71 | 1.37 |
| 12-19 05:31 | +5 | BTC | UP | 0.56 | 0.71 | 1.17 |
| 12-19 05:31 | +10 stop | BNB | UP | 0.68 | 0.80 | 0.92 |
