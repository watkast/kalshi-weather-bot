# Range-Scalp Bot

*Updated Mon Dec 07 17:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81826 | 71353 | 10473 (194) | 4 | $-22277.84 | -4.3% |
| **+10¢** | 60811 | 48554 | 12257 (242) | 4 | $-21108.60 | -5.5% |
| **+15¢** | 50939 | 37753 | 13186 (306) | 5 | $-18984.56 | -5.9% |
| **+20¢** | 45334 | 31460 | 13874 (381) | 5 | $-17202.63 | -6.0% |
| **+10¢ (15¢ stop)** | 99411 | 99149 | 262 (156) | 0 | $-36729.68 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 17:40 | +10 stop | DOGE | DOWN | 0.67 | 0.48 | -2.24 |
| 12-07 17:40 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-07 17:40 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-07 17:40 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-07 17:40 | +10 stop | BNB | UP | 0.60 | 0.86 | 2.34 |
| 12-07 17:39 | +10 stop | XRP | DOWN | 0.62 | 0.37 | -2.84 |
| 12-07 17:39 | +10 stop | NEAR | UP | 0.67 | 0.83 | 1.34 |
| 12-07 17:39 | +5 | BTC | DOWN | 0.59 | open |  |
| 12-07 17:39 | +10 | NEAR | UP | 0.67 | 0.83 | 1.34 |
| 12-07 17:39 | +5 | NEAR | UP | 0.68 | 0.75 | 0.45 |
| 12-07 17:39 | +10 stop | BTC | DOWN | 0.57 | 0.17 | -4.28 |
| 12-07 17:38 | +10 stop | ZEC | DOWN | 0.66 | 0.32 | -3.72 |
| 12-07 17:38 | +10 stop | ETH | DOWN | 0.66 | 0.50 | -1.93 |
| 12-07 17:38 | +10 stop | BNB | DOWN | 0.68 | 0.52 | -1.94 |
| 12-07 17:38 | +10 stop | NEAR | DOWN | 0.71 | 0.43 | -3.13 |
| 12-07 17:37 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-07 17:36 | +10 stop | ETH | UP | 0.68 | 0.40 | -3.13 |
| 12-07 17:36 | +10 | ETH | UP | 0.68 | 0.89 | 1.87 |
| 12-07 17:36 | +5 | ETH | UP | 0.68 | 0.89 | 1.87 |
| 12-07 17:36 | +5 | XRP | DOWN | 0.54 | 0.62 | 0.45 |
| 12-07 17:36 | +10 stop | ZEC | DOWN | 0.64 | 0.77 | 1.00 |
| 12-07 17:36 | +10 stop | NEAR | UP | 0.66 | 0.39 | -3.03 |
| 12-07 17:35 | +10 stop | BNB | UP | 0.56 | 0.41 | -1.85 |
| 12-07 17:35 | +10 stop | BTC | UP | 0.68 | 0.49 | -2.24 |
| 12-07 17:35 | +20 | ETH | UP | 0.71 | 0.96 | 2.28 |
| 12-07 17:35 | +15 | ETH | UP | 0.71 | 0.89 | 1.58 |
| 12-07 17:35 | +10 stop | XRP | DOWN | 0.70 | 0.48 | -2.53 |
| 12-07 17:35 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-07 17:35 | +5 | XRP | DOWN | 0.68 | 0.74 | 0.30 |
| 12-07 17:34 | +5 | BTC | DOWN | 0.56 | 0.65 | 0.56 |
| 12-07 17:33 | +10 stop | ZEC | UP | 0.62 | 0.45 | -2.05 |
| 12-07 17:33 | +20 | ZEC | UP | 0.62 | 0.89 | 2.46 |
| 12-07 17:33 | +15 | ZEC | UP | 0.62 | 0.89 | 2.46 |
| 12-07 17:33 | +10 | ZEC | UP | 0.62 | 0.89 | 2.46 |
| 12-07 17:33 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-07 17:32 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 12-07 17:32 | +10 stop | HYPE | UP | 0.57 | 0.73 | 1.28 |
| 12-07 17:32 | +20 | HYPE | UP | 0.58 | 0.80 | 1.90 |
| 12-07 17:32 | +15 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-07 17:32 | +10 | HYPE | UP | 0.59 | 0.73 | 1.09 |
