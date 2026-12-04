# Range-Scalp Bot

*Updated Fri Dec 04 11:30 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78510 | 68478 | 10032 (177) | 1 | $-21302.36 | -4.3% |
| **+10¢** | 58396 | 46660 | 11736 (223) | 1 | $-20097.06 | -5.5% |
| **+15¢** | 48910 | 36273 | 12637 (284) | 1 | $-18101.49 | -5.9% |
| **+20¢** | 43525 | 30224 | 13301 (355) | 1 | $-16439.73 | -6.0% |
| **+10¢ (15¢ stop)** | 95525 | 95289 | 236 (139) | 1 | $-35539.37 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 11:30 | +10 stop | ZEC | UP | 0.60 | open |  |
| 12-04 11:30 | +20 | ZEC | UP | 0.61 | open |  |
| 12-04 11:30 | +15 | ZEC | UP | 0.61 | open |  |
| 12-04 11:30 | +10 | ZEC | UP | 0.60 | open |  |
| 12-04 11:30 | +5 | ZEC | UP | 0.60 | open |  |
| 12-04 11:26 | +10 stop | ZEC | UP | 0.58 | 0.37 | -2.45 |
| 12-04 11:26 | +20 | ZEC | UP | 0.58 | no | -5.98 |
| 12-04 11:26 | +15 | ZEC | UP | 0.58 | no | -5.98 |
| 12-04 11:26 | +10 | ZEC | UP | 0.58 | no | -5.98 |
| 12-04 11:26 | +5 | ZEC | UP | 0.59 | no | -6.12 |
| 12-04 11:26 | +10 | DOGE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-04 11:26 | +5 | DOGE | DOWN | 0.69 | 0.87 | 1.57 |
| 12-04 11:25 | +10 stop | BTC | UP | 0.59 | 0.41 | -2.14 |
| 12-04 11:25 | +10 | BTC | UP | 0.59 | no | -6.07 |
| 12-04 11:25 | +5 | BTC | UP | 0.61 | no | -6.27 |
| 12-04 11:25 | +10 stop | SOL | UP | 0.70 | 0.46 | -2.73 |
| 12-04 11:25 | +20 | SOL | UP | 0.70 | no | -7.15 |
| 12-04 11:25 | +15 | SOL | UP | 0.70 | no | -7.15 |
| 12-04 11:25 | +10 | SOL | UP | 0.70 | no | -7.15 |
| 12-04 11:25 | +5 | SOL | UP | 0.70 | no | -7.15 |
| 12-04 11:24 | +10 stop | NEAR | UP | 0.60 | 0.40 | -2.34 |
| 12-04 11:24 | +5 | NEAR | UP | 0.60 | 0.69 | 0.58 |
| 12-04 11:22 | +5 | NEAR | UP | 0.60 | 0.69 | 0.58 |
| 12-04 11:22 | +10 stop | BTC | UP | 0.71 | 0.82 | 0.84 |
| 12-04 11:22 | +20 | BTC | UP | 0.70 | no | -7.15 |
| 12-04 11:22 | +15 | BTC | UP | 0.70 | no | -7.15 |
| 12-04 11:22 | +10 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-04 11:22 | +5 | BTC | UP | 0.69 | 0.74 | 0.21 |
| 12-04 11:22 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-04 11:22 | +20 | DOGE | UP | 0.66 | no | -6.76 |
| 12-04 11:22 | +15 | DOGE | UP | 0.67 | no | -6.86 |
| 12-04 11:22 | +10 | DOGE | UP | 0.67 | 0.77 | 0.71 |
| 12-04 11:22 | +5 | DOGE | UP | 0.67 | 0.73 | 0.30 |
| 12-04 11:21 | +10 stop | ETH | UP | 0.53 | 0.72 | 1.57 |
| 12-04 11:21 | +20 | ETH | UP | 0.53 | 0.73 | 1.68 |
| 12-04 11:21 | +15 | ETH | UP | 0.53 | 0.72 | 1.57 |
| 12-04 11:21 | +10 | ETH | UP | 0.53 | 0.72 | 1.57 |
| 12-04 11:21 | +5 | ETH | UP | 0.53 | 0.72 | 1.57 |
| 12-04 11:21 | +10 stop | BNB | UP | 0.67 | 0.80 | 1.02 |
| 12-04 11:21 | +20 | BNB | UP | 0.67 | 0.88 | 1.86 |
