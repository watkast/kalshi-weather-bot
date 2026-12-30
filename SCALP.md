# Range-Scalp Bot

*Updated Wed Dec 30 05:42 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106544 | 92963 | 13581 (281) | 4 | $-28510.07 | -4.3% |
| **+10¢** | 78767 | 62844 | 15923 (350) | 4 | $-27176.99 | -5.5% |
| **+15¢** | 65869 | 48751 | 17118 (440) | 4 | $-24379.37 | -5.9% |
| **+20¢** | 58619 | 40613 | 18006 (542) | 4 | $-21928.90 | -6.0% |
| **+10¢ (15¢ stop)** | 128185 | 127804 | 381 (229) | 0 | $-45314.24 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 05:41 | +10 stop | SOL | DOWN | 0.66 | 0.22 | -4.69 |
| 12-30 05:40 | +10 stop | DOGE | DOWN | 0.70 | 0.49 | -2.43 |
| 12-30 05:40 | +10 | DOGE | DOWN | 0.70 | open |  |
| 12-30 05:40 | +5 | DOGE | DOWN | 0.70 | open |  |
| 12-30 05:39 | +10 stop | DOGE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-30 05:39 | +10 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-30 05:39 | +5 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-30 05:39 | +10 stop | HYPE | DOWN | 0.69 | 0.80 | 0.83 |
| 12-30 05:39 | +10 stop | SOL | DOWN | 0.65 | 0.78 | 1.03 |
| 12-30 05:37 | +10 stop | ZEC | UP | 0.68 | 0.95 | 2.51 |
| 12-30 05:36 | +10 stop | ZEC | DOWN | 0.40 | 0.57 | 1.35 |
| 12-30 05:35 | +5 | DOGE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-30 05:34 | +10 stop | HYPE | DOWN | 0.58 | 0.73 | 1.18 |
| 12-30 05:33 | +10 stop | ZEC | UP | 0.62 | 0.43 | -2.25 |
| 12-30 05:33 | +10 | ZEC | UP | 0.62 | 0.95 | 3.10 |
| 12-30 05:33 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-30 05:33 | +10 stop | SOL | DOWN | 0.66 | 0.78 | 0.91 |
| 12-30 05:33 | +10 stop | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-30 05:33 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-30 05:33 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-30 05:33 | +10 | DOGE | DOWN | 0.70 | 0.81 | 0.84 |
| 12-30 05:33 | +5 | DOGE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-30 05:32 | +10 stop | BNB | DOWN | 0.60 | 0.73 | 0.99 |
| 12-30 05:32 | +20 | BNB | DOWN | 0.60 | 0.85 | 2.24 |
| 12-30 05:32 | +15 | BNB | DOWN | 0.60 | 0.75 | 1.19 |
| 12-30 05:32 | +10 | BNB | DOWN | 0.60 | 0.73 | 0.99 |
| 12-30 05:32 | +5 | BNB | DOWN | 0.60 | 0.73 | 0.99 |
| 12-30 05:31 | +10 stop | ETH | DOWN | 0.69 | 0.82 | 1.04 |
| 12-30 05:31 | +20 | ETH | DOWN | 0.69 | 0.91 | 1.96 |
| 12-30 05:31 | +15 | ETH | DOWN | 0.68 | 0.87 | 1.66 |
| 12-30 05:31 | +10 | ETH | DOWN | 0.67 | 0.82 | 1.23 |
| 12-30 05:31 | +5 | ETH | DOWN | 0.67 | 0.82 | 1.23 |
| 12-30 05:31 | +10 stop | NEAR | UP | 0.57 | 0.72 | 1.17 |
| 12-30 05:31 | +20 | NEAR | UP | 0.57 | 0.77 | 1.69 |
| 12-30 05:31 | +15 | NEAR | UP | 0.57 | 0.72 | 1.17 |
| 12-30 05:31 | +10 | NEAR | UP | 0.57 | 0.72 | 1.17 |
| 12-30 05:31 | +5 | NEAR | UP | 0.57 | 0.63 | 0.25 |
| 12-30 05:31 | +10 stop | ZEC | UP | 0.55 | 0.70 | 1.17 |
| 12-30 05:31 | +20 | ZEC | UP | 0.55 | 0.95 | 3.79 |
| 12-30 05:31 | +15 | ZEC | UP | 0.56 | 0.95 | 3.69 |
