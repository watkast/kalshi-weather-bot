# Range-Scalp Bot

*Updated Wed Dec 30 21:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107329 | 93646 | 13683 (283) | 2 | $-28755.87 | -4.3% |
| **+10¢** | 79337 | 63296 | 16041 (352) | 2 | $-27394.45 | -5.5% |
| **+15¢** | 66350 | 49105 | 17245 (443) | 3 | $-24556.69 | -5.9% |
| **+20¢** | 59045 | 40911 | 18134 (545) | 4 | $-22051.42 | -6.0% |
| **+10¢ (15¢ stop)** | 129072 | 128684 | 388 (233) | 0 | $-45654.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 21:31 | +10 stop | DOGE | UP | 0.61 | 0.75 | 1.09 |
| 12-30 21:31 | +20 | DOGE | UP | 0.61 | open |  |
| 12-30 21:31 | +15 | DOGE | UP | 0.62 | 0.78 | 1.32 |
| 12-30 21:31 | +10 | DOGE | UP | 0.61 | 0.75 | 1.09 |
| 12-30 21:31 | +5 | DOGE | UP | 0.60 | 0.75 | 1.19 |
| 12-30 21:31 | +10 stop | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-30 21:31 | +20 | SOL | UP | 0.66 | open |  |
| 12-30 21:31 | +15 | SOL | UP | 0.66 | open |  |
| 12-30 21:31 | +10 | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-30 21:31 | +5 | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-30 21:30 | +10 stop | NEAR | UP | 0.55 | 0.37 | -2.15 |
| 12-30 21:30 | +20 | NEAR | UP | 0.55 | open |  |
| 12-30 21:30 | +15 | NEAR | UP | 0.56 | open |  |
| 12-30 21:30 | +10 | NEAR | UP | 0.56 | open |  |
| 12-30 21:30 | +5 | NEAR | UP | 0.56 | open |  |
| 12-30 21:30 | +10 stop | ZEC | UP | 0.57 | 0.38 | -2.25 |
| 12-30 21:30 | +20 | ZEC | UP | 0.57 | open |  |
| 12-30 21:30 | +15 | ZEC | UP | 0.57 | open |  |
| 12-30 21:30 | +10 | ZEC | UP | 0.57 | open |  |
| 12-30 21:30 | +5 | ZEC | UP | 0.57 | open |  |
| 12-30 21:26 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-30 21:23 | +10 stop | ZEC | DOWN | 0.67 | 0.46 | -2.44 |
| 12-30 21:23 | +20 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +15 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +10 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +5 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +10 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-30 21:23 | +5 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-30 21:22 | +5 | ETH | DOWN | 0.70 | yes | -7.15 |
| 12-30 21:22 | +10 stop | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-30 21:21 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-30 21:21 | +15 | BTC | UP | 0.66 | 0.81 | 1.23 |
| 12-30 21:21 | +10 | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-30 21:21 | +10 stop | BNB | UP | 0.62 | 0.75 | 0.99 |
| 12-30 21:21 | +15 | BNB | UP | 0.62 | 0.83 | 1.83 |
| 12-30 21:21 | +10 | BNB | UP | 0.62 | 0.75 | 0.99 |
| 12-30 21:21 | +5 | BNB | UP | 0.62 | 0.68 | 0.27 |
| 12-30 21:21 | +10 stop | DOGE | DOWN | 0.62 | 0.43 | -2.25 |
| 12-30 21:21 | +15 | DOGE | DOWN | 0.62 | yes | -6.37 |
| 12-30 21:21 | +10 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
