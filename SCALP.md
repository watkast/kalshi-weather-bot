# Range-Scalp Bot

*Updated Thu Dec 24 11:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98579 | 86018 | 12561 (253) | 1 | $-26391.65 | -4.3% |
| **+10¢** | 72947 | 58234 | 14713 (309) | 4 | $-25085.06 | -5.5% |
| **+15¢** | 61070 | 45250 | 15820 (393) | 6 | $-22414.15 | -5.9% |
| **+20¢** | 54303 | 37661 | 16642 (487) | 6 | $-20195.72 | -5.9% |
| **+10¢ (15¢ stop)** | 118864 | 118521 | 343 (203) | 3 | $-42702.63 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 11:10 | +5 | BNB | UP | 0.54 | 0.60 | 0.25 |
| 12-24 11:09 | +5 | DOGE | DOWN | 0.63 | 0.72 | 0.58 |
| 12-24 11:09 | +10 stop | BTC | UP | 0.57 | 0.31 | -2.93 |
| 12-24 11:09 | +10 stop | BNB | UP | 0.62 | open |  |
| 12-24 11:09 | +10 | BNB | UP | 0.62 | open |  |
| 12-24 11:09 | +5 | BNB | UP | 0.61 | 0.67 | 0.27 |
| 12-24 11:08 | +10 stop | DOGE | DOWN | 0.55 | 0.72 | 1.37 |
| 12-24 11:08 | +10 | DOGE | DOWN | 0.55 | 0.72 | 1.37 |
| 12-24 11:08 | +5 | DOGE | DOWN | 0.55 | 0.61 | 0.25 |
| 12-24 11:08 | +10 stop | NEAR | UP | 0.70 | open |  |
| 12-24 11:08 | +10 stop | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 11:08 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-24 11:08 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-24 11:08 | +10 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 11:08 | +5 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 11:08 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-24 11:08 | +10 stop | ZEC | DOWN | 0.60 | open |  |
| 12-24 11:08 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-24 11:08 | +5 | ZEC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-24 11:07 | +10 stop | NEAR | DOWN | 0.68 | 0.46 | -2.54 |
| 12-24 11:06 | +5 | SOL | UP | 0.56 | 0.67 | 0.76 |
| 12-24 11:05 | +10 stop | BTC | DOWN | 0.67 | 0.45 | -2.54 |
| 12-24 11:05 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-24 11:05 | +15 | BTC | DOWN | 0.68 | open |  |
| 12-24 11:05 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-24 11:05 | +5 | BTC | DOWN | 0.68 | 0.75 | 0.40 |
| 12-24 11:05 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-24 11:05 | +10 | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-24 11:05 | +5 | DOGE | DOWN | 0.70 | 0.79 | 0.63 |
| 12-24 11:05 | +10 stop | NEAR | UP | 0.59 | 0.39 | -2.34 |
| 12-24 11:05 | +10 stop | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-24 11:05 | +10 | SOL | UP | 0.57 | 0.67 | 0.66 |
| 12-24 11:05 | +5 | SOL | UP | 0.55 | 0.64 | 0.51 |
| 12-24 11:04 | +10 stop | ZEC | DOWN | 0.67 | 0.52 | -1.84 |
| 12-24 11:04 | +10 | ZEC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-24 11:04 | +5 | ZEC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-24 11:03 | +5 | SOL | DOWN | 0.64 | 0.71 | 0.38 |
| 12-24 11:03 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-24 11:03 | +10 stop | SOL | DOWN | 0.61 | 0.71 | 0.68 |
| 12-24 11:03 | +15 | SOL | DOWN | 0.61 | open |  |
