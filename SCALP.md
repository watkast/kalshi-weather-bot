# Range-Scalp Bot

*Updated Thu Dec 31 03:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107710 | 93969 | 13741 (283) | 3 | $-28925.53 | -4.3% |
| **+10¢** | 79631 | 63526 | 16105 (352) | 3 | $-27552.98 | -5.5% |
| **+15¢** | 66605 | 49292 | 17313 (443) | 3 | $-24689.74 | -5.9% |
| **+20¢** | 59269 | 41058 | 18211 (545) | 3 | $-22221.96 | -6.0% |
| **+10¢ (15¢ stop)** | 129523 | 129135 | 388 (233) | 1 | $-45776.63 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 03:41 | +10 stop | SOL | UP | 0.58 | open |  |
| 12-31 03:40 | +10 stop | SOL | UP | 0.44 | 0.58 | 1.04 |
| 12-31 03:39 | +20 | SOL | UP | 0.60 | open |  |
| 12-31 03:38 | +10 stop | SOL | UP | 0.71 | 0.56 | -1.83 |
| 12-31 03:38 | +15 | SOL | UP | 0.71 | open |  |
| 12-31 03:38 | +10 | SOL | UP | 0.71 | open |  |
| 12-31 03:37 | +10 stop | ZEC | DOWN | 0.46 | 0.59 | 0.95 |
| 12-31 03:37 | +15 | ZEC | DOWN | 0.46 | 0.62 | 1.25 |
| 12-31 03:37 | +10 | ZEC | DOWN | 0.46 | 0.59 | 0.95 |
| 12-31 03:37 | +5 | ZEC | DOWN | 0.46 | 0.59 | 0.95 |
| 12-31 03:37 | +10 stop | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 12-31 03:35 | +15 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-31 03:35 | +10 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-31 03:35 | +5 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 12-31 03:35 | +10 stop | NEAR | DOWN | 0.71 | 0.49 | -2.53 |
| 12-31 03:35 | +10 stop | DOGE | UP | 0.70 | 0.85 | 1.26 |
| 12-31 03:35 | +10 | DOGE | UP | 0.70 | 0.85 | 1.26 |
| 12-31 03:35 | +5 | DOGE | UP | 0.70 | 0.85 | 1.26 |
| 12-31 03:35 | +5 | SOL | DOWN | 0.62 | open |  |
| 12-31 03:34 | +10 stop | ETH | UP | 0.64 | 0.79 | 1.21 |
| 12-31 03:33 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-31 03:33 | +5 | NEAR | DOWN | 0.61 | 0.68 | 0.37 |
| 12-31 03:33 | +10 stop | ZEC | DOWN | 0.53 | 0.63 | 0.65 |
| 12-31 03:32 | +10 stop | NEAR | UP | 0.50 | 0.34 | -1.94 |
| 12-31 03:32 | +5 | NEAR | UP | 0.49 | 0.59 | 0.65 |
| 12-31 03:32 | +10 stop | BNB | UP | 0.62 | 0.74 | 0.89 |
| 12-31 03:32 | +10 | BNB | UP | 0.62 | 0.74 | 0.89 |
| 12-31 03:32 | +5 | BNB | UP | 0.62 | 0.74 | 0.89 |
| 12-31 03:32 | +10 stop | ETH | UP | 0.53 | 0.68 | 1.16 |
| 12-31 03:32 | +10 | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-31 03:32 | +5 | NEAR | DOWN | 0.57 | 0.64 | 0.35 |
| 12-31 03:32 | +10 stop | HYPE | UP | 0.66 | 0.79 | 1.04 |
| 12-31 03:32 | +20 | HYPE | UP | 0.66 | 0.91 | 2.32 |
| 12-31 03:32 | +15 | HYPE | UP | 0.66 | 0.91 | 2.32 |
| 12-31 03:32 | +10 | HYPE | UP | 0.66 | 0.79 | 1.04 |
| 12-31 03:32 | +5 | HYPE | UP | 0.65 | 0.72 | 0.40 |
| 12-31 03:32 | +10 stop | SOL | UP | 0.50 | 0.68 | 1.46 |
| 12-31 03:32 | +20 | SOL | UP | 0.50 | 0.73 | 1.98 |
| 12-31 03:32 | +15 | SOL | UP | 0.50 | 0.68 | 1.46 |
| 12-31 03:32 | +10 | SOL | UP | 0.50 | 0.68 | 1.46 |
