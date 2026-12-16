# Range-Scalp Bot

*Updated Wed Dec 16 20:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87612 | 76389 | 11223 (224) | 0 | $-23791.42 | -4.3% |
| **+10¢** | 65035 | 51918 | 13117 (279) | 0 | $-22363.54 | -5.5% |
| **+15¢** | 54435 | 40314 | 14121 (353) | 0 | $-20196.38 | -5.9% |
| **+20¢** | 48450 | 33595 | 14855 (433) | 0 | $-18246.35 | -6.0% |
| **+10¢ (15¢ stop)** | 106114 | 105814 | 300 (182) | 0 | $-38782.23 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 19:55 | +10 stop | HYPE | UP | 0.63 | 0.79 | 1.31 |
| 12-16 19:55 | +20 | HYPE | UP | 0.63 | 0.88 | 2.25 |
| 12-16 19:55 | +15 | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-16 19:55 | +10 | HYPE | UP | 0.64 | 0.79 | 1.21 |
| 12-16 19:55 | +5 | HYPE | UP | 0.64 | 0.79 | 1.25 |
| 12-16 19:53 | +10 stop | ZEC | UP | 0.67 | 0.50 | -2.04 |
| 12-16 19:50 | +10 stop | ZEC | UP | 0.69 | 0.81 | 0.94 |
| 12-16 19:49 | +10 stop | ZEC | UP | 0.61 | 0.73 | 0.89 |
| 12-16 19:48 | +10 stop | NEAR | UP | 0.59 | 0.78 | 1.60 |
| 12-16 19:48 | +10 stop | ZEC | DOWN | 0.55 | 0.34 | -2.44 |
| 12-16 19:48 | +15 | ZEC | DOWN | 0.55 | yes | -5.68 |
| 12-16 19:48 | +10 | ZEC | DOWN | 0.55 | yes | -5.68 |
| 12-16 19:48 | +5 | ZEC | DOWN | 0.55 | yes | -5.68 |
| 12-16 19:47 | +10 stop | BTC | UP | 0.58 | 0.72 | 1.07 |
| 12-16 19:47 | +20 | BTC | UP | 0.58 | 0.87 | 2.64 |
| 12-16 19:47 | +15 | BTC | UP | 0.58 | 0.87 | 2.64 |
| 12-16 19:47 | +10 | BTC | UP | 0.58 | 0.72 | 1.07 |
| 12-16 19:47 | +5 | BTC | UP | 0.56 | 0.65 | 0.56 |
| 12-16 19:47 | +5 | DOGE | DOWN | 0.54 | yes | -5.58 |
| 12-16 19:47 | +5 | ZEC | DOWN | 0.55 | 0.64 | 0.57 |
| 12-16 19:47 | +10 stop | DOGE | DOWN | 0.53 | 0.31 | -2.50 |
| 12-16 19:47 | +20 | DOGE | DOWN | 0.53 | yes | -5.46 |
| 12-16 19:47 | +15 | DOGE | DOWN | 0.53 | yes | -5.46 |
| 12-16 19:47 | +10 | DOGE | DOWN | 0.52 | yes | -5.40 |
| 12-16 19:47 | +5 | DOGE | DOWN | 0.51 | 0.57 | 0.27 |
| 12-16 19:47 | +10 stop | BNB | UP | 0.66 | 0.83 | 1.44 |
| 12-16 19:47 | +20 | BNB | UP | 0.66 | 0.86 | 1.75 |
| 12-16 19:47 | +15 | BNB | UP | 0.66 | 0.83 | 1.44 |
| 12-16 19:47 | +10 | BNB | UP | 0.66 | 0.83 | 1.44 |
| 12-16 19:47 | +5 | BNB | UP | 0.66 | 0.73 | 0.40 |
| 12-16 19:47 | +10 stop | NEAR | DOWN | 0.61 | 0.42 | -2.25 |
| 12-16 19:47 | +20 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-16 19:47 | +15 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-16 19:47 | +10 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-16 19:47 | +5 | NEAR | DOWN | 0.61 | yes | -6.27 |
| 12-16 19:47 | +10 stop | ZEC | DOWN | 0.49 | 0.64 | 1.15 |
| 12-16 19:47 | +20 | ZEC | DOWN | 0.48 | yes | -4.98 |
| 12-16 19:47 | +15 | ZEC | DOWN | 0.48 | 0.64 | 1.25 |
| 12-16 19:47 | +10 | ZEC | DOWN | 0.50 | 0.64 | 1.05 |
| 12-16 19:47 | +5 | ZEC | DOWN | 0.50 | 0.58 | 0.44 |
