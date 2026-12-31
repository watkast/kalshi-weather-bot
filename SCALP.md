# Range-Scalp Bot

*Updated Thu Dec 31 11:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108080 | 94289 | 13791 (284) | 2 | $-29061.83 | -4.3% |
| **+10¢** | 79896 | 63730 | 16166 (354) | 3 | $-27699.32 | -5.5% |
| **+15¢** | 66810 | 49431 | 17379 (446) | 3 | $-24857.81 | -5.9% |
| **+20¢** | 59452 | 41173 | 18279 (548) | 3 | $-22362.90 | -6.0% |
| **+10¢ (15¢ stop)** | 129933 | 129543 | 390 (235) | 0 | $-45906.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 11:24 | +10 stop | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-31 11:24 | +15 | XRP | DOWN | 0.60 | 0.75 | 1.19 |
| 12-31 11:24 | +10 | XRP | DOWN | 0.60 | 0.74 | 1.09 |
| 12-31 11:24 | +5 | XRP | DOWN | 0.60 | 0.69 | 0.58 |
| 12-31 11:23 | +10 stop | SOL | UP | 0.56 | 0.70 | 1.07 |
| 12-31 11:23 | +10 | BTC | DOWN | 0.59 | 0.85 | 2.34 |
| 12-31 11:23 | +5 | BTC | DOWN | 0.59 | 0.67 | 0.47 |
| 12-31 11:21 | +10 stop | SOL | DOWN | 0.64 | 0.41 | -2.64 |
| 12-31 11:21 | +10 stop | BTC | DOWN | 0.64 | 0.45 | -2.25 |
| 12-31 11:20 | +10 stop | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-31 11:20 | +10 stop | XRP | DOWN | 0.59 | 0.72 | 0.98 |
| 12-31 11:20 | +10 stop | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-31 11:20 | +10 stop | ZEC | DOWN | 0.70 | 0.89 | 1.68 |
| 12-31 11:20 | +10 stop | SOL | UP | 0.65 | 0.46 | -2.24 |
| 12-31 11:20 | +5 | SOL | UP | 0.65 | 0.70 | 0.19 |
| 12-31 11:19 | +10 stop | XRP | UP | 0.64 | 0.49 | -1.85 |
| 12-31 11:18 | +10 stop | ZEC | DOWN | 0.55 | 0.65 | 0.67 |
| 12-31 11:18 | +10 stop | BNB | UP | 0.65 | 0.44 | -2.44 |
| 12-31 11:17 | +10 stop | DOGE | UP | 0.66 | 0.45 | -2.44 |
| 12-31 11:17 | +5 | XRP | DOWN | 0.58 | 0.65 | 0.36 |
| 12-31 11:17 | +10 stop | BNB | UP | 0.53 | 0.63 | 0.65 |
| 12-31 11:17 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-31 11:17 | +10 stop | HYPE | UP | 0.62 | 0.83 | 1.83 |
| 12-31 11:17 | +10 stop | SOL | UP | 0.56 | 0.69 | 0.97 |
| 12-31 11:17 | +5 | SOL | UP | 0.54 | 0.69 | 1.17 |
| 12-31 11:16 | +5 | NEAR | DOWN | 0.67 | 0.75 | 0.50 |
| 12-31 11:16 | +10 stop | DOGE | DOWN | 0.60 | 0.39 | -2.44 |
| 12-31 11:16 | +20 | DOGE | DOWN | 0.60 | 0.84 | 2.13 |
| 12-31 11:16 | +15 | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-31 11:16 | +10 | DOGE | DOWN | 0.60 | 0.75 | 1.19 |
| 12-31 11:16 | +5 | DOGE | DOWN | 0.60 | 0.69 | 0.58 |
| 12-31 11:16 | +10 stop | BNB | DOWN | 0.62 | 0.38 | -2.74 |
| 12-31 11:16 | +20 | BNB | DOWN | 0.62 | 0.83 | 1.83 |
| 12-31 11:16 | +15 | BNB | DOWN | 0.62 | 0.77 | 1.20 |
| 12-31 11:16 | +10 | BNB | DOWN | 0.62 | 0.74 | 0.89 |
| 12-31 11:16 | +5 | BNB | DOWN | 0.62 | 0.69 | 0.38 |
| 12-31 11:16 | +10 stop | ZEC | DOWN | 0.68 | 0.52 | -1.94 |
| 12-31 11:16 | +20 | ZEC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-31 11:16 | +15 | ZEC | DOWN | 0.68 | 0.89 | 1.87 |
| 12-31 11:16 | +10 | ZEC | DOWN | 0.68 | 0.79 | 0.82 |
