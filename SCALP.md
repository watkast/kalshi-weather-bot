# Range-Scalp Bot

*Updated Mon Dec 07 07:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81608 | 71169 | 10439 (192) | 4 | $-22182.53 | -4.3% |
| **+10¢** | 60653 | 48437 | 12216 (240) | 4 | $-20995.09 | -5.5% |
| **+15¢** | 50810 | 37664 | 13146 (302) | 6 | $-18912.44 | -5.9% |
| **+20¢** | 45224 | 31392 | 13832 (376) | 6 | $-17132.33 | -6.0% |
| **+10¢ (15¢ stop)** | 99138 | 98883 | 255 (151) | 5 | $-36585.87 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-07 07:46 | +5 | BNB | UP | 0.70 | open |  |
| 12-07 07:46 | +10 stop | ZEC | UP | 0.64 | open |  |
| 12-07 07:46 | +5 | ZEC | UP | 0.66 | open |  |
| 12-07 07:45 | +10 stop | ETH | UP | 0.67 | open |  |
| 12-07 07:45 | +20 | ETH | UP | 0.67 | open |  |
| 12-07 07:45 | +15 | ETH | UP | 0.67 | open |  |
| 12-07 07:45 | +10 | ETH | UP | 0.67 | open |  |
| 12-07 07:45 | +5 | ETH | UP | 0.66 | open |  |
| 12-07 07:45 | +10 stop | ZEC | UP | 0.59 | 0.69 | 0.68 |
| 12-07 07:45 | +20 | ZEC | UP | 0.59 | open |  |
| 12-07 07:45 | +15 | ZEC | UP | 0.59 | open |  |
| 12-07 07:45 | +10 | ZEC | UP | 0.60 | 0.70 | 0.68 |
| 12-07 07:45 | +5 | ZEC | UP | 0.60 | 0.67 | 0.37 |
| 12-07 07:45 | +10 stop | BNB | UP | 0.65 | open |  |
| 12-07 07:45 | +20 | BNB | UP | 0.65 | open |  |
| 12-07 07:45 | +15 | BNB | UP | 0.65 | open |  |
| 12-07 07:45 | +10 | BNB | UP | 0.65 | open |  |
| 12-07 07:45 | +5 | BNB | UP | 0.65 | 0.70 | 0.19 |
| 12-07 07:45 | +10 stop | XRP | UP | 0.60 | open |  |
| 12-07 07:45 | +20 | XRP | UP | 0.60 | open |  |
| 12-07 07:45 | +15 | XRP | UP | 0.60 | open |  |
| 12-07 07:45 | +10 | XRP | UP | 0.60 | open |  |
| 12-07 07:45 | +5 | XRP | UP | 0.60 | open |  |
| 12-07 07:45 | +10 stop | SOL | UP | 0.64 | open |  |
| 12-07 07:45 | +20 | SOL | UP | 0.64 | open |  |
| 12-07 07:45 | +15 | SOL | UP | 0.64 | open |  |
| 12-07 07:45 | +10 | SOL | UP | 0.64 | open |  |
| 12-07 07:45 | +5 | SOL | UP | 0.64 | 0.70 | 0.28 |
| 12-07 07:45 | +10 stop | NEAR | UP | 0.62 | 0.74 | 0.89 |
| 12-07 07:45 | +20 | NEAR | UP | 0.62 | open |  |
| 12-07 07:45 | +15 | NEAR | UP | 0.63 | open |  |
| 12-07 07:45 | +10 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-07 07:45 | +5 | NEAR | UP | 0.63 | 0.70 | 0.38 |
| 12-07 07:43 | +10 stop | NEAR | DOWN | 0.60 | 0.90 | 2.76 |
| 12-07 07:43 | +10 | NEAR | DOWN | 0.60 | 0.90 | 2.76 |
| 12-07 07:43 | +5 | NEAR | DOWN | 0.60 | 0.90 | 2.74 |
| 12-07 07:41 | +10 stop | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 07:41 | +15 | NEAR | DOWN | 0.71 | 0.90 | 1.68 |
| 12-07 07:41 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-07 07:41 | +5 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
