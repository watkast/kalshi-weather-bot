# Range-Scalp Bot

*Updated Sun Dec 20 23:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93915 | 81918 | 11997 (246) | 0 | $-25219.69 | -4.3% |
| **+10¢** | 69603 | 55558 | 14045 (303) | 0 | $-23908.29 | -5.5% |
| **+15¢** | 58250 | 43149 | 15101 (385) | 0 | $-21399.66 | -5.9% |
| **+20¢** | 51806 | 35931 | 15875 (470) | 0 | $-19272.83 | -5.9% |
| **+10¢ (15¢ stop)** | 113494 | 113166 | 328 (198) | 0 | $-41110.23 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 23:29 | +10 stop | XRP | UP | 0.63 | 0.18 | -4.78 |
| 12-20 23:29 | +10 | XRP | UP | 0.64 | no | -6.57 |
| 12-20 23:29 | +5 | XRP | UP | 0.64 | no | -6.57 |
| 12-20 23:27 | +10 stop | ZEC | DOWN | 0.63 | 0.79 | 1.31 |
| 12-20 23:27 | +10 stop | ZEC | DOWN | 0.71 | 0.55 | -1.93 |
| 12-20 23:27 | +20 | ZEC | DOWN | 0.71 | 0.92 | 1.88 |
| 12-20 23:27 | +15 | ZEC | DOWN | 0.70 | 0.86 | 1.36 |
| 12-20 23:27 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-20 23:25 | +10 stop | ETH | UP | 0.71 | 0.83 | 0.95 |
| 12-20 23:25 | +10 stop | SOL | UP | 0.71 | 0.88 | 1.47 |
| 12-20 23:24 | +15 | ZEC | DOWN | 0.62 | 0.78 | 1.30 |
| 12-20 23:24 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-20 23:24 | +10 stop | XRP | UP | 0.61 | 0.76 | 1.20 |
| 12-20 23:23 | +10 stop | DOGE | DOWN | 0.52 | 0.64 | 0.85 |
| 12-20 23:22 | +10 stop | BNB | UP | 0.58 | 0.72 | 1.07 |
| 12-20 23:21 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-20 23:21 | +5 | ZEC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-20 23:21 | +10 stop | BTC | UP | 0.64 | 0.81 | 1.42 |
| 12-20 23:21 | +10 stop | SOL | UP | 0.52 | 0.69 | 1.38 |
| 12-20 23:21 | +10 stop | HYPE | UP | 0.58 | 0.69 | 0.81 |
| 12-20 23:20 | +10 stop | DOGE | UP | 0.60 | 0.45 | -1.85 |
| 12-20 23:20 | +10 stop | XRP | UP | 0.65 | 0.50 | -1.84 |
| 12-20 23:20 | +10 | XRP | UP | 0.64 | 0.76 | 0.90 |
| 12-20 23:20 | +5 | XRP | UP | 0.64 | 0.76 | 0.90 |
| 12-20 23:20 | +10 stop | BNB | UP | 0.70 | 0.54 | -1.93 |
| 12-20 23:20 | +10 stop | ETH | UP | 0.69 | 0.54 | -1.83 |
| 12-20 23:20 | +10 stop | ZEC | UP | 0.61 | 0.41 | -2.34 |
| 12-20 23:20 | +10 | ZEC | UP | 0.61 | no | -6.27 |
| 12-20 23:20 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-20 23:20 | +10 stop | XRP | DOWN | 0.33 | 0.55 | 1.89 |
| 12-20 23:20 | +10 | XRP | DOWN | 0.33 | 0.55 | 1.89 |
| 12-20 23:20 | +5 | XRP | DOWN | 0.32 | 0.55 | 1.96 |
| 12-20 23:20 | +10 stop | ZEC | DOWN | 0.43 | 0.65 | 1.86 |
| 12-20 23:20 | +10 | ZEC | DOWN | 0.43 | 0.65 | 1.86 |
| 12-20 23:18 | +5 | BNB | DOWN | 0.63 | yes | -6.47 |
| 12-20 23:18 | +5 | SOL | DOWN | 0.62 | yes | -6.37 |
| 12-20 23:18 | +10 stop | DOGE | DOWN | 0.62 | 0.39 | -2.63 |
| 12-20 23:18 | +10 | DOGE | DOWN | 0.63 | 0.99 | 3.41 |
| 12-20 23:18 | +5 | DOGE | DOWN | 0.63 | 0.99 | 3.41 |
| 12-20 23:18 | +5 | ZEC | DOWN | 0.58 | 0.65 | 0.36 |
