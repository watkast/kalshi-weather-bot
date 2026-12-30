# Range-Scalp Bot

*Updated Wed Dec 30 21:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107333 | 93650 | 13683 (283) | 1 | $-28753.58 | -4.3% |
| **+10¢** | 79339 | 63298 | 16041 (352) | 1 | $-27392.10 | -5.5% |
| **+15¢** | 66353 | 49108 | 17245 (443) | 1 | $-24552.40 | -5.9% |
| **+20¢** | 59048 | 40914 | 18134 (545) | 1 | $-22045.95 | -6.0% |
| **+10¢ (15¢ stop)** | 129078 | 128690 | 388 (233) | 0 | $-45657.05 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 21:39 | +10 stop | NEAR | DOWN | 0.68 | 0.52 | -1.94 |
| 12-30 21:38 | +5 | NEAR | UP | 0.52 | open |  |
| 12-30 21:38 | +15 | NEAR | UP | 0.57 | open |  |
| 12-30 21:38 | +10 | NEAR | UP | 0.57 | open |  |
| 12-30 21:38 | +5 | NEAR | UP | 0.57 | 0.64 | 0.38 |
| 12-30 21:36 | +10 stop | NEAR | UP | 0.71 | 0.55 | -1.93 |
| 12-30 21:36 | +5 | ZEC | UP | 0.64 | 0.77 | 1.00 |
| 12-30 21:34 | +10 stop | NEAR | DOWN | 0.63 | 0.47 | -1.95 |
| 12-30 21:34 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 12-30 21:33 | +10 stop | ZEC | UP | 0.56 | 0.77 | 1.79 |
| 12-30 21:32 | +10 stop | NEAR | DOWN | 0.50 | 0.64 | 1.05 |
| 12-30 21:31 | +10 stop | DOGE | UP | 0.61 | 0.75 | 1.09 |
| 12-30 21:31 | +20 | DOGE | UP | 0.61 | 0.84 | 2.03 |
| 12-30 21:31 | +15 | DOGE | UP | 0.62 | 0.78 | 1.32 |
| 12-30 21:31 | +10 | DOGE | UP | 0.61 | 0.75 | 1.09 |
| 12-30 21:31 | +5 | DOGE | UP | 0.60 | 0.75 | 1.19 |
| 12-30 21:31 | +10 stop | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-30 21:31 | +20 | SOL | UP | 0.66 | 0.86 | 1.75 |
| 12-30 21:31 | +15 | SOL | UP | 0.66 | 0.82 | 1.33 |
| 12-30 21:31 | +10 | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-30 21:31 | +5 | SOL | UP | 0.66 | 0.80 | 1.12 |
| 12-30 21:30 | +10 stop | NEAR | UP | 0.55 | 0.37 | -2.15 |
| 12-30 21:30 | +20 | NEAR | UP | 0.55 | open |  |
| 12-30 21:30 | +15 | NEAR | UP | 0.56 | 0.72 | 1.27 |
| 12-30 21:30 | +10 | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-30 21:30 | +5 | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-30 21:30 | +10 stop | ZEC | UP | 0.57 | 0.38 | -2.25 |
| 12-30 21:30 | +20 | ZEC | UP | 0.57 | 0.77 | 1.69 |
| 12-30 21:30 | +15 | ZEC | UP | 0.57 | 0.77 | 1.69 |
| 12-30 21:30 | +10 | ZEC | UP | 0.57 | 0.77 | 1.69 |
| 12-30 21:30 | +5 | ZEC | UP | 0.57 | 0.63 | 0.25 |
| 12-30 21:26 | +10 stop | ETH | UP | 0.68 | 0.78 | 0.71 |
| 12-30 21:23 | +10 stop | ZEC | DOWN | 0.67 | 0.46 | -2.44 |
| 12-30 21:23 | +20 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +15 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +10 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +5 | ZEC | DOWN | 0.67 | yes | -6.86 |
| 12-30 21:23 | +10 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-30 21:23 | +5 | DOGE | DOWN | 0.63 | yes | -6.47 |
| 12-30 21:22 | +5 | ETH | DOWN | 0.70 | yes | -7.15 |
