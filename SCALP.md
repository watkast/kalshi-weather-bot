# Range-Scalp Bot

*Updated Thu Dec 31 21:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108685 | 94828 | 13857 (285) | 1 | $-29124.35 | -4.3% |
| **+10¢** | 80331 | 64084 | 16247 (356) | 3 | $-27776.84 | -5.5% |
| **+15¢** | 67165 | 49700 | 17465 (448) | 4 | $-24944.90 | -5.9% |
| **+20¢** | 59758 | 41396 | 18362 (551) | 4 | $-22372.85 | -6.0% |
| **+10¢ (15¢ stop)** | 130636 | 130246 | 390 (235) | 0 | $-46197.78 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 21:42 | +10 stop | BTC | DOWN | 0.36 | 0.63 | 2.36 |
| 12-31 21:42 | +5 | BTC | DOWN | 0.36 | 0.63 | 2.36 |
| 12-31 21:41 | +10 stop | DOGE | UP | 0.67 | 0.91 | 2.20 |
| 12-31 21:41 | +10 stop | ZEC | DOWN | 0.64 | 0.77 | 1.02 |
| 12-31 21:41 | +5 | ZEC | DOWN | 0.62 | 0.67 | 0.17 |
| 12-31 21:40 | +10 stop | ETH | UP | 0.56 | 0.73 | 1.38 |
| 12-31 21:40 | +10 stop | ETH | DOWN | 0.33 | 0.59 | 2.27 |
| 12-31 21:40 | +10 stop | BNB | DOWN | 0.65 | 0.28 | -4.01 |
| 12-31 21:39 | +5 | ZEC | UP | 0.68 | 0.73 | 0.20 |
| 12-31 21:38 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-31 21:38 | +10 stop | ZEC | UP | 0.66 | 0.46 | -2.34 |
| 12-31 21:38 | +10 | ZEC | UP | 0.66 | open |  |
| 12-31 21:38 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-31 21:37 | +10 stop | DOGE | UP | 0.65 | 0.45 | -2.34 |
| 12-31 21:37 | +10 stop | NEAR | UP | 0.49 | 0.25 | -2.72 |
| 12-31 21:36 | +5 | BTC | DOWN | 0.61 | 0.68 | 0.37 |
| 12-31 21:36 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.76 |
| 12-31 21:36 | +10 stop | BNB | UP | 0.55 | 0.40 | -1.85 |
| 12-31 21:36 | +5 | DOGE | UP | 0.67 | 0.76 | 0.61 |
| 12-31 21:35 | +10 stop | BTC | DOWN | 0.51 | 0.63 | 0.85 |
| 12-31 21:35 | +5 | BTC | DOWN | 0.51 | 0.61 | 0.65 |
| 12-31 21:35 | +10 stop | DOGE | UP | 0.52 | 0.66 | 1.06 |
| 12-31 21:35 | +5 | DOGE | UP | 0.52 | 0.61 | 0.55 |
| 12-31 21:35 | +10 stop | ETH | DOWN | 0.62 | 0.46 | -1.95 |
| 12-31 21:35 | +10 stop | NEAR | DOWN | 0.57 | 0.40 | -2.05 |
| 12-31 21:35 | +10 stop | ZEC | DOWN | 0.58 | 0.36 | -2.55 |
| 12-31 21:34 | +5 | BTC | UP | 0.50 | 0.60 | 0.65 |
| 12-31 21:34 | +5 | ZEC | UP | 0.62 | 0.68 | 0.27 |
| 12-31 21:33 | +10 stop | BNB | UP | 0.67 | 0.49 | -2.14 |
| 12-31 21:33 | +15 | BNB | UP | 0.67 | 0.84 | 1.44 |
| 12-31 21:33 | +10 | BNB | UP | 0.67 | 0.84 | 1.44 |
| 12-31 21:33 | +5 | BNB | UP | 0.68 | 0.84 | 1.34 |
| 12-31 21:33 | +5 | ZEC | UP | 0.60 | 0.65 | 0.17 |
| 12-31 21:33 | +10 stop | DOGE | UP | 0.58 | 0.42 | -1.96 |
| 12-31 21:33 | +10 stop | NEAR | UP | 0.62 | 0.47 | -1.85 |
| 12-31 21:33 | +10 stop | ZEC | UP | 0.61 | 0.41 | -2.34 |
| 12-31 21:33 | +15 | ZEC | UP | 0.61 | open |  |
| 12-31 21:33 | +10 | ZEC | UP | 0.61 | 0.71 | 0.68 |
| 12-31 21:33 | +5 | ZEC | UP | 0.61 | 0.69 | 0.48 |
| 12-31 21:33 | +10 | NEAR | UP | 0.62 | open |  |
