# Range-Scalp Bot

*Updated Thu Dec 24 22:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99248 | 86580 | 12668 (253) | 3 | $-26723.80 | -4.3% |
| **+10¢** | 73443 | 58609 | 14834 (309) | 3 | $-25425.16 | -5.5% |
| **+15¢** | 61467 | 45523 | 15944 (393) | 3 | $-22732.55 | -5.9% |
| **+20¢** | 54658 | 37882 | 16776 (489) | 3 | $-20530.71 | -6.0% |
| **+10¢ (15¢ stop)** | 119627 | 119284 | 343 (203) | 1 | $-42915.16 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 22:37 | +10 stop | NEAR | DOWN | 0.71 | 0.85 | 1.16 |
| 12-24 22:37 | +10 stop | XRP | UP | 0.59 | open |  |
| 12-24 22:36 | +10 stop | DOGE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-24 22:36 | +10 stop | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 22:36 | +15 | BNB | DOWN | 0.64 | 0.87 | 2.05 |
| 12-24 22:36 | +10 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 22:36 | +5 | BNB | DOWN | 0.64 | 0.75 | 0.79 |
| 12-24 22:36 | +10 stop | SOL | DOWN | 0.70 | 0.88 | 1.57 |
| 12-24 22:36 | +15 | SOL | DOWN | 0.70 | 0.88 | 1.57 |
| 12-24 22:36 | +10 | SOL | DOWN | 0.70 | 0.88 | 1.57 |
| 12-24 22:36 | +5 | SOL | DOWN | 0.70 | 0.79 | 0.63 |
| 12-24 22:36 | +20 | DOGE | DOWN | 0.54 | 0.81 | 2.41 |
| 12-24 22:36 | +15 | DOGE | DOWN | 0.54 | 0.71 | 1.37 |
| 12-24 22:36 | +5 | DOGE | DOWN | 0.54 | 0.64 | 0.65 |
| 12-24 22:36 | +10 stop | ZEC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-24 22:35 | +5 | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-24 22:35 | +10 stop | DOGE | DOWN | 0.71 | 0.56 | -1.83 |
| 12-24 22:35 | +10 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 12-24 22:34 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-24 22:34 | +5 | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-24 22:34 | +10 stop | NEAR | UP | 0.68 | 0.49 | -2.24 |
| 12-24 22:34 | +5 | NEAR | UP | 0.68 | open |  |
| 12-24 22:34 | +10 stop | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-24 22:34 | +20 | SOL | DOWN | 0.59 | 0.79 | 1.71 |
| 12-24 22:34 | +15 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-24 22:34 | +10 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-24 22:34 | +5 | SOL | DOWN | 0.59 | 0.67 | 0.47 |
| 12-24 22:34 | +10 stop | XRP | DOWN | 0.67 | 0.48 | -2.24 |
| 12-24 22:34 | +20 | XRP | DOWN | 0.67 | open |  |
| 12-24 22:34 | +15 | XRP | DOWN | 0.67 | open |  |
| 12-24 22:34 | +10 | XRP | DOWN | 0.67 | open |  |
| 12-24 22:34 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-24 22:34 | +10 stop | DOGE | DOWN | 0.51 | 0.64 | 0.95 |
| 12-24 22:34 | +20 | DOGE | DOWN | 0.53 | 0.76 | 1.99 |
| 12-24 22:34 | +15 | DOGE | DOWN | 0.53 | 0.69 | 1.27 |
| 12-24 22:34 | +10 | DOGE | DOWN | 0.53 | 0.64 | 0.75 |
| 12-24 22:34 | +5 | DOGE | DOWN | 0.53 | 0.58 | 0.14 |
| 12-24 22:34 | +10 stop | ZEC | DOWN | 0.52 | 0.64 | 0.85 |
| 12-24 22:34 | +5 | ZEC | DOWN | 0.54 | 0.61 | 0.35 |
| 12-24 22:33 | +10 stop | ZEC | UP | 0.33 | 0.59 | 2.27 |
