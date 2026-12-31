# Range-Scalp Bot

*Updated Thu Dec 31 06:45 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107937 | 94169 | 13768 (283) | 2 | $-28987.40 | -4.3% |
| **+10¢** | 79796 | 63654 | 16142 (352) | 2 | $-27655.62 | -5.5% |
| **+15¢** | 66728 | 49377 | 17351 (443) | 2 | $-24800.93 | -5.9% |
| **+20¢** | 59379 | 41130 | 18249 (545) | 2 | $-22309.25 | -6.0% |
| **+10¢ (15¢ stop)** | 129757 | 129369 | 388 (233) | 0 | $-45819.92 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 06:41 | +20 | ETH | UP | 0.62 | no | -6.37 |
| 12-31 06:41 | +5 | ETH | UP | 0.62 | 0.74 | 0.89 |
| 12-31 06:39 | +10 stop | BTC | UP | 0.59 | 0.41 | -2.14 |
| 12-31 06:39 | +10 | BTC | UP | 0.59 | open |  |
| 12-31 06:39 | +5 | BTC | UP | 0.59 | open |  |
| 12-31 06:39 | +10 stop | NEAR | UP | 0.68 | 0.83 | 1.24 |
| 12-31 06:38 | +10 stop | BTC | UP | 0.61 | 0.72 | 0.78 |
| 12-31 06:38 | +20 | BTC | UP | 0.61 | open |  |
| 12-31 06:38 | +15 | BTC | UP | 0.61 | open |  |
| 12-31 06:38 | +10 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-31 06:38 | +5 | BTC | UP | 0.62 | 0.72 | 0.68 |
| 12-31 06:38 | +10 stop | ETH | UP | 0.71 | 0.55 | -1.93 |
| 12-31 06:38 | +15 | ETH | UP | 0.71 | no | -7.25 |
| 12-31 06:38 | +10 | ETH | UP | 0.71 | no | -7.25 |
| 12-31 06:38 | +5 | ETH | UP | 0.71 | 0.77 | 0.32 |
| 12-31 06:37 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-31 06:34 | +10 stop | BNB | UP | 0.61 | 0.73 | 0.89 |
| 12-31 06:34 | +10 stop | NEAR | UP | 0.69 | 0.48 | -2.42 |
| 12-31 06:34 | +15 | NEAR | UP | 0.69 | 0.84 | 1.26 |
| 12-31 06:34 | +10 | NEAR | UP | 0.68 | 0.83 | 1.24 |
| 12-31 06:34 | +5 | NEAR | UP | 0.67 | 0.83 | 1.34 |
| 12-31 06:33 | +10 stop | BTC | UP | 0.62 | 0.75 | 0.99 |
| 12-31 06:33 | +10 | BTC | UP | 0.61 | 0.71 | 0.68 |
| 12-31 06:33 | +5 | BTC | UP | 0.61 | 0.69 | 0.48 |
| 12-31 06:33 | +10 stop | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-31 06:33 | +10 | ETH | UP | 0.58 | 0.70 | 0.87 |
| 12-31 06:33 | +5 | ETH | UP | 0.61 | 0.70 | 0.58 |
| 12-31 06:33 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-31 06:32 | +10 stop | BNB | DOWN | 0.59 | 0.41 | -2.14 |
| 12-31 06:32 | +10 | BNB | DOWN | 0.59 | open |  |
| 12-31 06:32 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-31 06:32 | +10 stop | XRP | UP | 0.64 | 0.77 | 1.00 |
| 12-31 06:32 | +10 | XRP | UP | 0.65 | 0.77 | 0.91 |
| 12-31 06:32 | +5 | XRP | UP | 0.64 | 0.71 | 0.38 |
| 12-31 06:32 | +10 stop | BTC | UP | 0.50 | 0.63 | 0.95 |
| 12-31 06:32 | +10 | BTC | UP | 0.50 | 0.63 | 0.95 |
| 12-31 06:32 | +5 | BTC | UP | 0.50 | 0.63 | 0.95 |
| 12-31 06:32 | +5 | DOGE | UP | 0.61 | 0.76 | 1.20 |
| 12-31 06:32 | +10 stop | ETH | UP | 0.46 | 0.62 | 1.25 |
| 12-31 06:32 | +10 | ETH | UP | 0.46 | 0.62 | 1.25 |
