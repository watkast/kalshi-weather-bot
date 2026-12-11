# Range-Scalp Bot

*Updated Fri Dec 11 10:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84511 | 73713 | 10798 (208) | 0 | $-22861.04 | -4.3% |
| **+10¢** | 62755 | 50113 | 12642 (261) | 0 | $-21608.87 | -5.5% |
| **+15¢** | 52531 | 38914 | 13617 (327) | 0 | $-19600.79 | -5.9% |
| **+20¢** | 46752 | 32432 | 14320 (404) | 0 | $-17685.34 | -6.0% |
| **+10¢ (15¢ stop)** | 102530 | 102253 | 277 (168) | 0 | $-37739.21 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 10:49 | +10 stop | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-11 10:49 | +20 | HYPE | UP | 0.71 | 0.93 | 1.99 |
| 12-11 10:49 | +15 | HYPE | UP | 0.71 | 0.93 | 1.99 |
| 12-11 10:49 | +10 | HYPE | UP | 0.71 | 0.82 | 0.84 |
| 12-11 10:49 | +5 | HYPE | UP | 0.71 | 0.79 | 0.53 |
| 12-11 10:46 | +10 stop | XRP | UP | 0.64 | 0.78 | 1.10 |
| 12-11 10:46 | +20 | XRP | UP | 0.63 | 0.83 | 1.73 |
| 12-11 10:46 | +15 | XRP | UP | 0.63 | 0.78 | 1.20 |
| 12-11 10:46 | +10 | XRP | UP | 0.63 | 0.78 | 1.20 |
| 12-11 10:46 | +5 | XRP | UP | 0.63 | 0.71 | 0.48 |
| 12-11 10:45 | +10 stop | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-11 10:45 | +20 | NEAR | UP | 0.68 | 0.88 | 1.76 |
| 12-11 10:45 | +15 | NEAR | UP | 0.68 | 0.83 | 1.24 |
| 12-11 10:45 | +10 | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-11 10:45 | +5 | NEAR | UP | 0.68 | 0.80 | 0.92 |
| 12-11 10:43 | +10 stop | NEAR | DOWN | 0.52 | 0.77 | 2.19 |
| 12-11 10:43 | +5 | NEAR | DOWN | 0.52 | 0.77 | 2.19 |
| 12-11 10:38 | +5 | NEAR | UP | 0.57 | 0.64 | 0.35 |
| 12-11 10:38 | +10 stop | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-11 10:38 | +10 | BNB | DOWN | 0.66 | 0.80 | 1.12 |
| 12-11 10:37 | +10 stop | NEAR | UP | 0.57 | 0.26 | -3.42 |
| 12-11 10:37 | +10 | NEAR | UP | 0.57 | 1.00 | 4.10 |
| 12-11 10:37 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 12-11 10:37 | +10 stop | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-11 10:37 | +10 stop | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-11 10:36 | +10 stop | BNB | DOWN | 0.55 | 0.66 | 0.76 |
| 12-11 10:36 | +10 | BNB | DOWN | 0.54 | 0.66 | 0.86 |
| 12-11 10:36 | +10 stop | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 10:36 | +20 | HYPE | DOWN | 0.63 | 0.84 | 1.83 |
| 12-11 10:36 | +15 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 10:36 | +10 | HYPE | DOWN | 0.63 | 0.78 | 1.20 |
| 12-11 10:36 | +5 | HYPE | DOWN | 0.63 | 0.70 | 0.38 |
| 12-11 10:35 | +10 stop | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-11 10:35 | +15 | DOGE | DOWN | 0.68 | 0.83 | 1.24 |
| 12-11 10:35 | +10 | DOGE | DOWN | 0.68 | 0.78 | 0.71 |
| 12-11 10:35 | +5 | DOGE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-11 10:35 | +10 | BNB | DOWN | 0.51 | 0.65 | 1.06 |
| 12-11 10:34 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-11 10:34 | +5 | ETH | DOWN | 0.65 | 0.74 | 0.60 |
| 12-11 10:34 | +10 stop | BTC | DOWN | 0.58 | 0.40 | -2.15 |
