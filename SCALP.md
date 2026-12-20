# Range-Scalp Bot

*Updated Sun Dec 20 03:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92585 | 80767 | 11818 (241) | 2 | $-24822.03 | -4.3% |
| **+10¢** | 68642 | 54818 | 13824 (298) | 4 | $-23395.16 | -5.4% |
| **+15¢** | 57455 | 42578 | 14877 (381) | 5 | $-20970.26 | -5.8% |
| **+20¢** | 51105 | 35465 | 15640 (465) | 6 | $-18859.48 | -5.9% |
| **+10¢ (15¢ stop)** | 111931 | 111608 | 323 (194) | 0 | $-40544.40 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 03:23 | +10 stop | SOL | UP | 0.61 | 0.39 | -2.54 |
| 12-20 03:23 | +5 | XRP | DOWN | 0.60 | 0.75 | 1.18 |
| 12-20 03:23 | +10 stop | BNB | DOWN | 0.70 | 0.86 | 1.36 |
| 12-20 03:22 | +10 stop | HYPE | DOWN | 0.56 | 0.69 | 0.97 |
| 12-20 03:22 | +5 | SOL | DOWN | 0.56 | 0.62 | 0.25 |
| 12-20 03:22 | +10 | ETH | UP | 0.65 | open |  |
| 12-20 03:21 | +15 | BTC | UP | 0.66 | open |  |
| 12-20 03:21 | +10 | BTC | UP | 0.70 | open |  |
| 12-20 03:21 | +5 | BTC | UP | 0.70 | open |  |
| 12-20 03:21 | +5 | ETH | UP | 0.65 | 0.74 | 0.60 |
| 12-20 03:21 | +15 | HYPE | DOWN | 0.53 | 0.69 | 1.27 |
| 12-20 03:21 | +10 stop | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-20 03:21 | +10 | ZEC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-20 03:21 | +5 | ZEC | DOWN | 0.70 | 0.78 | 0.52 |
| 12-20 03:21 | +5 | SOL | DOWN | 0.52 | 0.57 | 0.15 |
| 12-20 03:21 | +10 stop | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-20 03:21 | +10 | DOGE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-20 03:21 | +5 | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-20 03:21 | +10 stop | BTC | UP | 0.69 | 0.38 | -3.42 |
| 12-20 03:21 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-20 03:21 | +10 stop | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-20 03:20 | +5 | XRP | DOWN | 0.63 | 0.69 | 0.28 |
| 12-20 03:20 | +5 | SOL | DOWN | 0.57 | 0.62 | 0.15 |
| 12-20 03:20 | +10 stop | BTC | DOWN | 0.42 | 0.56 | 1.04 |
| 12-20 03:20 | +10 stop | ETH | DOWN | 0.43 | 0.59 | 1.25 |
| 12-20 03:19 | +10 stop | DOGE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-20 03:19 | +10 | DOGE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-20 03:19 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-20 03:19 | +10 stop | HYPE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-20 03:19 | +10 | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-20 03:19 | +5 | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-20 03:18 | +10 stop | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-20 03:18 | +10 | XRP | DOWN | 0.63 | 0.75 | 0.89 |
| 12-20 03:18 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-20 03:18 | +5 | DOGE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-20 03:17 | +5 | ETH | UP | 0.52 | 0.58 | 0.24 |
| 12-20 03:17 | +5 | HYPE | DOWN | 0.62 | 0.69 | 0.38 |
| 12-20 03:17 | +10 stop | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-20 03:17 | +10 | NEAR | DOWN | 0.66 | 0.79 | 1.02 |
| 12-20 03:17 | +5 | NEAR | DOWN | 0.66 | 0.74 | 0.50 |
