# Range-Scalp Bot

*Updated Thu Dec 24 18:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98910 | 86297 | 12613 (253) | 2 | $-26550.25 | -4.3% |
| **+10¢** | 73193 | 58418 | 14775 (309) | 4 | $-25265.99 | -5.5% |
| **+15¢** | 61269 | 45387 | 15882 (393) | 4 | $-22572.78 | -5.9% |
| **+20¢** | 54483 | 37771 | 16712 (488) | 4 | $-20385.94 | -6.0% |
| **+10¢ (15¢ stop)** | 119249 | 118906 | 343 (203) | 0 | $-42823.84 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 18:09 | +10 stop | SOL | DOWN | 0.70 | 0.85 | 1.27 |
| 12-24 18:09 | +20 | SOL | DOWN | 0.70 | 0.91 | 1.89 |
| 12-24 18:09 | +15 | SOL | DOWN | 0.70 | 0.85 | 1.27 |
| 12-24 18:09 | +10 | SOL | DOWN | 0.70 | 0.85 | 1.27 |
| 12-24 18:09 | +5 | SOL | DOWN | 0.70 | 0.75 | 0.21 |
| 12-24 18:09 | +10 stop | DOGE | DOWN | 0.59 | 0.73 | 1.09 |
| 12-24 18:09 | +20 | DOGE | DOWN | 0.59 | 0.79 | 1.71 |
| 12-24 18:09 | +15 | DOGE | DOWN | 0.59 | 0.75 | 1.29 |
| 12-24 18:09 | +10 | DOGE | DOWN | 0.59 | 0.73 | 1.09 |
| 12-24 18:09 | +5 | DOGE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-24 18:08 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 18:08 | +5 | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 18:07 | +10 stop | HYPE | DOWN | 0.68 | 0.82 | 1.13 |
| 12-24 18:06 | +10 stop | HYPE | DOWN | 0.58 | 0.68 | 0.66 |
| 12-24 18:06 | +10 stop | NEAR | DOWN | 0.67 | 0.79 | 0.92 |
| 12-24 18:06 | +10 stop | XRP | DOWN | 0.56 | 0.69 | 0.97 |
| 12-24 18:06 | +10 stop | HYPE | UP | 0.39 | 0.54 | 1.15 |
| 12-24 18:05 | +10 stop | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 12-24 18:05 | +5 | ZEC | DOWN | 0.56 | 0.67 | 0.76 |
| 12-24 18:04 | +10 stop | NEAR | DOWN | 0.66 | 0.46 | -2.34 |
| 12-24 18:04 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 12-24 18:04 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 12-24 18:04 | +10 stop | HYPE | DOWN | 0.54 | 0.37 | -2.05 |
| 12-24 18:04 | +5 | DOGE | DOWN | 0.70 | 0.78 | 0.52 |
| 12-24 18:03 | +10 stop | NEAR | DOWN | 0.49 | 0.68 | 1.56 |
| 12-24 18:03 | +5 | SOL | DOWN | 0.65 | 0.73 | 0.50 |
| 12-24 18:03 | +10 stop | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-24 18:03 | +10 | DOGE | DOWN | 0.69 | 0.83 | 1.15 |
| 12-24 18:03 | +5 | BNB | DOWN | 0.66 | 0.83 | 1.44 |
| 12-24 18:03 | +5 | DOGE | DOWN | 0.63 | 0.69 | 0.28 |
| 12-24 18:03 | +5 | ZEC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-24 18:02 | +10 stop | HYPE | UP | 0.63 | 0.45 | -2.15 |
| 12-24 18:02 | +20 | HYPE | UP | 0.63 | open |  |
| 12-24 18:02 | +5 | HYPE | UP | 0.63 | open |  |
| 12-24 18:02 | +10 stop | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-24 18:02 | +20 | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-24 18:02 | +15 | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-24 18:02 | +10 | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-24 18:02 | +5 | BNB | DOWN | 0.59 | 0.64 | 0.16 |
| 12-24 18:01 | +10 stop | DOGE | DOWN | 0.54 | 0.65 | 0.76 |
