# Range-Scalp Bot

*Updated Sun Dec 27 16:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103452 | 90302 | 13150 (270) | 5 | $-27446.15 | -4.2% |
| **+10¢** | 76465 | 61044 | 15421 (329) | 7 | $-26212.96 | -5.5% |
| **+15¢** | 63957 | 47389 | 16568 (413) | 7 | $-23380.22 | -5.8% |
| **+20¢** | 56899 | 39460 | 17439 (513) | 7 | $-21061.31 | -5.9% |
| **+10¢ (15¢ stop)** | 124457 | 124091 | 366 (219) | 2 | $-44178.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 16:41 | +5 | DOGE | DOWN | 0.67 | open |  |
| 12-27 16:41 | +10 stop | DOGE | DOWN | 0.57 | 0.70 | 0.97 |
| 12-27 16:41 | +5 | DOGE | DOWN | 0.57 | 0.64 | 0.35 |
| 12-27 16:41 | +10 stop | HYPE | DOWN | 0.48 | 0.58 | 0.64 |
| 12-27 16:40 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 12-27 16:40 | +10 stop | ETH | UP | 0.60 | open |  |
| 12-27 16:40 | +10 | ETH | UP | 0.59 | open |  |
| 12-27 16:40 | +5 | ETH | UP | 0.59 | open |  |
| 12-27 16:40 | +10 stop | HYPE | UP | 0.46 | 0.60 | 1.05 |
| 12-27 16:40 | +5 | BTC | UP | 0.42 | 0.58 | 1.24 |
| 12-27 16:40 | +10 stop | DOGE | UP | 0.61 | 0.46 | -1.85 |
| 12-27 16:40 | +15 | DOGE | UP | 0.60 | open |  |
| 12-27 16:40 | +10 | DOGE | UP | 0.60 | open |  |
| 12-27 16:40 | +5 | DOGE | UP | 0.59 | 0.67 | 0.47 |
| 12-27 16:39 | +10 stop | BTC | UP | 0.53 | 0.28 | -2.83 |
| 12-27 16:39 | +5 | BTC | UP | 0.53 | 0.61 | 0.45 |
| 12-27 16:39 | +10 stop | XRP | UP | 0.66 | 0.36 | -3.33 |
| 12-27 16:39 | +20 | XRP | UP | 0.66 | open |  |
| 12-27 16:39 | +15 | XRP | UP | 0.66 | open |  |
| 12-27 16:39 | +10 | XRP | UP | 0.66 | open |  |
| 12-27 16:39 | +5 | XRP | UP | 0.66 | open |  |
| 12-27 16:39 | +10 stop | SOL | UP | 0.54 | 0.24 | -3.31 |
| 12-27 16:39 | +5 | SOL | UP | 0.54 | 0.62 | 0.45 |
| 12-27 16:38 | +10 stop | SOL | UP | 0.59 | 0.69 | 0.68 |
| 12-27 16:37 | +10 stop | XRP | UP | 0.64 | 0.83 | 1.63 |
| 12-27 16:37 | +10 stop | HYPE | UP | 0.65 | 0.75 | 0.70 |
| 12-27 16:36 | +10 stop | DOGE | UP | 0.68 | 0.78 | 0.71 |
| 12-27 16:36 | +10 stop | ETH | UP | 0.63 | 0.78 | 1.20 |
| 12-27 16:36 | +10 stop | BTC | UP | 0.59 | 0.69 | 0.68 |
| 12-27 16:36 | +10 stop | ZEC | UP | 0.70 | 0.82 | 0.95 |
| 12-27 16:35 | +10 stop | SOL | DOWN | 0.68 | 0.49 | -2.24 |
| 12-27 16:35 | +10 stop | XRP | DOWN | 0.54 | 0.36 | -2.15 |
| 12-27 16:35 | +10 stop | BTC | DOWN | 0.46 | 0.56 | 0.64 |
| 12-27 16:35 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-27 16:34 | +10 stop | XRP | DOWN | 0.53 | 0.67 | 1.06 |
| 12-27 16:34 | +10 stop | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-27 16:33 | +10 stop | NEAR | UP | 0.59 | 0.72 | 0.98 |
| 12-27 16:33 | +15 | ZEC | UP | 0.71 | 0.86 | 1.26 |
| 12-27 16:32 | +10 stop | ZEC | UP | 0.68 | 0.50 | -2.14 |
| 12-27 16:32 | +10 | ZEC | UP | 0.68 | 0.82 | 1.13 |
