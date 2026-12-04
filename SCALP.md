# Range-Scalp Bot

*Updated Fri Dec 04 13:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78630 | 68592 | 10038 (177) | 1 | $-21277.75 | -4.3% |
| **+10¢** | 58482 | 46736 | 11746 (223) | 2 | $-20073.72 | -5.5% |
| **+15¢** | 48989 | 36341 | 12648 (284) | 2 | $-18059.03 | -5.9% |
| **+20¢** | 43593 | 30282 | 13311 (355) | 4 | $-16385.57 | -6.0% |
| **+10¢ (15¢ stop)** | 95634 | 95398 | 236 (139) | 1 | $-35513.99 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 13:12 | +10 stop | NEAR | DOWN | 0.61 | open |  |
| 12-04 13:11 | +10 stop | ZEC | UP | 0.29 | 0.61 | 2.88 |
| 12-04 13:11 | +15 | ZEC | UP | 0.29 | 0.61 | 2.88 |
| 12-04 13:11 | +10 | ZEC | UP | 0.29 | 0.61 | 2.88 |
| 12-04 13:11 | +5 | ZEC | UP | 0.29 | 0.61 | 2.87 |
| 12-04 13:11 | +10 stop | HYPE | UP | 0.59 | 0.76 | 1.40 |
| 12-04 13:10 | +10 stop | NEAR | UP | 0.65 | 0.29 | -3.91 |
| 12-04 13:10 | +15 | NEAR | UP | 0.63 | open |  |
| 12-04 13:10 | +10 | NEAR | UP | 0.64 | open |  |
| 12-04 13:10 | +5 | NEAR | UP | 0.64 | open |  |
| 12-04 13:10 | +5 | ZEC | DOWN | 0.70 | 0.75 | 0.21 |
| 12-04 13:09 | +10 stop | XRP | DOWN | 0.71 | 0.86 | 1.26 |
| 12-04 13:09 | +15 | XRP | DOWN | 0.71 | 0.86 | 1.26 |
| 12-04 13:09 | +10 | XRP | DOWN | 0.71 | 0.86 | 1.26 |
| 12-04 13:09 | +5 | XRP | DOWN | 0.71 | 0.80 | 0.63 |
| 12-04 13:09 | +5 | HYPE | UP | 0.68 | 0.76 | 0.55 |
| 12-04 13:06 | +5 | DOGE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-04 13:06 | +10 stop | ZEC | UP | 0.49 | 0.33 | -1.94 |
| 12-04 13:06 | +10 stop | HYPE | UP | 0.64 | 0.42 | -2.55 |
| 12-04 13:06 | +5 | HYPE | UP | 0.64 | 0.71 | 0.38 |
| 12-04 13:06 | +10 stop | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-04 13:06 | +20 | BTC | DOWN | 0.69 | open |  |
| 12-04 13:06 | +15 | BTC | DOWN | 0.69 | 0.88 | 1.67 |
| 12-04 13:06 | +10 | BTC | DOWN | 0.69 | 0.79 | 0.73 |
| 12-04 13:06 | +5 | BTC | DOWN | 0.71 | 0.78 | 0.42 |
| 12-04 13:06 | +10 stop | NEAR | UP | 0.61 | 0.72 | 0.78 |
| 12-04 13:05 | +10 stop | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-04 13:05 | +20 | DOGE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-04 13:05 | +15 | DOGE | DOWN | 0.63 | 0.80 | 1.41 |
| 12-04 13:05 | +10 | DOGE | DOWN | 0.63 | 0.74 | 0.79 |
| 12-04 13:05 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-04 13:04 | +5 | ZEC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-04 13:04 | +5 | XRP | DOWN | 0.65 | 0.73 | 0.50 |
| 12-04 13:03 | +5 | HYPE | UP | 0.53 | 0.63 | 0.65 |
| 12-04 13:03 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-04 13:03 | +10 stop | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-04 13:03 | +10 | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-04 13:03 | +5 | DOGE | DOWN | 0.56 | 0.67 | 0.76 |
| 12-04 13:03 | +5 | BNB | DOWN | 0.65 | 0.76 | 0.82 |
| 12-04 13:02 | +5 | BTC | DOWN | 0.63 | 0.71 | 0.48 |
