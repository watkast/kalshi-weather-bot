# Range-Scalp Bot

*Updated Wed Dec 30 21:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107302 | 93627 | 13675 (283) | 2 | $-28715.41 | -4.3% |
| **+10¢** | 79317 | 63283 | 16034 (352) | 1 | $-27362.68 | -5.5% |
| **+15¢** | 66332 | 49095 | 17237 (443) | 4 | $-24524.07 | -5.9% |
| **+20¢** | 59031 | 40906 | 18125 (545) | 6 | $-22009.71 | -5.9% |
| **+10¢ (15¢ stop)** | 129046 | 128658 | 388 (233) | 0 | $-45644.58 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 21:11 | +10 stop | ETH | UP | 0.58 | 0.43 | -1.86 |
| 12-30 21:11 | +20 | ETH | UP | 0.56 | open |  |
| 12-30 21:11 | +15 | ETH | UP | 0.55 | open |  |
| 12-30 21:11 | +10 | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-30 21:11 | +5 | ETH | UP | 0.57 | 0.65 | 0.46 |
| 12-30 21:11 | +10 stop | BTC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-30 21:11 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-30 21:11 | +10 | BTC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-30 21:11 | +5 | BTC | DOWN | 0.57 | 0.69 | 0.87 |
| 12-30 21:11 | +10 stop | DOGE | DOWN | 0.70 | 0.80 | 0.73 |
| 12-30 21:11 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-30 21:11 | +15 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-30 21:11 | +10 | DOGE | DOWN | 0.71 | 0.86 | 1.26 |
| 12-30 21:11 | +5 | DOGE | DOWN | 0.71 | 0.80 | 0.63 |
| 12-30 21:11 | +10 stop | ZEC | UP | 0.52 | 0.08 | -4.64 |
| 12-30 21:11 | +5 | ZEC | UP | 0.57 | open |  |
| 12-30 21:10 | +10 stop | NEAR | UP | 0.56 | 0.67 | 0.76 |
| 12-30 21:10 | +20 | NEAR | UP | 0.56 | open |  |
| 12-30 21:10 | +15 | NEAR | UP | 0.56 | open |  |
| 12-30 21:10 | +10 | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-30 21:10 | +5 | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-30 21:09 | +10 stop | XRP | UP | 0.53 | 0.74 | 1.78 |
| 12-30 21:09 | +10 stop | ZEC | DOWN | 0.51 | 0.26 | -2.82 |
| 12-30 21:09 | +20 | ZEC | DOWN | 0.50 | 0.92 | 3.95 |
| 12-30 21:09 | +15 | ZEC | DOWN | 0.50 | 0.92 | 3.95 |
| 12-30 21:09 | +10 | ZEC | DOWN | 0.50 | 0.92 | 3.95 |
| 12-30 21:09 | +5 | ZEC | DOWN | 0.50 | 0.59 | 0.55 |
| 12-30 21:08 | +10 stop | XRP | DOWN | 0.62 | 0.42 | -2.35 |
| 12-30 21:07 | +10 stop | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-30 21:07 | +15 | DOGE | DOWN | 0.70 | 0.85 | 1.26 |
| 12-30 21:07 | +10 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-30 21:07 | +5 | DOGE | DOWN | 0.70 | 0.83 | 1.05 |
| 12-30 21:07 | +10 stop | SOL | UP | 0.70 | 0.82 | 0.92 |
| 12-30 21:07 | +10 stop | ZEC | DOWN | 0.57 | 0.68 | 0.76 |
| 12-30 21:07 | +20 | ZEC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-30 21:07 | +15 | ZEC | DOWN | 0.57 | 0.72 | 1.17 |
| 12-30 21:07 | +10 | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-30 21:07 | +5 | ZEC | DOWN | 0.58 | 0.68 | 0.66 |
| 12-30 21:06 | +5 | BTC | DOWN | 0.64 | 0.71 | 0.38 |
| 12-30 21:05 | +10 stop | BTC | DOWN | 0.62 | 0.74 | 0.89 |
