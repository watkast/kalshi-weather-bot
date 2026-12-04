# Range-Scalp Bot

*Updated Fri Dec 04 13:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78645 | 68604 | 10041 (177) | 1 | $-21285.82 | -4.3% |
| **+10¢** | 58494 | 46744 | 11750 (223) | 1 | $-20088.45 | -5.5% |
| **+15¢** | 48999 | 36348 | 12651 (284) | 1 | $-18061.33 | -5.9% |
| **+20¢** | 43605 | 30290 | 13315 (355) | 1 | $-16389.59 | -6.0% |
| **+10¢ (15¢ stop)** | 95664 | 95428 | 236 (139) | 1 | $-35536.52 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 13:32 | +10 stop | BTC | UP | 0.64 | open |  |
| 12-04 13:32 | +20 | BTC | UP | 0.64 | open |  |
| 12-04 13:32 | +15 | BTC | UP | 0.64 | open |  |
| 12-04 13:32 | +10 | BTC | UP | 0.64 | open |  |
| 12-04 13:32 | +5 | BTC | UP | 0.65 | open |  |
| 12-04 13:28 | +10 stop | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-04 13:28 | +10 stop | BTC | UP | 0.52 | 0.96 | 4.18 |
| 12-04 13:27 | +10 stop | ETH | DOWN | 0.57 | 0.37 | -2.35 |
| 12-04 13:27 | +5 | ETH | DOWN | 0.56 | yes | -5.78 |
| 12-04 13:27 | +10 stop | BTC | DOWN | 0.55 | 0.37 | -2.15 |
| 12-04 13:26 | +10 stop | BNB | DOWN | 0.53 | 0.38 | -1.85 |
| 12-04 13:26 | +5 | BNB | DOWN | 0.53 | 0.61 | 0.45 |
| 12-04 13:26 | +10 | ETH | DOWN | 0.71 | yes | -7.25 |
| 12-04 13:26 | +5 | ETH | DOWN | 0.71 | 0.79 | 0.53 |
| 12-04 13:25 | +10 stop | BNB | UP | 0.43 | 0.59 | 1.25 |
| 12-04 13:25 | +5 | BNB | UP | 0.42 | 0.59 | 1.35 |
| 12-04 13:25 | +10 stop | XRP | DOWN | 0.69 | 0.85 | 1.36 |
| 12-04 13:25 | +10 stop | ETH | UP | 0.41 | 0.54 | 1.00 |
| 12-04 13:25 | +10 | ETH | UP | 0.43 | 0.54 | 0.74 |
| 12-04 13:25 | +5 | ETH | UP | 0.41 | 0.54 | 0.90 |
| 12-04 13:23 | +10 stop | XRP | UP | 0.64 | 0.42 | -2.55 |
| 12-04 13:22 | +10 stop | DOGE | DOWN | 0.67 | 0.84 | 1.44 |
| 12-04 13:22 | +10 stop | BNB | UP | 0.62 | 0.74 | 0.89 |
| 12-04 13:22 | +10 stop | ETH | DOWN | 0.48 | 0.32 | -1.94 |
| 12-04 13:21 | +10 stop | BTC | DOWN | 0.60 | 0.42 | -2.15 |
| 12-04 13:21 | +10 stop | XRP | DOWN | 0.53 | 0.32 | -2.44 |
| 12-04 13:21 | +10 stop | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-04 13:19 | +5 | ETH | UP | 0.66 | 0.74 | 0.50 |
| 12-04 13:19 | +10 stop | BTC | UP | 0.54 | 0.39 | -1.85 |
| 12-04 13:19 | +10 stop | XRP | UP | 0.59 | 0.44 | -1.85 |
| 12-04 13:19 | +10 stop | SOL | UP | 0.62 | 0.43 | -2.25 |
| 12-04 13:19 | +10 stop | DOGE | DOWN | 0.57 | 0.73 | 1.28 |
| 12-04 13:18 | +10 stop | NEAR | DOWN | 0.58 | 0.70 | 0.87 |
| 12-04 13:18 | +10 stop | HYPE | DOWN | 0.61 | 0.74 | 0.99 |
| 12-04 13:18 | +10 stop | ETH | UP | 0.64 | 0.47 | -2.05 |
| 12-04 13:18 | +20 | ETH | UP | 0.64 | 1.00 | 3.39 |
| 12-04 13:18 | +15 | ETH | UP | 0.64 | 1.00 | 3.39 |
| 12-04 13:18 | +10 | ETH | UP | 0.64 | 0.74 | 0.69 |
| 12-04 13:18 | +5 | ETH | UP | 0.64 | 0.70 | 0.28 |
| 12-04 13:18 | +10 stop | DOGE | UP | 0.62 | 0.38 | -2.74 |
