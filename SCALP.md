# Range-Scalp Bot

*Updated Thu Dec 31 04:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107733 | 93988 | 13745 (283) | 1 | $-28937.05 | -4.3% |
| **+10¢** | 79651 | 63540 | 16111 (352) | 1 | $-27577.89 | -5.5% |
| **+15¢** | 66622 | 49303 | 17319 (443) | 2 | $-24711.87 | -5.9% |
| **+20¢** | 59285 | 41068 | 18217 (545) | 2 | $-22236.15 | -6.0% |
| **+10¢ (15¢ stop)** | 129547 | 129159 | 388 (233) | 0 | $-45780.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 04:10 | +10 stop | XRP | DOWN | 0.60 | 0.71 | 0.78 |
| 12-31 04:10 | +10 | XRP | DOWN | 0.58 | 0.69 | 0.77 |
| 12-31 04:10 | +5 | XRP | DOWN | 0.58 | 0.69 | 0.77 |
| 12-31 04:08 | +10 stop | HYPE | DOWN | 0.66 | 0.80 | 1.12 |
| 12-31 04:07 | +10 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-31 04:07 | +5 | NEAR | DOWN | 0.71 | 0.81 | 0.74 |
| 12-31 04:07 | +10 stop | HYPE | UP | 0.71 | 0.39 | -3.52 |
| 12-31 04:07 | +20 | HYPE | UP | 0.71 | open |  |
| 12-31 04:07 | +15 | HYPE | UP | 0.71 | open |  |
| 12-31 04:07 | +10 | HYPE | UP | 0.71 | open |  |
| 12-31 04:07 | +5 | HYPE | UP | 0.70 | open |  |
| 12-31 04:06 | +10 stop | NEAR | DOWN | 0.68 | 0.81 | 1.03 |
| 12-31 04:04 | +10 stop | NEAR | UP | 0.63 | 0.48 | -1.85 |
| 12-31 04:04 | +10 stop | NEAR | DOWN | 0.59 | 0.35 | -2.73 |
| 12-31 04:04 | +20 | NEAR | DOWN | 0.59 | 0.81 | 1.92 |
| 12-31 04:04 | +15 | NEAR | DOWN | 0.59 | 0.81 | 1.92 |
| 12-31 04:04 | +10 | NEAR | DOWN | 0.59 | 0.72 | 0.98 |
| 12-31 04:04 | +5 | NEAR | DOWN | 0.59 | 0.66 | 0.37 |
| 12-31 04:03 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-31 04:03 | +20 | XRP | UP | 0.62 | open |  |
| 12-31 04:03 | +15 | XRP | UP | 0.62 | open |  |
| 12-31 04:03 | +10 | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-31 04:03 | +5 | XRP | UP | 0.62 | 0.69 | 0.38 |
| 12-31 04:02 | +10 stop | ZEC | DOWN | 0.68 | 0.78 | 0.72 |
| 12-31 04:02 | +20 | ZEC | DOWN | 0.67 | 0.87 | 1.76 |
| 12-31 04:02 | +15 | ZEC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-31 04:02 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-31 04:02 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-31 04:00 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-31 04:00 | +20 | BNB | UP | 0.66 | 0.88 | 1.96 |
| 12-31 04:00 | +15 | BNB | UP | 0.66 | 0.81 | 1.23 |
| 12-31 04:00 | +10 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-31 04:00 | +5 | BNB | UP | 0.66 | 0.71 | 0.19 |
| 12-31 04:00 | +10 stop | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-31 04:00 | +20 | BTC | UP | 0.62 | 0.83 | 1.83 |
| 12-31 04:00 | +15 | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-31 04:00 | +10 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-31 04:00 | +5 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-31 04:00 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-31 04:00 | +20 | DOGE | UP | 0.67 | 0.89 | 1.97 |
