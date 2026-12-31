# Range-Scalp Bot

*Updated Thu Dec 31 01:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107591 | 93867 | 13724 (283) | 4 | $-28880.44 | -4.3% |
| **+10¢** | 79540 | 63453 | 16087 (352) | 3 | $-27516.29 | -5.5% |
| **+15¢** | 66524 | 49230 | 17294 (443) | 3 | $-24664.28 | -5.9% |
| **+20¢** | 59198 | 41009 | 18189 (545) | 3 | $-22186.27 | -6.0% |
| **+10¢ (15¢ stop)** | 129387 | 128999 | 388 (233) | 0 | $-45748.49 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 01:57 | +5 | SOL | UP | 0.55 | 0.63 | 0.45 |
| 12-31 01:57 | +10 stop | SOL | UP | 0.66 | 0.39 | -3.02 |
| 12-31 01:57 | +10 | SOL | UP | 0.62 | 0.74 | 0.89 |
| 12-31 01:57 | +5 | SOL | UP | 0.60 | 0.69 | 0.58 |
| 12-31 01:56 | +10 stop | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-31 01:56 | +20 | SOL | UP | 0.58 | 0.82 | 2.11 |
| 12-31 01:56 | +15 | SOL | UP | 0.58 | 0.74 | 1.28 |
| 12-31 01:56 | +10 | SOL | UP | 0.58 | 0.69 | 0.77 |
| 12-31 01:56 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-31 01:51 | +10 stop | NEAR | DOWN | 0.55 | 0.33 | -2.54 |
| 12-31 01:51 | +5 | NEAR | DOWN | 0.56 | open |  |
| 12-31 01:51 | +10 stop | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-31 01:50 | +10 stop | SOL | DOWN | 0.56 | 0.39 | -2.05 |
| 12-31 01:50 | +10 stop | XRP | DOWN | 0.56 | 0.34 | -2.54 |
| 12-31 01:50 | +10 stop | ZEC | DOWN | 0.56 | 0.28 | -3.12 |
| 12-31 01:50 | +15 | BNB | DOWN | 0.66 | open |  |
| 12-31 01:50 | +5 | XRP | DOWN | 0.62 | open |  |
| 12-31 01:50 | +10 stop | BNB | DOWN | 0.70 | 0.39 | -3.42 |
| 12-31 01:49 | +10 stop | SOL | UP | 0.53 | 0.37 | -1.95 |
| 12-31 01:48 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-31 01:48 | +5 | BNB | DOWN | 0.66 | open |  |
| 12-31 01:47 | +5 | NEAR | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 01:46 | +10 stop | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-31 01:46 | +20 | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-31 01:46 | +15 | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-31 01:46 | +10 | ETH | UP | 0.63 | 0.83 | 1.73 |
| 12-31 01:46 | +5 | ETH | UP | 0.63 | 0.69 | 0.28 |
| 12-31 01:46 | +10 stop | ZEC | UP | 0.69 | 0.46 | -2.63 |
| 12-31 01:46 | +20 | ZEC | UP | 0.69 | 0.89 | 1.78 |
| 12-31 01:46 | +15 | ZEC | UP | 0.69 | 0.89 | 1.78 |
| 12-31 01:46 | +10 | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-31 01:46 | +5 | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 12-31 01:46 | +10 stop | DOGE | UP | 0.64 | 0.43 | -2.45 |
| 12-31 01:46 | +20 | DOGE | UP | 0.65 | 0.87 | 1.96 |
| 12-31 01:46 | +15 | DOGE | UP | 0.65 | 0.82 | 1.43 |
| 12-31 01:46 | +10 | DOGE | UP | 0.66 | 0.79 | 1.02 |
| 12-31 01:46 | +5 | DOGE | UP | 0.66 | 0.72 | 0.29 |
| 12-31 01:46 | +10 stop | SOL | UP | 0.69 | 0.53 | -1.93 |
| 12-31 01:46 | +20 | SOL | UP | 0.69 | 0.89 | 1.78 |
| 12-31 01:46 | +15 | SOL | UP | 0.69 | 0.87 | 1.57 |
