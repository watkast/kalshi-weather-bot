# Range-Scalp Bot

*Updated Sun Dec 27 15:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103328 | 90195 | 13133 (270) | 2 | $-27404.43 | -4.2% |
| **+10¢** | 76373 | 60972 | 15401 (329) | 2 | $-26173.34 | -5.5% |
| **+15¢** | 63881 | 47332 | 16549 (413) | 2 | $-23357.58 | -5.8% |
| **+20¢** | 56834 | 39416 | 17418 (513) | 3 | $-21029.46 | -5.9% |
| **+10¢ (15¢ stop)** | 124296 | 123930 | 366 (219) | 0 | $-44123.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 14:56 | +10 stop | DOGE | DOWN | 0.62 | 0.74 | 0.84 |
| 12-27 14:56 | +20 | DOGE | DOWN | 0.60 | 0.81 | 1.77 |
| 12-27 14:56 | +15 | DOGE | DOWN | 0.60 | 0.81 | 1.77 |
| 12-27 14:56 | +10 | DOGE | DOWN | 0.60 | 0.74 | 1.09 |
| 12-27 14:56 | +5 | DOGE | DOWN | 0.60 | 0.74 | 1.09 |
| 12-27 14:55 | +10 stop | SOL | DOWN | 0.58 | 0.73 | 1.18 |
| 12-27 14:53 | +10 stop | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-27 14:53 | +20 | BNB | UP | 0.64 | open |  |
| 12-27 14:53 | +15 | BNB | UP | 0.64 | 0.81 | 1.42 |
| 12-27 14:53 | +10 | BNB | UP | 0.64 | 0.74 | 0.69 |
| 12-27 14:53 | +5 | BNB | UP | 0.64 | 0.71 | 0.38 |
| 12-27 14:53 | +10 stop | BTC | UP | 0.68 | 0.49 | -2.24 |
| 12-27 14:53 | +20 | BTC | UP | 0.68 | open |  |
| 12-27 14:53 | +15 | BTC | UP | 0.68 | open |  |
| 12-27 14:53 | +10 | BTC | UP | 0.68 | open |  |
| 12-27 14:53 | +5 | BTC | UP | 0.69 | open |  |
| 12-27 14:53 | +10 stop | SOL | UP | 0.66 | 0.41 | -2.83 |
| 12-27 14:53 | +15 | SOL | UP | 0.66 | open |  |
| 12-27 14:53 | +10 | SOL | UP | 0.66 | open |  |
| 12-27 14:53 | +5 | SOL | UP | 0.68 | open |  |
| 12-27 14:53 | +10 stop | ZEC | UP | 0.66 | 0.32 | -3.72 |
| 12-27 14:52 | +10 stop | XRP | UP | 0.66 | 0.80 | 1.12 |
| 12-27 14:51 | +10 stop | NEAR | UP | 0.71 | 0.89 | 1.58 |
| 12-27 14:51 | +10 | NEAR | UP | 0.71 | 0.89 | 1.58 |
| 12-27 14:51 | +10 stop | BNB | UP | 0.65 | 0.79 | 1.12 |
| 12-27 14:51 | +15 | BNB | UP | 0.65 | 0.81 | 1.33 |
| 12-27 14:51 | +10 | BNB | UP | 0.65 | 0.79 | 1.12 |
| 12-27 14:51 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-27 14:51 | +20 | BTC | UP | 0.59 | 0.81 | 1.92 |
| 12-27 14:51 | +15 | BTC | UP | 0.59 | 0.77 | 1.50 |
| 12-27 14:51 | +5 | BTC | UP | 0.59 | 0.77 | 1.50 |
| 12-27 14:50 | +10 stop | ZEC | UP | 0.57 | 0.67 | 0.66 |
| 12-27 14:49 | +10 stop | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-27 14:49 | +10 | BTC | UP | 0.69 | 0.81 | 0.94 |
| 12-27 14:49 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-27 14:49 | +5 | SOL | UP | 0.63 | 0.77 | 1.10 |
| 12-27 14:48 | +5 | NEAR | UP | 0.67 | 0.75 | 0.50 |
| 12-27 14:48 | +5 | SOL | UP | 0.60 | 0.65 | 0.17 |
| 12-27 14:47 | +5 | BNB | UP | 0.67 | 0.74 | 0.40 |
| 12-27 14:47 | +5 | BTC | UP | 0.64 | 0.69 | 0.18 |
