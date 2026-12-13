# Range-Scalp Bot

*Updated Sun Dec 13 09:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85625 | 74680 | 10945 (214) | 4 | $-23152.48 | -4.3% |
| **+10¢** | 63574 | 50767 | 12807 (267) | 5 | $-21851.66 | -5.5% |
| **+15¢** | 53202 | 39412 | 13790 (336) | 5 | $-19783.40 | -5.9% |
| **+20¢** | 47333 | 32828 | 14505 (411) | 7 | $-17919.29 | -6.0% |
| **+10¢ (15¢ stop)** | 103837 | 103551 | 286 (174) | 3 | $-38140.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 09:25 | +10 stop | ETH | UP | 0.55 | 0.66 | 0.76 |
| 12-13 09:24 | +10 stop | DOGE | DOWN | 0.67 | 0.79 | 0.89 |
| 12-13 09:24 | +10 stop | ZEC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-13 09:24 | +10 stop | SOL | UP | 0.59 | open |  |
| 12-13 09:24 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-13 09:24 | +10 stop | NEAR | DOWN | 0.70 | open |  |
| 12-13 09:24 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-13 09:24 | +5 | NEAR | DOWN | 0.68 | 0.76 | 0.51 |
| 12-13 09:23 | +10 stop | DOGE | UP | 0.47 | 0.59 | 0.85 |
| 12-13 09:23 | +10 | ZEC | UP | 0.63 | open |  |
| 12-13 09:23 | +5 | ZEC | UP | 0.63 | open |  |
| 12-13 09:23 | +10 stop | ZEC | UP | 0.60 | 0.45 | -1.85 |
| 12-13 09:21 | +10 stop | HYPE | UP | 0.66 | 0.82 | 1.33 |
| 12-13 09:21 | +20 | HYPE | UP | 0.66 | 0.86 | 1.75 |
| 12-13 09:21 | +15 | HYPE | UP | 0.66 | 0.82 | 1.33 |
| 12-13 09:21 | +10 | HYPE | UP | 0.66 | 0.82 | 1.33 |
| 12-13 09:21 | +5 | HYPE | UP | 0.66 | 0.74 | 0.50 |
| 12-13 09:21 | +10 stop | SOL | UP | 0.64 | 0.77 | 1.00 |
| 12-13 09:20 | +10 stop | BNB | UP | 0.59 | 0.74 | 1.19 |
| 12-13 09:20 | +10 stop | XRP | UP | 0.59 | 0.73 | 1.09 |
| 12-13 09:20 | +10 stop | DOGE | UP | 0.62 | 0.73 | 0.79 |
| 12-13 09:19 | +5 | ZEC | UP | 0.61 | 0.69 | 0.48 |
| 12-13 09:19 | +10 stop | NEAR | UP | 0.67 | 0.51 | -1.93 |
| 12-13 09:19 | +10 | NEAR | UP | 0.67 | open |  |
| 12-13 09:19 | +5 | NEAR | UP | 0.67 | 0.72 | 0.20 |
| 12-13 09:18 | +10 stop | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-13 09:18 | +20 | BTC | UP | 0.61 | 0.82 | 1.82 |
| 12-13 09:18 | +15 | BTC | UP | 0.61 | 0.80 | 1.61 |
| 12-13 09:18 | +10 | BTC | UP | 0.61 | 0.80 | 1.61 |
| 12-13 09:18 | +5 | BTC | UP | 0.61 | 0.67 | 0.27 |
| 12-13 09:17 | +10 stop | ZEC | UP | 0.58 | 0.43 | -1.86 |
| 12-13 09:17 | +20 | ZEC | UP | 0.57 | open |  |
| 12-13 09:17 | +15 | ZEC | UP | 0.57 | open |  |
| 12-13 09:17 | +10 | ZEC | UP | 0.57 | 0.69 | 0.87 |
| 12-13 09:17 | +5 | ZEC | UP | 0.57 | 0.66 | 0.56 |
| 12-13 09:17 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-13 09:17 | +10 stop | DOGE | DOWN | 0.65 | 0.48 | -2.04 |
| 12-13 09:17 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-13 09:17 | +15 | DOGE | DOWN | 0.64 | 0.79 | 1.21 |
| 12-13 09:17 | +10 | DOGE | DOWN | 0.65 | 0.79 | 1.12 |
