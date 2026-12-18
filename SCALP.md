# Range-Scalp Bot

*Updated Fri Dec 18 20:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90467 | 78927 | 11540 (233) | 4 | $-24222.21 | -4.3% |
| **+10¢** | 67080 | 53583 | 13497 (290) | 6 | $-22766.80 | -5.4% |
| **+15¢** | 56162 | 41639 | 14523 (368) | 7 | $-20407.72 | -5.8% |
| **+20¢** | 49969 | 34702 | 15267 (451) | 7 | $-18285.85 | -5.8% |
| **+10¢ (15¢ stop)** | 109432 | 109125 | 307 (187) | 0 | $-39680.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 20:41 | +5 | NEAR | UP | 0.52 | 0.58 | 0.24 |
| 12-18 20:40 | +10 stop | NEAR | UP | 0.58 | 0.69 | 0.77 |
| 12-18 20:40 | +10 stop | ZEC | DOWN | 0.71 | 0.92 | 1.87 |
| 12-18 20:39 | +10 | NEAR | UP | 0.62 | open |  |
| 12-18 20:39 | +5 | NEAR | UP | 0.62 | 0.69 | 0.40 |
| 12-18 20:39 | +10 stop | ETH | UP | 0.45 | 0.19 | -2.89 |
| 12-18 20:38 | +10 stop | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-18 20:38 | +5 | BTC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-18 20:38 | +5 | NEAR | UP | 0.68 | 0.73 | 0.20 |
| 12-18 20:38 | +10 stop | XRP | DOWN | 0.63 | 0.77 | 1.10 |
| 12-18 20:38 | +5 | XRP | DOWN | 0.63 | 0.68 | 0.17 |
| 12-18 20:38 | +10 stop | ZEC | UP | 0.62 | 0.44 | -2.15 |
| 12-18 20:38 | +10 | SOL | DOWN | 0.69 | 0.81 | 0.94 |
| 12-18 20:38 | +10 stop | HYPE | UP | 0.65 | 0.42 | -2.60 |
| 12-18 20:38 | +10 stop | NEAR | UP | 0.67 | 0.47 | -2.32 |
| 12-18 20:38 | +5 | SOL | DOWN | 0.71 | 0.76 | 0.23 |
| 12-18 20:37 | +10 stop | BNB | DOWN | 0.60 | 0.44 | -1.95 |
| 12-18 20:37 | +10 stop | SOL | DOWN | 0.62 | 0.76 | 1.10 |
| 12-18 20:37 | +5 | XRP | DOWN | 0.68 | 0.75 | 0.40 |
| 12-18 20:36 | +10 stop | ETH | UP | 0.60 | 0.43 | -2.05 |
| 12-18 20:36 | +10 stop | XRP | UP | 0.47 | 0.28 | -2.23 |
| 12-18 20:36 | +10 | XRP | UP | 0.47 | open |  |
| 12-18 20:36 | +5 | XRP | UP | 0.47 | 0.56 | 0.54 |
| 12-18 20:36 | +5 | DOGE | UP | 0.70 | 0.75 | 0.21 |
| 12-18 20:36 | +10 stop | ZEC | UP | 0.64 | 0.49 | -1.85 |
| 12-18 20:36 | +15 | ZEC | UP | 0.64 | open |  |
| 12-18 20:36 | +5 | ZEC | UP | 0.65 | open |  |
| 12-18 20:36 | +10 stop | BNB | UP | 0.62 | 0.47 | -1.85 |
| 12-18 20:36 | +10 stop | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 12-18 20:35 | +10 stop | HYPE | DOWN | 0.65 | 0.47 | -2.14 |
| 12-18 20:34 | +10 stop | XRP | UP | 0.64 | 0.77 | 0.97 |
| 12-18 20:34 | +10 stop | ETH | UP | 0.58 | 0.72 | 1.07 |
| 12-18 20:33 | +10 stop | BNB | DOWN | 0.62 | 0.44 | -2.15 |
| 12-18 20:33 | +10 stop | BTC | DOWN | 0.64 | 0.74 | 0.69 |
| 12-18 20:33 | +5 | SOL | DOWN | 0.51 | 0.62 | 0.75 |
| 12-18 20:33 | +5 | BTC | DOWN | 0.65 | 0.74 | 0.60 |
| 12-18 20:33 | +10 stop | ZEC | DOWN | 0.59 | 0.33 | -2.89 |
| 12-18 20:33 | +10 | ZEC | DOWN | 0.58 | 0.71 | 0.93 |
| 12-18 20:33 | +10 stop | NEAR | DOWN | 0.62 | 0.46 | -1.95 |
| 12-18 20:32 | +10 stop | ZEC | UP | 0.49 | 0.61 | 0.85 |
