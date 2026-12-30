# Range-Scalp Bot

*Updated Wed Dec 30 22:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107397 | 93702 | 13695 (283) | 3 | $-28795.24 | -4.3% |
| **+10¢** | 79390 | 63337 | 16053 (352) | 4 | $-27425.69 | -5.5% |
| **+15¢** | 66395 | 49138 | 17257 (443) | 6 | $-24575.74 | -5.9% |
| **+20¢** | 59086 | 40940 | 18146 (545) | 6 | $-22066.77 | -6.0% |
| **+10¢ (15¢ stop)** | 129177 | 128789 | 388 (233) | 0 | $-45702.04 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 22:43 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-30 22:43 | +10 stop | BNB | UP | 0.66 | 0.84 | 1.54 |
| 12-30 22:43 | +10 stop | ZEC | DOWN | 0.55 | 0.66 | 0.76 |
| 12-30 22:42 | +10 stop | XRP | UP | 0.63 | 0.84 | 1.83 |
| 12-30 22:42 | +5 | XRP | UP | 0.63 | 0.84 | 1.83 |
| 12-30 22:39 | +10 stop | HYPE | DOWN | 0.60 | 0.74 | 1.09 |
| 12-30 22:39 | +15 | HYPE | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 22:39 | +10 | HYPE | DOWN | 0.60 | 0.74 | 1.09 |
| 12-30 22:39 | +5 | HYPE | DOWN | 0.60 | 0.67 | 0.37 |
| 12-30 22:37 | +10 stop | ZEC | UP | 0.67 | 0.78 | 0.81 |
| 12-30 22:37 | +10 stop | NEAR | UP | 0.59 | 0.84 | 2.23 |
| 12-30 22:37 | +10 | NEAR | UP | 0.59 | 0.84 | 2.23 |
| 12-30 22:37 | +5 | NEAR | UP | 0.59 | 0.84 | 2.23 |
| 12-30 22:37 | +10 stop | ETH | DOWN | 0.69 | 0.50 | -2.23 |
| 12-30 22:37 | +5 | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-30 22:36 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-30 22:36 | +10 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-30 22:36 | +5 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-30 22:34 | +10 stop | BTC | UP | 0.60 | 0.78 | 1.50 |
| 12-30 22:34 | +10 stop | NEAR | UP | 0.65 | 0.76 | 0.81 |
| 12-30 22:34 | +10 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-30 22:34 | +5 | NEAR | UP | 0.67 | 0.76 | 0.61 |
| 12-30 22:34 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-30 22:34 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-30 22:33 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-30 22:33 | +10 stop | ETH | UP | 0.53 | 0.38 | -1.85 |
| 12-30 22:33 | +10 | ETH | UP | 0.53 | 0.65 | 0.86 |
| 12-30 22:33 | +5 | ETH | UP | 0.53 | 0.65 | 0.86 |
| 12-30 22:33 | +10 stop | SOL | UP | 0.56 | 0.40 | -1.95 |
| 12-30 22:33 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-30 22:31 | +10 stop | ETH | UP | 0.61 | 0.71 | 0.68 |
| 12-30 22:31 | +20 | ETH | UP | 0.62 | 0.86 | 2.14 |
| 12-30 22:31 | +15 | ETH | UP | 0.62 | 0.86 | 2.14 |
| 12-30 22:31 | +10 | ETH | UP | 0.62 | 0.72 | 0.68 |
| 12-30 22:31 | +5 | ETH | UP | 0.62 | 0.71 | 0.58 |
| 12-30 22:31 | +10 stop | NEAR | UP | 0.68 | 0.79 | 0.82 |
| 12-30 22:31 | +20 | NEAR | UP | 0.67 | 0.91 | 2.12 |
| 12-30 22:31 | +15 | NEAR | UP | 0.67 | 0.84 | 1.44 |
| 12-30 22:31 | +10 | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-30 22:31 | +5 | NEAR | UP | 0.67 | 0.74 | 0.40 |
