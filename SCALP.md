# Range-Scalp Bot

*Updated Sat Dec 19 14:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91696 | 79996 | 11700 (236) | 5 | $-24588.01 | -4.3% |
| **+10¢** | 67989 | 54298 | 13691 (293) | 4 | $-23169.52 | -5.4% |
| **+15¢** | 56911 | 42175 | 14736 (374) | 4 | $-20815.81 | -5.8% |
| **+20¢** | 50635 | 35146 | 15489 (458) | 3 | $-18666.71 | -5.9% |
| **+10¢ (15¢ stop)** | 110868 | 110555 | 313 (189) | 0 | $-40180.49 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 14:42 | +10 stop | SOL | DOWN | 0.56 | 0.75 | 1.58 |
| 12-19 14:42 | +10 | SOL | DOWN | 0.56 | 0.75 | 1.58 |
| 12-19 14:42 | +5 | SOL | DOWN | 0.56 | 0.75 | 1.58 |
| 12-19 14:42 | +10 stop | NEAR | DOWN | 0.66 | 0.14 | -5.45 |
| 12-19 14:40 | +15 | XRP | UP | 0.70 | open |  |
| 12-19 14:40 | +10 | ETH | UP | 0.60 | open |  |
| 12-19 14:40 | +5 | ETH | UP | 0.60 | open |  |
| 12-19 14:40 | +10 stop | NEAR | UP | 0.71 | 0.49 | -2.50 |
| 12-19 14:40 | +10 stop | XRP | UP | 0.66 | 0.43 | -2.64 |
| 12-19 14:40 | +10 | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-19 14:40 | +5 | ETH | UP | 0.56 | 0.68 | 0.86 |
| 12-19 14:40 | +5 | HYPE | UP | 0.64 | 0.69 | 0.18 |
| 12-19 14:40 | +10 stop | XRP | UP | 0.47 | 0.58 | 0.74 |
| 12-19 14:40 | +20 | XRP | UP | 0.47 | 0.69 | 1.87 |
| 12-19 14:40 | +15 | XRP | UP | 0.46 | 0.61 | 1.15 |
| 12-19 14:39 | +15 | ETH | UP | 0.58 | open |  |
| 12-19 14:39 | +10 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-19 14:39 | +5 | ETH | UP | 0.58 | 0.69 | 0.77 |
| 12-19 14:38 | +5 | HYPE | UP | 0.62 | 0.67 | 0.17 |
| 12-19 14:38 | +10 stop | XRP | UP | 0.69 | 0.46 | -2.63 |
| 12-19 14:37 | +10 stop | ETH | UP | 0.65 | 0.37 | -3.13 |
| 12-19 14:37 | +5 | ETH | UP | 0.65 | 0.72 | 0.39 |
| 12-19 14:37 | +10 stop | NEAR | UP | 0.64 | 0.77 | 0.96 |
| 12-19 14:37 | +10 stop | ZEC | DOWN | 0.54 | 0.77 | 1.99 |
| 12-19 14:37 | +10 | ZEC | DOWN | 0.54 | 0.77 | 1.99 |
| 12-19 14:37 | +5 | ZEC | DOWN | 0.62 | 0.77 | 1.20 |
| 12-19 14:36 | +10 stop | BTC | UP | 0.69 | 0.79 | 0.73 |
| 12-19 14:36 | +10 stop | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-19 14:36 | +5 | HYPE | UP | 0.58 | 0.63 | 0.15 |
| 12-19 14:36 | +10 stop | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-19 14:36 | +20 | ZEC | DOWN | 0.52 | 0.77 | 2.19 |
| 12-19 14:36 | +15 | ZEC | DOWN | 0.52 | 0.77 | 2.19 |
| 12-19 14:36 | +10 | ZEC | DOWN | 0.52 | 0.62 | 0.65 |
| 12-19 14:36 | +5 | ZEC | DOWN | 0.52 | 0.60 | 0.45 |
| 12-19 14:36 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-19 14:36 | +10 stop | XRP | DOWN | 0.66 | 0.47 | -2.24 |
| 12-19 14:36 | +10 | XRP | DOWN | 0.65 | open |  |
| 12-19 14:36 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-19 14:35 | +5 | HYPE | DOWN | 0.42 | 0.64 | 1.85 |
| 12-19 14:34 | +5 | BTC | DOWN | 0.62 | open |  |
