# Range-Scalp Bot

*Updated Tue Dec 29 22:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106061 | 92533 | 13528 (280) | 1 | $-28445.41 | -4.3% |
| **+10¢** | 78410 | 62552 | 15858 (349) | 1 | $-27112.34 | -5.5% |
| **+15¢** | 65573 | 48526 | 17047 (437) | 1 | $-24319.66 | -5.9% |
| **+20¢** | 58371 | 40440 | 17931 (538) | 0 | $-21854.17 | -6.0% |
| **+10¢ (15¢ stop)** | 127625 | 127244 | 381 (229) | 0 | $-45163.67 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 22:36 | +10 stop | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-29 22:35 | +5 | NEAR | UP | 0.53 | open |  |
| 12-29 22:34 | +10 stop | NEAR | UP | 0.59 | 0.40 | -2.24 |
| 12-29 22:34 | +10 | NEAR | UP | 0.60 | open |  |
| 12-29 22:34 | +5 | NEAR | UP | 0.58 | 0.63 | 0.15 |
| 12-29 22:33 | +10 stop | NEAR | UP | 0.59 | 0.69 | 0.72 |
| 12-29 22:33 | +15 | NEAR | UP | 0.59 | open |  |
| 12-29 22:33 | +10 | NEAR | UP | 0.59 | 0.69 | 0.72 |
| 12-29 22:33 | +5 | NEAR | UP | 0.59 | 0.69 | 0.72 |
| 12-29 22:31 | +10 stop | HYPE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-29 22:31 | +20 | HYPE | DOWN | 0.69 | 0.92 | 2.13 |
| 12-29 22:31 | +15 | HYPE | DOWN | 0.69 | 0.86 | 1.46 |
| 12-29 22:31 | +10 | HYPE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-29 22:31 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-29 22:31 | +10 stop | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:31 | +20 | NEAR | DOWN | 0.51 | 0.82 | 2.81 |
| 12-29 22:31 | +15 | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:31 | +10 | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:31 | +5 | NEAR | DOWN | 0.51 | 0.67 | 1.26 |
| 12-29 22:30 | +10 stop | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-29 22:30 | +20 | SOL | DOWN | 0.68 | 0.88 | 1.76 |
| 12-29 22:30 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-29 22:30 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-29 22:30 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-29 22:26 | +10 stop | NEAR | UP | 0.67 | 0.80 | 1.03 |
| 12-29 22:26 | +5 | NEAR | UP | 0.60 | 0.65 | 0.17 |
| 12-29 22:20 | +10 stop | XRP | UP | 0.64 | 0.83 | 1.63 |
| 12-29 22:20 | +10 stop | SOL | UP | 0.70 | 0.53 | -2.03 |
| 12-29 22:20 | +10 stop | ETH | UP | 0.70 | 0.80 | 0.73 |
| 12-29 22:19 | +10 stop | ETH | DOWN | 0.62 | 0.42 | -2.35 |
| 12-29 22:19 | +10 stop | SOL | DOWN | 0.58 | 0.39 | -2.25 |
| 12-29 22:19 | +10 | SOL | DOWN | 0.58 | yes | -5.98 |
| 12-29 22:19 | +5 | SOL | DOWN | 0.58 | yes | -5.98 |
| 12-29 22:19 | +10 stop | DOGE | UP | 0.58 | 0.73 | 1.19 |
| 12-29 22:19 | +10 | DOGE | UP | 0.58 | 0.73 | 1.19 |
| 12-29 22:17 | +10 stop | NEAR | DOWN | 0.60 | 0.25 | -3.81 |
| 12-29 22:17 | +20 | NEAR | DOWN | 0.60 | no | 3.83 |
| 12-29 22:17 | +15 | NEAR | DOWN | 0.60 | no | 3.83 |
| 12-29 22:17 | +10 | NEAR | DOWN | 0.60 | no | 3.83 |
| 12-29 22:17 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.27 |
