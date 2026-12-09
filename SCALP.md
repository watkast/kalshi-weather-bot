# Range-Scalp Bot

*Updated Wed Dec 09 05:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82958 | 72344 | 10614 (197) | 4 | $-22573.89 | -4.3% |
| **+10¢** | 61634 | 49203 | 12431 (245) | 5 | $-21446.03 | -5.5% |
| **+15¢** | 51604 | 38225 | 13379 (311) | 8 | $-19375.84 | -6.0% |
| **+20¢** | 45941 | 31867 | 14074 (386) | 8 | $-17541.72 | -6.1% |
| **+10¢ (15¢ stop)** | 100756 | 100489 | 267 (161) | 0 | $-37311.74 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 05:25 | +10 stop | ETH | UP | 0.65 | 0.76 | 0.81 |
| 12-09 05:25 | +10 stop | HYPE | UP | 0.70 | 0.82 | 0.92 |
| 12-09 05:24 | +10 stop | XRP | UP | 0.53 | 0.77 | 2.09 |
| 12-09 05:24 | +5 | XRP | UP | 0.55 | 0.61 | 0.25 |
| 12-09 05:24 | +10 stop | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-09 05:24 | +20 | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-09 05:24 | +15 | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-09 05:24 | +10 | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-09 05:24 | +5 | NEAR | UP | 0.60 | 0.81 | 1.82 |
| 12-09 05:24 | +10 stop | ETH | DOWN | 0.59 | 0.39 | -2.34 |
| 12-09 05:24 | +20 | ETH | DOWN | 0.59 | open |  |
| 12-09 05:24 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-09 05:24 | +10 | ETH | DOWN | 0.59 | open |  |
| 12-09 05:24 | +5 | ETH | DOWN | 0.59 | open |  |
| 12-09 05:24 | +10 stop | BNB | DOWN | 0.41 | 0.55 | 1.05 |
| 12-09 05:24 | +15 | BNB | DOWN | 0.41 | open |  |
| 12-09 05:24 | +10 | BNB | DOWN | 0.41 | 0.55 | 1.05 |
| 12-09 05:24 | +5 | BNB | DOWN | 0.41 | 0.55 | 1.05 |
| 12-09 05:24 | +10 | XRP | DOWN | 0.47 | open |  |
| 12-09 05:24 | +5 | XRP | DOWN | 0.47 | 0.55 | 0.44 |
| 12-09 05:23 | +10 stop | HYPE | DOWN | 0.60 | 0.38 | -2.54 |
| 12-09 05:23 | +10 | HYPE | DOWN | 0.60 | open |  |
| 12-09 05:23 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-09 05:22 | +5 | BTC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-09 05:22 | +10 stop | HYPE | DOWN | 0.52 | 0.62 | 0.65 |
| 12-09 05:22 | +10 | HYPE | DOWN | 0.52 | 0.62 | 0.65 |
| 12-09 05:22 | +5 | HYPE | DOWN | 0.52 | 0.57 | 0.14 |
| 12-09 05:21 | +10 stop | XRP | DOWN | 0.70 | 0.55 | -1.83 |
| 12-09 05:21 | +10 stop | DOGE | DOWN | 0.69 | 0.48 | -2.43 |
| 12-09 05:21 | +10 | DOGE | DOWN | 0.69 | open |  |
| 12-09 05:21 | +5 | DOGE | DOWN | 0.69 | open |  |
| 12-09 05:21 | +10 stop | ZEC | DOWN | 0.58 | 0.70 | 0.87 |
| 12-09 05:21 | +15 | ZEC | DOWN | 0.58 | open |  |
| 12-09 05:21 | +10 | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-09 05:21 | +5 | ZEC | DOWN | 0.56 | 0.70 | 1.07 |
| 12-09 05:21 | +10 stop | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-09 05:21 | +10 | BTC | DOWN | 0.62 | 0.74 | 0.89 |
| 12-09 05:21 | +5 | BTC | DOWN | 0.62 | 0.69 | 0.38 |
| 12-09 05:21 | +10 stop | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-09 05:21 | +10 | HYPE | DOWN | 0.59 | 0.69 | 0.68 |
