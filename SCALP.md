# Range-Scalp Bot

*Updated Wed Dec 30 21:22 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107319 | 93642 | 13677 (283) | 5 | $-28720.05 | -4.3% |
| **+10¢** | 79328 | 63293 | 16035 (352) | 5 | $-27360.50 | -5.5% |
| **+15¢** | 66341 | 49102 | 17239 (443) | 7 | $-24524.82 | -5.9% |
| **+20¢** | 59038 | 40911 | 18127 (545) | 6 | $-22009.78 | -5.9% |
| **+10¢ (15¢ stop)** | 129064 | 128676 | 388 (233) | 1 | $-45649.34 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 21:21 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-30 21:21 | +15 | BTC | UP | 0.66 | open |  |
| 12-30 21:21 | +10 | BTC | UP | 0.66 | 0.76 | 0.71 |
| 12-30 21:21 | +10 stop | BNB | UP | 0.62 | 0.75 | 0.99 |
| 12-30 21:21 | +15 | BNB | UP | 0.62 | open |  |
| 12-30 21:21 | +10 | BNB | UP | 0.62 | 0.75 | 0.99 |
| 12-30 21:21 | +5 | BNB | UP | 0.62 | 0.68 | 0.27 |
| 12-30 21:21 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 12-30 21:21 | +15 | DOGE | DOWN | 0.62 | open |  |
| 12-30 21:21 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-30 21:21 | +5 | DOGE | DOWN | 0.61 | open |  |
| 12-30 21:20 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-30 21:20 | +10 stop | BNB | DOWN | 0.51 | 0.64 | 0.95 |
| 12-30 21:20 | +10 | BNB | DOWN | 0.51 | 0.64 | 0.95 |
| 12-30 21:20 | +5 | BNB | DOWN | 0.51 | 0.64 | 0.95 |
| 12-30 21:20 | +10 stop | BTC | DOWN | 0.49 | 0.31 | -2.13 |
| 12-30 21:19 | +10 stop | HYPE | UP | 0.61 | 0.75 | 1.09 |
| 12-30 21:19 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-30 21:19 | +10 stop | XRP | UP | 0.57 | 0.68 | 0.76 |
| 12-30 21:18 | +5 | XRP | UP | 0.60 | 0.68 | 0.48 |
| 12-30 21:18 | +10 stop | BNB | DOWN | 0.49 | 0.59 | 0.65 |
| 12-30 21:18 | +15 | BNB | DOWN | 0.49 | 0.64 | 1.15 |
| 12-30 21:18 | +10 | BNB | DOWN | 0.49 | 0.59 | 0.65 |
| 12-30 21:18 | +5 | BNB | DOWN | 0.49 | 0.59 | 0.65 |
| 12-30 21:18 | +10 stop | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-30 21:18 | +15 | DOGE | DOWN | 0.58 | 0.74 | 1.28 |
| 12-30 21:18 | +10 | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-30 21:18 | +5 | DOGE | DOWN | 0.58 | 0.70 | 0.87 |
| 12-30 21:18 | +10 stop | ETH | DOWN | 0.60 | 0.43 | -2.05 |
| 12-30 21:18 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-30 21:18 | +5 | ETH | DOWN | 0.60 | 0.69 | 0.58 |
| 12-30 21:18 | +5 | XRP | DOWN | 0.49 | 0.54 | 0.14 |
| 12-30 21:17 | +10 stop | BTC | DOWN | 0.67 | 0.50 | -2.04 |
| 12-30 21:17 | +5 | BTC | DOWN | 0.67 | open |  |
| 12-30 21:17 | +10 stop | SOL | DOWN | 0.55 | 0.37 | -2.15 |
| 12-30 21:17 | +20 | SOL | DOWN | 0.55 | open |  |
| 12-30 21:17 | +15 | SOL | DOWN | 0.55 | open |  |
| 12-30 21:17 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-30 21:17 | +5 | SOL | DOWN | 0.55 | open |  |
| 12-30 21:17 | +10 stop | XRP | DOWN | 0.57 | 0.40 | -2.05 |
