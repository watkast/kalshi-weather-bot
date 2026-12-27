# Range-Scalp Bot

*Updated Sun Dec 27 13:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103232 | 90102 | 13130 (270) | 3 | $-27429.75 | -4.2% |
| **+10¢** | 76297 | 60899 | 15398 (329) | 2 | $-26230.46 | -5.5% |
| **+15¢** | 63810 | 47267 | 16543 (413) | 6 | $-23423.04 | -5.9% |
| **+20¢** | 56770 | 39358 | 17412 (513) | 5 | $-21107.89 | -5.9% |
| **+10¢ (15¢ stop)** | 124212 | 123846 | 366 (219) | 1 | $-44166.87 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 13:28 | +10 stop | BNB | UP | 0.68 | open |  |
| 12-27 13:27 | +10 | XRP | UP | 0.68 | open |  |
| 12-27 13:27 | +5 | XRP | UP | 0.68 | open |  |
| 12-27 13:27 | +5 | ZEC | DOWN | 0.57 | 0.62 | 0.15 |
| 12-27 13:27 | +10 stop | XRP | UP | 0.70 | 0.35 | -3.81 |
| 12-27 13:27 | +15 | XRP | UP | 0.70 | open |  |
| 12-27 13:26 | +10 stop | NEAR | DOWN | 0.53 | 0.81 | 2.51 |
| 12-27 13:26 | +10 | NEAR | DOWN | 0.54 | 0.81 | 2.41 |
| 12-27 13:26 | +5 | NEAR | DOWN | 0.54 | 0.81 | 2.41 |
| 12-27 13:25 | +10 stop | ZEC | UP | 0.34 | 0.45 | 0.76 |
| 12-27 13:25 | +5 | ZEC | UP | 0.34 | 0.42 | 0.46 |
| 12-27 13:25 | +10 stop | NEAR | UP | 0.43 | 0.68 | 2.16 |
| 12-27 13:24 | +10 stop | DOGE | DOWN | 0.51 | 0.62 | 0.75 |
| 12-27 13:23 | +10 stop | NEAR | DOWN | 0.68 | 0.53 | -1.84 |
| 12-27 13:22 | +10 stop | ZEC | DOWN | 0.68 | 0.45 | -2.64 |
| 12-27 13:22 | +10 stop | DOGE | UP | 0.56 | 0.38 | -2.15 |
| 12-27 13:21 | +10 stop | BTC | UP | 0.65 | 0.79 | 1.12 |
| 12-27 13:21 | +10 stop | ETH | DOWN | 0.60 | 0.41 | -2.24 |
| 12-27 13:21 | +10 stop | XRP | UP | 0.59 | 0.74 | 1.19 |
| 12-27 13:21 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-27 13:21 | +10 stop | HYPE | DOWN | 0.65 | 0.41 | -2.72 |
| 12-27 13:21 | +10 stop | NEAR | DOWN | 0.61 | 0.72 | 0.78 |
| 12-27 13:20 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-27 13:20 | +10 stop | ZEC | DOWN | 0.68 | 0.50 | -2.14 |
| 12-27 13:20 | +10 | ZEC | DOWN | 0.70 | 0.93 | 2.07 |
| 12-27 13:20 | +10 stop | BNB | DOWN | 0.58 | 0.43 | -1.86 |
| 12-27 13:20 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-27 13:20 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-27 13:20 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-27 13:20 | +5 | BNB | DOWN | 0.58 | 0.63 | 0.15 |
| 12-27 13:20 | +10 stop | NEAR | UP | 0.58 | 0.35 | -2.64 |
| 12-27 13:20 | +10 | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-27 13:20 | +5 | NEAR | UP | 0.58 | 0.68 | 0.66 |
| 12-27 13:19 | +10 | DOGE | UP | 0.62 | 0.75 | 0.99 |
| 12-27 13:19 | +5 | DOGE | UP | 0.62 | 0.75 | 0.99 |
| 12-27 13:19 | +10 stop | DOGE | UP | 0.66 | 0.49 | -2.04 |
| 12-27 13:19 | +15 | DOGE | UP | 0.68 | open |  |
| 12-27 13:19 | +5 | HYPE | UP | 0.63 | 0.78 | 1.20 |
| 12-27 13:18 | +10 stop | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-27 13:18 | +10 stop | ETH | DOWN | 0.59 | 0.69 | 0.68 |
