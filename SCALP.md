# Range-Scalp Bot

*Updated Wed Dec 30 22:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107374 | 93680 | 13694 (283) | 4 | $-28807.09 | -4.3% |
| **+10¢** | 79372 | 63319 | 16053 (352) | 6 | $-27445.55 | -5.5% |
| **+15¢** | 66383 | 49126 | 17257 (443) | 6 | $-24597.52 | -5.9% |
| **+20¢** | 59073 | 40927 | 18146 (545) | 8 | $-22094.31 | -6.0% |
| **+10¢ (15¢ stop)** | 129140 | 128752 | 388 (233) | 2 | $-45700.78 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 22:22 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-30 22:22 | +10 stop | BTC | DOWN | 0.67 | open |  |
| 12-30 22:22 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-30 22:22 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-30 22:22 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-30 22:22 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-30 22:22 | +10 stop | DOGE | DOWN | 0.71 | open |  |
| 12-30 22:22 | +15 | DOGE | DOWN | 0.71 | open |  |
| 12-30 22:22 | +10 | DOGE | DOWN | 0.71 | open |  |
| 12-30 22:22 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-30 22:21 | +10 stop | ZEC | DOWN | 0.60 | 0.37 | -2.64 |
| 12-30 22:20 | +5 | DOGE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-30 22:19 | +10 stop | ZEC | UP | 0.70 | 0.48 | -2.53 |
| 12-30 22:18 | +10 stop | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-30 22:18 | +10 stop | ETH | DOWN | 0.59 | 0.76 | 1.40 |
| 12-30 22:18 | +10 stop | SOL | UP | 0.51 | 0.35 | -1.94 |
| 12-30 22:18 | +10 stop | NEAR | UP | 0.52 | 0.74 | 1.88 |
| 12-30 22:17 | +10 stop | BTC | UP | 0.47 | 0.29 | -2.13 |
| 12-30 22:17 | +10 stop | ZEC | UP | 0.48 | 0.58 | 0.64 |
| 12-30 22:15 | +10 stop | BNB | DOWN | 0.64 | 0.80 | 1.31 |
| 12-30 22:15 | +20 | BNB | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 22:15 | +15 | BNB | DOWN | 0.64 | 0.80 | 1.31 |
| 12-30 22:15 | +10 | BNB | DOWN | 0.64 | 0.80 | 1.31 |
| 12-30 22:15 | +5 | BNB | DOWN | 0.64 | 0.70 | 0.28 |
| 12-30 22:15 | +10 stop | BTC | DOWN | 0.62 | 0.40 | -2.54 |
| 12-30 22:15 | +20 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-30 22:15 | +15 | BTC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-30 22:15 | +10 | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-30 22:15 | +5 | BTC | DOWN | 0.62 | 0.70 | 0.48 |
| 12-30 22:15 | +10 stop | DOGE | DOWN | 0.63 | 0.46 | -2.05 |
| 12-30 22:15 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-30 22:15 | +15 | DOGE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-30 22:15 | +10 | DOGE | DOWN | 0.63 | 0.79 | 1.31 |
| 12-30 22:15 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-30 22:15 | +10 stop | ETH | DOWN | 0.64 | 0.45 | -2.25 |
| 12-30 22:15 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-30 22:15 | +15 | ETH | DOWN | 0.64 | 0.83 | 1.63 |
| 12-30 22:15 | +10 | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-30 22:15 | +5 | ETH | DOWN | 0.64 | 0.76 | 0.90 |
| 12-30 22:15 | +10 stop | HYPE | DOWN | 0.60 | 0.31 | -3.22 |
