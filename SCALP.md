# Range-Scalp Bot

*Updated Thu Dec 03 03:12 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78019 | 68041 | 9978 (173) | 3 | $-21253.61 | -4.3% |
| **+10¢** | 58041 | 46372 | 11669 (220) | 3 | $-20011.47 | -5.5% |
| **+15¢** | 48613 | 36049 | 12564 (280) | 3 | $-18021.92 | -5.9% |
| **+20¢** | 43258 | 30036 | 13222 (350) | 3 | $-16361.26 | -6.0% |
| **+10¢ (15¢ stop)** | 95001 | 94772 | 229 (138) | 0 | $-35320.35 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-03 03:09 | +10 stop | HYPE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-03 03:08 | +10 stop | BNB | UP | 0.67 | 0.77 | 0.71 |
| 12-03 03:08 | +20 | BNB | UP | 0.67 | 0.89 | 1.97 |
| 12-03 03:08 | +15 | BNB | UP | 0.67 | 0.89 | 1.97 |
| 12-03 03:08 | +10 | BNB | UP | 0.67 | 0.77 | 0.71 |
| 12-03 03:08 | +5 | BNB | UP | 0.68 | 0.77 | 0.61 |
| 12-03 03:07 | +10 stop | SOL | UP | 0.65 | 0.76 | 0.81 |
| 12-03 03:07 | +10 stop | BTC | UP | 0.71 | 0.81 | 0.74 |
| 12-03 03:07 | +10 stop | XRP | UP | 0.70 | 0.87 | 1.47 |
| 12-03 03:07 | +10 stop | ZEC | DOWN | 0.64 | 0.45 | -2.25 |
| 12-03 03:07 | +10 | ZEC | DOWN | 0.64 | open |  |
| 12-03 03:07 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-03 03:07 | +10 stop | HYPE | DOWN | 0.71 | 0.50 | -2.43 |
| 12-03 03:06 | +10 stop | ETH | UP | 0.60 | 0.74 | 1.09 |
| 12-03 03:06 | +10 stop | SOL | DOWN | 0.64 | 0.47 | -2.05 |
| 12-03 03:06 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-03 03:06 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-03 03:06 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-03 03:06 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-03 03:06 | +5 | NEAR | UP | 0.66 | 0.72 | 0.29 |
| 12-03 03:05 | +10 stop | BTC | DOWN | 0.52 | 0.37 | -1.85 |
| 12-03 03:05 | +10 stop | ETH | DOWN | 0.48 | 0.59 | 0.75 |
| 12-03 03:05 | +10 stop | NEAR | DOWN | 0.48 | 0.30 | -2.14 |
| 12-03 03:05 | +5 | NEAR | DOWN | 0.49 | 0.54 | 0.14 |
| 12-03 03:05 | +10 stop | XRP | DOWN | 0.60 | 0.31 | -3.22 |
| 12-03 03:05 | +5 | BNB | DOWN | 0.71 | 0.78 | 0.42 |
| 12-03 03:04 | +10 stop | XRP | UP | 0.63 | 0.48 | -1.85 |
| 12-03 03:03 | +5 | BNB | DOWN | 0.55 | 0.61 | 0.25 |
| 12-03 03:03 | +10 stop | SOL | DOWN | 0.49 | 0.61 | 0.85 |
| 12-03 03:03 | +20 | SOL | DOWN | 0.49 | 0.74 | 2.18 |
| 12-03 03:03 | +15 | SOL | DOWN | 0.49 | 0.68 | 1.56 |
| 12-03 03:03 | +10 | SOL | DOWN | 0.50 | 0.61 | 0.75 |
| 12-03 03:03 | +5 | SOL | DOWN | 0.49 | 0.55 | 0.24 |
| 12-03 03:03 | +10 stop | HYPE | DOWN | 0.60 | 0.78 | 1.50 |
| 12-03 03:02 | +10 stop | BNB | DOWN | 0.55 | 0.69 | 1.07 |
| 12-03 03:02 | +20 | BNB | DOWN | 0.55 | 0.78 | 1.99 |
| 12-03 03:02 | +15 | BNB | DOWN | 0.55 | 0.73 | 1.48 |
| 12-03 03:02 | +10 | BNB | DOWN | 0.55 | 0.69 | 1.07 |
| 12-03 03:02 | +5 | BNB | DOWN | 0.55 | 0.63 | 0.45 |
| 12-03 03:02 | +10 stop | ZEC | DOWN | 0.65 | 0.75 | 0.70 |
