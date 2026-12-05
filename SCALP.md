# Range-Scalp Bot

*Updated Sat Dec 05 16:13 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79545 | 69381 | 10164 (183) | 4 | $-21591.85 | -4.3% |
| **+10¢** | 59145 | 47247 | 11898 (229) | 7 | $-20433.87 | -5.5% |
| **+15¢** | 49538 | 36732 | 12806 (290) | 8 | $-18383.80 | -5.9% |
| **+20¢** | 44098 | 30621 | 13477 (364) | 8 | $-16641.14 | -6.0% |
| **+10¢ (15¢ stop)** | 96699 | 96457 | 242 (145) | 1 | $-35799.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 16:13 | +10 stop | HYPE | DOWN | 0.68 | open |  |
| 12-05 16:12 | +10 stop | SOL | DOWN | 0.68 | 0.81 | 1.03 |
| 12-05 16:12 | +10 stop | XRP | UP | 0.49 | 0.63 | 1.05 |
| 12-05 16:11 | +10 stop | ETH | UP | 0.65 | 0.87 | 1.96 |
| 12-05 16:11 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 16:10 | +10 stop | HYPE | UP | 0.71 | 0.45 | -2.93 |
| 12-05 16:10 | +10 stop | BTC | DOWN | 0.58 | 0.35 | -2.64 |
| 12-05 16:09 | +10 stop | HYPE | UP | 0.66 | 0.50 | -1.94 |
| 12-05 16:09 | +10 stop | ETH | UP | 0.60 | 0.44 | -1.95 |
| 12-05 16:09 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.72 |
| 12-05 16:09 | +10 stop | ZEC | DOWN | 0.60 | 0.77 | 1.40 |
| 12-05 16:09 | +10 stop | NEAR | DOWN | 0.53 | 0.29 | -2.73 |
| 12-05 16:08 | +10 stop | XRP | DOWN | 0.64 | 0.47 | -2.05 |
| 12-05 16:08 | +10 stop | ETH | DOWN | 0.66 | 0.45 | -2.44 |
| 12-05 16:08 | +10 stop | HYPE | DOWN | 0.67 | 0.48 | -2.24 |
| 12-05 16:08 | +10 stop | BTC | DOWN | 0.65 | 0.45 | -2.34 |
| 12-05 16:07 | +10 stop | XRP | UP | 0.50 | 0.31 | -2.23 |
| 12-05 16:07 | +10 stop | SOL | UP | 0.44 | 0.28 | -1.93 |
| 12-05 16:07 | +10 stop | DOGE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-05 16:06 | +10 stop | ETH | UP | 0.57 | 0.38 | -2.28 |
| 12-05 16:06 | +10 stop | HYPE | UP | 0.66 | 0.41 | -2.83 |
| 12-05 16:06 | +10 stop | BTC | DOWN | 0.62 | 0.38 | -2.74 |
| 12-05 16:05 | +10 stop | ZEC | DOWN | 0.67 | 0.44 | -2.64 |
| 12-05 16:05 | +10 stop | XRP | DOWN | 0.61 | 0.45 | -1.95 |
| 12-05 16:05 | +10 stop | DOGE | DOWN | 0.71 | 0.51 | -2.33 |
| 12-05 16:05 | +10 stop | HYPE | DOWN | 0.66 | 0.35 | -3.42 |
| 12-05 16:05 | +10 stop | SOL | DOWN | 0.65 | 0.46 | -2.24 |
| 12-05 16:05 | +10 stop | NEAR | DOWN | 0.59 | 0.73 | 1.09 |
| 12-05 16:05 | +10 stop | ETH | DOWN | 0.59 | 0.35 | -2.73 |
| 12-05 16:05 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-05 16:04 | +10 stop | BTC | UP | 0.61 | 0.44 | -2.05 |
| 12-05 16:04 | +10 stop | DOGE | DOWN | 0.56 | 0.68 | 0.86 |
| 12-05 16:03 | +10 stop | ZEC | UP | 0.56 | 0.38 | -2.15 |
| 12-05 16:03 | +10 stop | XRP | UP | 0.57 | 0.41 | -1.95 |
| 12-05 16:03 | +10 stop | ETH | UP | 0.64 | 0.49 | -1.85 |
| 12-05 16:03 | +10 stop | HYPE | UP | 0.57 | 0.35 | -2.54 |
| 12-05 16:02 | +10 stop | SOL | UP | 0.59 | 0.42 | -2.05 |
| 12-05 16:02 | +20 | SOL | UP | 0.59 | open |  |
| 12-05 16:02 | +15 | SOL | UP | 0.60 | open |  |
| 12-05 16:02 | +10 | SOL | UP | 0.60 | open |  |
