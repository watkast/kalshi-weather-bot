# Range-Scalp Bot

*Updated Tue Dec 08 09:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82414 | 71870 | 10544 (195) | 1 | $-22431.46 | -4.3% |
| **+10¢** | 61241 | 48905 | 12336 (243) | 1 | $-21201.83 | -5.5% |
| **+15¢** | 51286 | 38012 | 13274 (308) | 1 | $-19094.92 | -5.9% |
| **+20¢** | 45652 | 31684 | 13968 (383) | 1 | $-17301.79 | -6.0% |
| **+10¢ (15¢ stop)** | 100103 | 99841 | 262 (156) | 0 | $-36989.15 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 09:21 | +10 stop | NEAR | UP | 0.61 | 0.72 | 0.78 |
| 12-08 09:21 | +5 | HYPE | UP | 0.71 | 0.76 | 0.22 |
| 12-08 09:20 | +10 stop | HYPE | UP | 0.54 | 0.72 | 1.48 |
| 12-08 09:20 | +20 | HYPE | UP | 0.51 | 0.72 | 1.77 |
| 12-08 09:20 | +15 | HYPE | UP | 0.52 | 0.72 | 1.67 |
| 12-08 09:20 | +10 | HYPE | UP | 0.52 | 0.62 | 0.65 |
| 12-08 09:20 | +5 | HYPE | UP | 0.51 | 0.61 | 0.65 |
| 12-08 09:20 | +10 stop | DOGE | UP | 0.67 | 0.92 | 2.29 |
| 12-08 09:20 | +20 | DOGE | UP | 0.67 | 0.92 | 2.29 |
| 12-08 09:20 | +15 | DOGE | UP | 0.67 | 0.92 | 2.29 |
| 12-08 09:20 | +10 | DOGE | UP | 0.67 | 0.92 | 2.29 |
| 12-08 09:20 | +5 | DOGE | UP | 0.67 | 0.74 | 0.40 |
| 12-08 09:19 | +10 stop | NEAR | DOWN | 0.54 | 0.38 | -1.95 |
| 12-08 09:19 | +20 | NEAR | DOWN | 0.54 | open |  |
| 12-08 09:19 | +15 | NEAR | DOWN | 0.54 | open |  |
| 12-08 09:19 | +10 | NEAR | DOWN | 0.54 | open |  |
| 12-08 09:19 | +5 | NEAR | DOWN | 0.54 | open |  |
| 12-08 09:16 | +10 stop | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-08 09:16 | +20 | ETH | UP | 0.65 | 0.87 | 1.96 |
| 12-08 09:16 | +15 | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-08 09:16 | +10 | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-08 09:16 | +5 | ETH | UP | 0.65 | 0.73 | 0.50 |
| 12-08 09:16 | +10 stop | XRP | UP | 0.69 | 0.83 | 1.15 |
| 12-08 09:16 | +20 | XRP | UP | 0.69 | 0.89 | 1.78 |
| 12-08 09:16 | +15 | XRP | UP | 0.69 | 0.84 | 1.25 |
| 12-08 09:16 | +10 | XRP | UP | 0.69 | 0.83 | 1.15 |
| 12-08 09:16 | +5 | XRP | UP | 0.69 | 0.76 | 0.42 |
| 12-08 09:16 | +10 stop | BTC | UP | 0.67 | 0.78 | 0.81 |
| 12-08 09:16 | +20 | BTC | UP | 0.67 | 0.89 | 1.97 |
| 12-08 09:16 | +15 | BTC | UP | 0.67 | 0.84 | 1.44 |
| 12-08 09:16 | +10 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-08 09:16 | +5 | BTC | UP | 0.66 | 0.78 | 0.91 |
| 12-08 09:13 | +10 stop | HYPE | UP | 0.40 | 0.68 | 2.52 |
| 12-08 09:12 | +10 stop | XRP | DOWN | 0.71 | 0.50 | -2.43 |
| 12-08 09:12 | +10 stop | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-08 09:12 | +5 | ETH | UP | 0.54 | 0.64 | 0.65 |
| 12-08 09:11 | +10 stop | NEAR | DOWN | 0.60 | 0.73 | 0.99 |
| 12-08 09:11 | +5 | NEAR | DOWN | 0.62 | 0.68 | 0.28 |
| 12-08 09:11 | +10 stop | HYPE | UP | 0.47 | 0.60 | 0.95 |
| 12-08 09:10 | +10 stop | ETH | UP | 0.63 | 0.77 | 1.10 |
