# Range-Scalp Bot

*Updated Fri Dec 11 08:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84341 | 73563 | 10778 (208) | 1 | $-22814.52 | -4.3% |
| **+10¢** | 62626 | 50006 | 12620 (261) | 1 | $-21585.55 | -5.5% |
| **+15¢** | 52423 | 38831 | 13592 (327) | 2 | $-19580.08 | -6.0% |
| **+20¢** | 46656 | 32364 | 14292 (404) | 2 | $-17652.70 | -6.0% |
| **+10¢ (15¢ stop)** | 102334 | 102057 | 277 (168) | 0 | $-37708.31 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 08:25 | +10 stop | NEAR | UP | 0.64 | 0.81 | 1.42 |
| 12-11 08:25 | +10 | NEAR | UP | 0.64 | 0.81 | 1.42 |
| 12-11 08:25 | +5 | NEAR | UP | 0.64 | 0.70 | 0.28 |
| 12-11 08:25 | +10 stop | DOGE | UP | 0.56 | 0.66 | 0.66 |
| 12-11 08:24 | +10 stop | XRP | DOWN | 0.64 | 0.85 | 1.84 |
| 12-11 08:23 | +10 stop | DOGE | UP | 0.67 | 0.49 | -2.13 |
| 12-11 08:22 | +10 stop | DOGE | UP | 0.44 | 0.55 | 0.74 |
| 12-11 08:22 | +10 stop | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-11 08:21 | +10 stop | NEAR | UP | 0.59 | 0.76 | 1.40 |
| 12-11 08:20 | +10 stop | DOGE | DOWN | 0.66 | 0.41 | -2.83 |
| 12-11 08:20 | +15 | DOGE | DOWN | 0.66 | open |  |
| 12-11 08:20 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-11 08:20 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-11 08:19 | +15 | ETH | DOWN | 0.68 | 0.86 | 1.55 |
| 12-11 08:19 | +10 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-11 08:19 | +5 | BNB | DOWN | 0.70 | 0.75 | 0.21 |
| 12-11 08:19 | +10 stop | ETH | DOWN | 0.71 | 0.81 | 0.74 |
| 12-11 08:19 | +10 stop | XRP | DOWN | 0.69 | 0.54 | -1.83 |
| 12-11 08:19 | +10 | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-11 08:19 | +10 stop | HYPE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-11 08:19 | +20 | HYPE | DOWN | 0.66 | 0.87 | 1.86 |
| 12-11 08:19 | +15 | HYPE | DOWN | 0.66 | 0.87 | 1.86 |
| 12-11 08:19 | +10 | HYPE | DOWN | 0.66 | 0.78 | 0.91 |
| 12-11 08:19 | +5 | HYPE | DOWN | 0.66 | 0.74 | 0.50 |
| 12-11 08:18 | +5 | XRP | DOWN | 0.68 | 0.85 | 1.45 |
| 12-11 08:18 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-11 08:18 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-11 08:18 | +5 | BNB | DOWN | 0.61 | 0.67 | 0.27 |
| 12-11 08:18 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-11 08:18 | +10 stop | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-11 08:18 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-11 08:18 | +15 | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-11 08:18 | +10 | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-11 08:18 | +5 | DOGE | DOWN | 0.61 | 0.77 | 1.30 |
| 12-11 08:17 | +10 stop | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-11 08:17 | +20 | XRP | DOWN | 0.56 | 0.85 | 2.63 |
| 12-11 08:17 | +15 | XRP | DOWN | 0.56 | 0.71 | 1.17 |
| 12-11 08:17 | +10 | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-11 08:17 | +5 | XRP | DOWN | 0.56 | 0.61 | 0.15 |
| 12-11 08:17 | +5 | BNB | DOWN | 0.60 | 0.68 | 0.47 |
