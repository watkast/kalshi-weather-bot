# Range-Scalp Bot

*Updated Fri Dec 04 14:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78732 | 68682 | 10050 (177) | 4 | $-21305.74 | -4.3% |
| **+10¢** | 58547 | 46790 | 11757 (223) | 6 | $-20080.86 | -5.5% |
| **+15¢** | 49048 | 36390 | 12658 (284) | 6 | $-18042.09 | -5.9% |
| **+20¢** | 43647 | 30324 | 13323 (355) | 5 | $-16371.91 | -6.0% |
| **+10¢ (15¢ stop)** | 95752 | 95516 | 236 (139) | 0 | $-35573.80 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 14:36 | +20 | ZEC | DOWN | 0.69 | 0.92 | 2.05 |
| 12-04 14:36 | +20 | SOL | DOWN | 0.68 | 0.89 | 1.87 |
| 12-04 14:36 | +15 | SOL | DOWN | 0.69 | 0.85 | 1.36 |
| 12-04 14:36 | +10 | SOL | DOWN | 0.70 | 0.80 | 0.73 |
| 12-04 14:36 | +10 stop | NEAR | DOWN | 0.68 | 0.79 | 0.82 |
| 12-04 14:35 | +10 stop | SOL | DOWN | 0.66 | 0.80 | 1.12 |
| 12-04 14:35 | +5 | SOL | DOWN | 0.66 | 0.71 | 0.19 |
| 12-04 14:35 | +10 stop | ZEC | DOWN | 0.65 | 0.79 | 1.13 |
| 12-04 14:35 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.79 |
| 12-04 14:35 | +5 | ZEC | DOWN | 0.70 | 0.79 | 0.63 |
| 12-04 14:35 | +5 | HYPE | UP | 0.49 | 0.64 | 1.15 |
| 12-04 14:34 | +5 | XRP | DOWN | 0.67 | 0.74 | 0.40 |
| 12-04 14:34 | +10 stop | ETH | UP | 0.47 | 0.27 | -2.34 |
| 12-04 14:34 | +10 stop | NEAR | UP | 0.71 | 0.53 | -2.13 |
| 12-04 14:34 | +20 | NEAR | UP | 0.71 | open |  |
| 12-04 14:34 | +15 | NEAR | UP | 0.71 | open |  |
| 12-04 14:34 | +10 | NEAR | UP | 0.70 | open |  |
| 12-04 14:34 | +5 | NEAR | UP | 0.70 | open |  |
| 12-04 14:34 | +10 stop | XRP | DOWN | 0.57 | 0.74 | 1.36 |
| 12-04 14:34 | +5 | XRP | DOWN | 0.57 | 0.62 | 0.16 |
| 12-04 14:34 | +5 | HYPE | UP | 0.68 | 0.75 | 0.40 |
| 12-04 14:33 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-04 14:33 | +10 stop | SOL | UP | 0.63 | 0.46 | -2.05 |
| 12-04 14:33 | +10 stop | BTC | UP | 0.56 | 0.30 | -2.93 |
| 12-04 14:33 | +20 | BTC | UP | 0.55 | open |  |
| 12-04 14:33 | +15 | BTC | UP | 0.55 | open |  |
| 12-04 14:33 | +10 | BTC | UP | 0.54 | open |  |
| 12-04 14:33 | +5 | BTC | UP | 0.54 | 0.63 | 0.55 |
| 12-04 14:33 | +5 | XRP | UP | 0.54 | 0.59 | 0.15 |
| 12-04 14:32 | +10 stop | ZEC | UP | 0.60 | 0.41 | -2.24 |
| 12-04 14:32 | +15 | ZEC | UP | 0.61 | open |  |
| 12-04 14:32 | +10 | ZEC | UP | 0.61 | open |  |
| 12-04 14:32 | +5 | ZEC | UP | 0.61 | 0.68 | 0.37 |
| 12-04 14:32 | +10 stop | BNB | UP | 0.65 | 0.49 | -1.97 |
| 12-04 14:32 | +5 | BNB | UP | 0.65 | open |  |
| 12-04 14:32 | +10 stop | ETH | UP | 0.66 | 0.50 | -1.94 |
| 12-04 14:32 | +20 | ETH | UP | 0.66 | open |  |
| 12-04 14:32 | +15 | ETH | UP | 0.66 | open |  |
| 12-04 14:32 | +10 | ETH | UP | 0.66 | open |  |
| 12-04 14:32 | +5 | ETH | UP | 0.66 | open |  |
