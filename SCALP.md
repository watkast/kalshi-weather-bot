# Range-Scalp Bot

*Updated Sat Dec 19 02:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90854 | 79259 | 11595 (235) | 0 | $-24356.36 | -4.3% |
| **+10¢** | 67372 | 53809 | 13563 (292) | 0 | $-22908.73 | -5.4% |
| **+15¢** | 56408 | 41810 | 14598 (373) | 1 | $-20544.26 | -5.8% |
| **+20¢** | 50191 | 34845 | 15346 (457) | 1 | $-18414.89 | -5.9% |
| **+10¢ (15¢ stop)** | 109866 | 109557 | 309 (188) | 0 | $-39828.06 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 02:18 | +15 | BNB | DOWN | 0.69 | 0.85 | 1.36 |
| 12-19 02:18 | +5 | BNB | DOWN | 0.69 | 0.75 | 0.31 |
| 12-19 02:18 | +10 stop | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-19 02:18 | +10 | NEAR | DOWN | 0.63 | 0.74 | 0.79 |
| 12-19 02:18 | +5 | XRP | DOWN | 0.69 | 0.74 | 0.21 |
| 12-19 02:18 | +10 stop | SOL | DOWN | 0.68 | 0.82 | 1.13 |
| 12-19 02:18 | +10 | SOL | DOWN | 0.68 | 0.82 | 1.13 |
| 12-19 02:18 | +5 | SOL | DOWN | 0.68 | 0.82 | 1.13 |
| 12-19 02:17 | +5 | NEAR | DOWN | 0.67 | 0.72 | 0.19 |
| 12-19 02:17 | +10 stop | ZEC | DOWN | 0.65 | 0.79 | 1.12 |
| 12-19 02:17 | +10 stop | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 02:17 | +10 | BNB | DOWN | 0.71 | 0.83 | 0.95 |
| 12-19 02:17 | +10 stop | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 02:17 | +15 | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-19 02:17 | +10 | XRP | DOWN | 0.65 | 0.75 | 0.70 |
| 12-19 02:17 | +5 | XRP | DOWN | 0.65 | 0.72 | 0.39 |
| 12-19 02:17 | +5 | BNB | DOWN | 0.67 | 0.75 | 0.50 |
| 12-19 02:16 | +10 stop | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-19 02:16 | +20 | BTC | DOWN | 0.63 | 0.84 | 1.83 |
| 12-19 02:16 | +15 | BTC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-19 02:16 | +10 | BTC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-19 02:16 | +5 | BTC | DOWN | 0.63 | 0.72 | 0.58 |
| 12-19 02:16 | +10 stop | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-19 02:16 | +20 | NEAR | DOWN | 0.56 | 0.83 | 2.42 |
| 12-19 02:16 | +15 | NEAR | DOWN | 0.56 | 0.72 | 1.27 |
| 12-19 02:16 | +10 | NEAR | DOWN | 0.56 | 0.66 | 0.66 |
| 12-19 02:16 | +5 | NEAR | DOWN | 0.56 | 0.64 | 0.45 |
| 12-19 02:16 | +10 stop | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-19 02:16 | +20 | XRP | DOWN | 0.57 | 0.77 | 1.69 |
| 12-19 02:16 | +15 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-19 02:16 | +10 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-19 02:16 | +5 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 12-19 02:16 | +10 stop | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-19 02:16 | +20 | SOL | DOWN | 0.56 | 0.82 | 2.31 |
| 12-19 02:16 | +15 | SOL | DOWN | 0.57 | 0.82 | 2.21 |
| 12-19 02:16 | +10 | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 12-19 02:16 | +5 | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 12-19 02:16 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-19 02:16 | +20 | BNB | DOWN | 0.59 | 0.83 | 2.13 |
| 12-19 02:16 | +15 | BNB | DOWN | 0.59 | 0.75 | 1.29 |
