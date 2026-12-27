# Range-Scalp Bot

*Updated Sun Dec 27 16:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103404 | 90259 | 13145 (270) | 0 | $-27441.22 | -4.2% |
| **+10¢** | 76431 | 61015 | 15416 (329) | 0 | $-26216.65 | -5.5% |
| **+15¢** | 63930 | 47366 | 16564 (413) | 1 | $-23391.06 | -5.8% |
| **+20¢** | 56877 | 39441 | 17436 (513) | 1 | $-21081.20 | -5.9% |
| **+10¢ (15¢ stop)** | 124392 | 124026 | 366 (219) | 0 | $-44151.23 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 16:00 | +10 stop | BNB | DOWN | 0.44 | 0.55 | 0.74 |
| 12-27 16:00 | +20 | BNB | DOWN | 0.44 | open |  |
| 12-27 16:00 | +15 | BNB | DOWN | 0.44 | open |  |
| 12-27 16:00 | +10 | BNB | DOWN | 0.44 | 0.55 | 0.74 |
| 12-27 16:00 | +5 | BNB | DOWN | 0.43 | 0.55 | 0.84 |
| 12-27 15:58 | +10 stop | SOL | UP | 0.70 | 0.87 | 1.47 |
| 12-27 15:58 | +10 | SOL | UP | 0.69 | 0.87 | 1.57 |
| 12-27 15:58 | +5 | SOL | UP | 0.71 | 0.87 | 1.37 |
| 12-27 15:55 | +10 stop | XRP | UP | 0.71 | 0.44 | -3.03 |
| 12-27 15:55 | +10 stop | ZEC | DOWN | 0.37 | 0.16 | -2.37 |
| 12-27 15:55 | +10 stop | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-27 15:54 | +10 stop | BTC | UP | 0.61 | 0.73 | 0.89 |
| 12-27 15:54 | +10 stop | DOGE | UP | 0.59 | 0.72 | 0.98 |
| 12-27 15:54 | +10 stop | ZEC | UP | 0.47 | 0.31 | -1.93 |
| 12-27 15:53 | +10 stop | BNB | UP | 0.57 | 0.88 | 2.84 |
| 12-27 15:53 | +10 | BNB | UP | 0.57 | 0.88 | 2.84 |
| 12-27 15:53 | +5 | BNB | UP | 0.58 | 0.63 | 0.15 |
| 12-27 15:53 | +10 stop | NEAR | DOWN | 0.68 | 0.81 | 1.03 |
| 12-27 15:53 | +10 stop | SOL | DOWN | 0.57 | 0.72 | 1.17 |
| 12-27 15:53 | +10 stop | XRP | UP | 0.62 | 0.72 | 0.68 |
| 12-27 15:51 | +10 stop | DOGE | UP | 0.68 | 0.79 | 0.82 |
| 12-27 15:49 | +10 stop | BNB | UP | 0.60 | 0.70 | 0.68 |
| 12-27 15:49 | +20 | BNB | UP | 0.60 | 0.88 | 2.55 |
| 12-27 15:49 | +15 | BNB | UP | 0.60 | 0.88 | 2.55 |
| 12-27 15:49 | +10 | BNB | UP | 0.61 | 0.73 | 0.89 |
| 12-27 15:49 | +5 | BNB | UP | 0.61 | 0.70 | 0.58 |
| 12-27 15:48 | +10 stop | BTC | UP | 0.69 | 0.80 | 0.83 |
| 12-27 15:48 | +10 stop | DOGE | DOWN | 0.55 | 0.37 | -2.15 |
| 12-27 15:48 | +10 stop | NEAR | DOWN | 0.62 | 0.46 | -1.95 |
| 12-27 15:48 | +10 stop | ZEC | DOWN | 0.59 | 0.36 | -2.63 |
| 12-27 15:47 | +10 stop | DOGE | UP | 0.47 | 0.57 | 0.64 |
| 12-27 15:46 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-27 15:46 | +20 | ETH | UP | 0.66 | 0.94 | 2.65 |
| 12-27 15:46 | +15 | ETH | UP | 0.66 | 0.81 | 1.23 |
| 12-27 15:46 | +10 | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-27 15:46 | +5 | ETH | UP | 0.66 | 0.71 | 0.19 |
| 12-27 15:45 | +10 stop | BTC | DOWN | 0.51 | 0.35 | -1.94 |
| 12-27 15:45 | +20 | BTC | DOWN | 0.51 | yes | -5.28 |
| 12-27 15:45 | +15 | BTC | DOWN | 0.51 | yes | -5.28 |
| 12-27 15:45 | +10 | BTC | DOWN | 0.51 | yes | -5.28 |
