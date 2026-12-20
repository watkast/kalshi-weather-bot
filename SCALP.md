# Range-Scalp Bot

*Updated Sun Dec 20 19:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 93612 | 81654 | 11958 (246) | 3 | $-25137.54 | -4.3% |
| **+10¢** | 69388 | 55390 | 13998 (303) | 3 | $-23809.54 | -5.5% |
| **+15¢** | 58078 | 43019 | 15059 (385) | 2 | $-21356.62 | -5.9% |
| **+20¢** | 51655 | 35829 | 15826 (470) | 3 | $-19198.99 | -5.9% |
| **+10¢ (15¢ stop)** | 113145 | 112817 | 328 (198) | 0 | $-40916.95 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 19:14 | +10 stop | ETH | DOWN | 0.71 | 1.00 | 2.73 |
| 12-20 19:14 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-20 19:12 | +10 stop | BTC | UP | 0.45 | 0.62 | 1.35 |
| 12-20 19:12 | +10 stop | ZEC | UP | 0.61 | 0.31 | -3.32 |
| 12-20 19:12 | +10 | ZEC | UP | 0.61 | open |  |
| 12-20 19:12 | +5 | ZEC | UP | 0.62 | open |  |
| 12-20 19:12 | +5 | ETH | UP | 0.68 | 0.75 | 0.40 |
| 12-20 19:11 | +10 stop | XRP | DOWN | 0.65 | 0.88 | 2.06 |
| 12-20 19:11 | +5 | XRP | DOWN | 0.65 | 0.70 | 0.19 |
| 12-20 19:11 | +10 stop | ETH | UP | 0.61 | 0.75 | 1.09 |
| 12-20 19:11 | +15 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-20 19:11 | +10 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-20 19:11 | +5 | BTC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-20 19:11 | +10 stop | ETH | DOWN | 0.46 | 0.60 | 1.05 |
| 12-20 19:10 | +10 stop | ZEC | UP | 0.37 | 0.57 | 1.65 |
| 12-20 19:09 | +5 | ETH | UP | 0.55 | 0.67 | 0.91 |
| 12-20 19:09 | +10 stop | NEAR | UP | 0.67 | 0.47 | -2.34 |
| 12-20 19:09 | +20 | NEAR | UP | 0.67 | open |  |
| 12-20 19:09 | +15 | NEAR | UP | 0.67 | 0.83 | 1.34 |
| 12-20 19:09 | +10 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-20 19:09 | +5 | NEAR | UP | 0.67 | 0.78 | 0.81 |
| 12-20 19:08 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-20 19:08 | +5 | ETH | UP | 0.54 | 0.59 | 0.15 |
| 12-20 19:08 | +10 stop | BTC | DOWN | 0.66 | 0.46 | -2.34 |
| 12-20 19:08 | +10 stop | SOL | UP | 0.54 | 0.33 | -2.44 |
| 12-20 19:08 | +10 stop | ETH | UP | 0.58 | 0.33 | -2.84 |
| 12-20 19:08 | +5 | ETH | UP | 0.58 | 0.64 | 0.25 |
| 12-20 19:08 | +10 stop | HYPE | DOWN | 0.52 | 0.37 | -1.85 |
| 12-20 19:08 | +20 | HYPE | DOWN | 0.52 | open |  |
| 12-20 19:08 | +15 | HYPE | DOWN | 0.52 | open |  |
| 12-20 19:08 | +10 | HYPE | DOWN | 0.52 | open |  |
| 12-20 19:08 | +5 | HYPE | DOWN | 0.52 | 0.60 | 0.45 |
| 12-20 19:08 | +10 stop | ZEC | UP | 0.66 | 0.51 | -1.84 |
| 12-20 19:07 | +10 stop | SOL | DOWN | 0.66 | 0.50 | -1.94 |
| 12-20 19:07 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-20 19:07 | +10 stop | ZEC | DOWN | 0.56 | 0.40 | -1.95 |
| 12-20 19:06 | +10 stop | BTC | DOWN | 0.64 | 0.45 | -2.25 |
| 12-20 19:06 | +10 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-20 19:06 | +5 | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-20 19:06 | +10 stop | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
