# Range-Scalp Bot

*Updated Fri Dec 04 15:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78805 | 68743 | 10062 (177) | 0 | $-21353.16 | -4.3% |
| **+10¢** | 58608 | 46834 | 11774 (223) | 0 | $-20143.79 | -5.5% |
| **+15¢** | 49096 | 36420 | 12676 (284) | 0 | $-18109.49 | -5.9% |
| **+20¢** | 43689 | 30349 | 13340 (355) | 0 | $-16428.54 | -6.0% |
| **+10¢ (15¢ stop)** | 95842 | 95606 | 236 (139) | 0 | $-35623.91 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 15:40 | +5 | XRP | DOWN | 0.70 | yes | -7.15 |
| 12-04 15:40 | +10 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-04 15:40 | +10 stop | XRP | DOWN | 0.70 | 0.52 | -2.13 |
| 12-04 15:40 | +15 | XRP | DOWN | 0.71 | yes | -7.25 |
| 12-04 15:39 | +10 stop | SOL | DOWN | 0.60 | 0.38 | -2.54 |
| 12-04 15:38 | +10 stop | SOL | UP | 0.65 | 0.43 | -2.54 |
| 12-04 15:38 | +10 stop | ZEC | UP | 0.67 | 0.82 | 1.23 |
| 12-04 15:38 | +10 stop | BNB | UP | 0.63 | 0.47 | -1.95 |
| 12-04 15:38 | +10 stop | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-04 15:38 | +5 | DOGE | UP | 0.55 | 0.67 | 0.86 |
| 12-04 15:37 | +10 stop | XRP | UP | 0.56 | 0.23 | -3.61 |
| 12-04 15:36 | +5 | DOGE | UP | 0.69 | 0.76 | 0.42 |
| 12-04 15:36 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-04 15:36 | +10 stop | ETH | UP | 0.71 | 0.83 | 0.95 |
| 12-04 15:36 | +10 stop | DOGE | UP | 0.65 | 0.76 | 0.81 |
| 12-04 15:36 | +5 | ETH | UP | 0.70 | 0.78 | 0.52 |
| 12-04 15:36 | +5 | DOGE | UP | 0.60 | 0.67 | 0.37 |
| 12-04 15:35 | +10 stop | BTC | UP | 0.60 | 0.73 | 0.99 |
| 12-04 15:35 | +10 | NEAR | UP | 0.69 | 0.81 | 0.95 |
| 12-04 15:35 | +5 | NEAR | UP | 0.69 | 0.81 | 0.94 |
| 12-04 15:34 | +5 | ETH | DOWN | 0.57 | 0.62 | 0.15 |
| 12-04 15:34 | +5 | DOGE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-04 15:34 | +10 stop | NEAR | UP | 0.66 | 0.81 | 1.23 |
| 12-04 15:34 | +5 | NEAR | UP | 0.66 | 0.71 | 0.19 |
| 12-04 15:34 | +10 stop | ZEC | UP | 0.53 | 0.67 | 1.06 |
| 12-04 15:33 | +10 stop | HYPE | UP | 0.59 | 0.79 | 1.71 |
| 12-04 15:33 | +10 stop | SOL | DOWN | 0.66 | 0.35 | -3.42 |
| 12-04 15:33 | +10 | SOL | DOWN | 0.66 | yes | -6.76 |
| 12-04 15:33 | +5 | SOL | DOWN | 0.65 | yes | -6.66 |
| 12-04 15:33 | +10 stop | DOGE | DOWN | 0.62 | 0.40 | -2.54 |
| 12-04 15:33 | +10 | DOGE | DOWN | 0.62 | yes | -6.37 |
| 12-04 15:33 | +10 stop | BNB | DOWN | 0.63 | 0.47 | -1.95 |
| 12-04 15:33 | +10 | BNB | DOWN | 0.63 | yes | -6.47 |
| 12-04 15:33 | +10 stop | NEAR | UP | 0.56 | 0.66 | 0.66 |
| 12-04 15:33 | +20 | NEAR | UP | 0.56 | 0.81 | 2.21 |
| 12-04 15:33 | +15 | NEAR | UP | 0.57 | 0.73 | 1.28 |
| 12-04 15:33 | +10 | NEAR | UP | 0.57 | 0.67 | 0.66 |
| 12-04 15:33 | +5 | NEAR | UP | 0.58 | 0.66 | 0.46 |
| 12-04 15:32 | +5 | DOGE | DOWN | 0.63 | 0.68 | 0.17 |
| 12-04 15:32 | +5 | BNB | DOWN | 0.63 | yes | -6.47 |
