# Range-Scalp Bot

*Updated Sun Dec 27 10:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102999 | 89891 | 13108 (270) | 4 | $-27412.22 | -4.2% |
| **+10¢** | 76131 | 60759 | 15372 (329) | 4 | $-26221.11 | -5.5% |
| **+15¢** | 63675 | 47160 | 16515 (413) | 4 | $-23426.33 | -5.9% |
| **+20¢** | 56647 | 39265 | 17382 (513) | 4 | $-21114.49 | -5.9% |
| **+10¢ (15¢ stop)** | 123930 | 123564 | 366 (219) | 3 | $-44081.00 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 10:24 | +10 stop | SOL | UP | 0.67 | open |  |
| 12-27 10:24 | +5 | SOL | UP | 0.67 | open |  |
| 12-27 10:24 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-27 10:22 | +10 stop | NEAR | UP | 0.51 | open |  |
| 12-27 10:19 | +10 stop | SOL | UP | 0.59 | 0.72 | 0.98 |
| 12-27 10:17 | +10 stop | HYPE | UP | 0.63 | 0.46 | -2.05 |
| 12-27 10:17 | +10 stop | NEAR | UP | 0.67 | 0.52 | -1.84 |
| 12-27 10:17 | +20 | NEAR | UP | 0.67 | open |  |
| 12-27 10:17 | +15 | NEAR | UP | 0.66 | open |  |
| 12-27 10:17 | +10 | NEAR | UP | 0.66 | open |  |
| 12-27 10:17 | +5 | NEAR | UP | 0.66 | open |  |
| 12-27 10:17 | +10 stop | ZEC | UP | 0.60 | 0.43 | -2.05 |
| 12-27 10:17 | +20 | ZEC | UP | 0.61 | open |  |
| 12-27 10:17 | +15 | ZEC | UP | 0.61 | open |  |
| 12-27 10:17 | +10 | ZEC | UP | 0.61 | open |  |
| 12-27 10:17 | +5 | ZEC | UP | 0.61 | open |  |
| 12-27 10:16 | +10 stop | HYPE | UP | 0.70 | 0.52 | -2.13 |
| 12-27 10:16 | +20 | HYPE | UP | 0.70 | open |  |
| 12-27 10:16 | +15 | HYPE | UP | 0.70 | open |  |
| 12-27 10:16 | +10 | HYPE | UP | 0.70 | open |  |
| 12-27 10:16 | +5 | HYPE | UP | 0.70 | open |  |
| 12-27 10:16 | +10 stop | SOL | UP | 0.67 | 0.51 | -1.94 |
| 12-27 10:16 | +20 | SOL | UP | 0.67 | open |  |
| 12-27 10:16 | +15 | SOL | UP | 0.67 | open |  |
| 12-27 10:16 | +10 | SOL | UP | 0.67 | open |  |
| 12-27 10:16 | +5 | SOL | UP | 0.67 | 0.72 | 0.19 |
| 12-27 10:10 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 10:07 | +10 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-27 10:07 | +5 | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 12-27 10:07 | +10 stop | HYPE | DOWN | 0.43 | 0.67 | 2.06 |
| 12-27 10:07 | +10 | HYPE | DOWN | 0.43 | 0.67 | 2.06 |
| 12-27 10:07 | +5 | HYPE | DOWN | 0.44 | 0.67 | 1.96 |
| 12-27 10:06 | +10 stop | HYPE | UP | 0.43 | 0.55 | 0.84 |
| 12-27 10:06 | +20 | HYPE | UP | 0.43 | 0.69 | 2.27 |
| 12-27 10:06 | +15 | HYPE | UP | 0.44 | 0.61 | 1.35 |
| 12-27 10:06 | +10 | HYPE | UP | 0.44 | 0.55 | 0.74 |
| 12-27 10:06 | +5 | HYPE | UP | 0.44 | 0.55 | 0.74 |
| 12-27 10:05 | +10 stop | BTC | DOWN | 0.71 | 0.86 | 1.26 |
| 12-27 10:05 | +10 stop | DOGE | UP | 0.20 | 0.05 | -1.66 |
| 12-27 10:04 | +5 | ZEC | DOWN | 0.68 | 0.74 | 0.30 |
