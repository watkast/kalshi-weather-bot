# Range-Scalp Bot

*Updated Sat Dec 26 08:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101377 | 88478 | 12899 (263) | 2 | $-26973.10 | -4.2% |
| **+10¢** | 74949 | 59827 | 15122 (321) | 2 | $-25759.03 | -5.5% |
| **+15¢** | 62694 | 46441 | 16253 (405) | 3 | $-23036.41 | -5.9% |
| **+20¢** | 55769 | 38658 | 17111 (504) | 3 | $-20788.80 | -5.9% |
| **+10¢ (15¢ stop)** | 122034 | 121674 | 360 (214) | 0 | $-43540.79 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 08:43 | +10 stop | HYPE | DOWN | 0.58 | 0.08 | -5.24 |
| 12-26 08:43 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-26 08:43 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-26 08:43 | +5 | HYPE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-26 08:41 | +10 stop | ZEC | DOWN | 0.66 | 0.78 | 0.91 |
| 12-26 08:40 | +10 stop | ZEC | UP | 0.64 | 0.32 | -3.53 |
| 12-26 08:39 | +10 stop | DOGE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-26 08:39 | +20 | DOGE | DOWN | 0.65 | 0.94 | 2.70 |
| 12-26 08:39 | +15 | DOGE | DOWN | 0.66 | 0.82 | 1.33 |
| 12-26 08:39 | +10 | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 08:39 | +5 | DOGE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-26 08:39 | +10 stop | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 08:39 | +20 | NEAR | DOWN | 0.62 | 0.82 | 1.72 |
| 12-26 08:39 | +15 | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-26 08:39 | +10 | NEAR | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 08:39 | +5 | NEAR | DOWN | 0.62 | 0.70 | 0.48 |
| 12-26 08:38 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 12-26 08:38 | +10 stop | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-26 08:38 | +10 | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-26 08:38 | +5 | HYPE | DOWN | 0.44 | 0.56 | 0.84 |
| 12-26 08:38 | +10 stop | SOL | DOWN | 0.15 | 0.66 | 4.85 |
| 12-26 08:38 | +10 | SOL | DOWN | 0.15 | 0.66 | 4.85 |
| 12-26 08:38 | +5 | SOL | DOWN | 0.30 | 0.66 | 3.29 |
| 12-26 08:37 | +10 stop | HYPE | DOWN | 0.62 | 0.74 | 0.89 |
| 12-26 08:37 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-26 08:37 | +15 | HYPE | DOWN | 0.62 | 0.79 | 1.42 |
| 12-26 08:37 | +10 | HYPE | DOWN | 0.62 | 0.74 | 0.90 |
| 12-26 08:37 | +5 | HYPE | DOWN | 0.62 | 0.74 | 0.90 |
| 12-26 08:37 | +10 stop | SOL | DOWN | 0.53 | 0.63 | 0.65 |
| 12-26 08:37 | +10 | SOL | DOWN | 0.53 | 0.63 | 0.65 |
| 12-26 08:37 | +5 | SOL | DOWN | 0.53 | 0.59 | 0.25 |
| 12-26 08:36 | +10 stop | ZEC | DOWN | 0.53 | 0.26 | -3.02 |
| 12-26 08:34 | +10 stop | SOL | DOWN | 0.57 | 0.69 | 0.87 |
| 12-26 08:34 | +10 stop | NEAR | DOWN | 0.54 | 0.69 | 1.20 |
| 12-26 08:34 | +5 | HYPE | UP | 0.49 | 0.61 | 0.85 |
| 12-26 08:33 | +10 stop | BTC | DOWN | 0.52 | 0.65 | 0.96 |
| 12-26 08:33 | +10 stop | DOGE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-26 08:33 | +10 stop | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 12-26 08:33 | +10 stop | DOGE | UP | 0.46 | 0.56 | 0.64 |
| 12-26 08:33 | +5 | HYPE | UP | 0.56 | 0.61 | 0.15 |
