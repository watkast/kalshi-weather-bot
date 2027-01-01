# Range-Scalp Bot

*Updated Fri Jan 01 03:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109123 | 95190 | 13933 (291) | 0 | $-29338.49 | -4.3% |
| **+10¢** | 80665 | 64335 | 16330 (362) | 0 | $-27966.47 | -5.5% |
| **+15¢** | 67437 | 49878 | 17559 (457) | 0 | $-25152.20 | -5.9% |
| **+20¢** | 60001 | 41544 | 18457 (560) | 0 | $-22560.79 | -6.0% |
| **+10¢ (15¢ stop)** | 131177 | 130781 | 396 (239) | 0 | $-46360.77 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 03:41 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 01-01 03:41 | +20 | NEAR | DOWN | 0.69 | 0.96 | 2.57 |
| 01-01 03:41 | +15 | NEAR | DOWN | 0.68 | 0.83 | 1.24 |
| 01-01 03:41 | +10 | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 01-01 03:41 | +5 | NEAR | DOWN | 0.68 | 0.74 | 0.30 |
| 01-01 03:41 | +10 stop | HYPE | UP | 0.59 | 0.42 | -2.05 |
| 01-01 03:40 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 01-01 03:40 | +5 | BNB | DOWN | 0.68 | 0.77 | 0.61 |
| 01-01 03:40 | +10 stop | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 03:40 | +20 | DOGE | DOWN | 0.58 | 0.83 | 2.22 |
| 01-01 03:40 | +15 | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 03:40 | +10 | DOGE | DOWN | 0.58 | 0.73 | 1.18 |
| 01-01 03:40 | +5 | DOGE | DOWN | 0.59 | 0.73 | 1.09 |
| 01-01 03:40 | +10 stop | HYPE | DOWN | 0.66 | 0.41 | -2.83 |
| 01-01 03:40 | +15 | HYPE | DOWN | 0.66 | 0.93 | 2.47 |
| 01-01 03:40 | +10 | HYPE | DOWN | 0.66 | 0.93 | 2.47 |
| 01-01 03:40 | +5 | HYPE | DOWN | 0.66 | 0.75 | 0.60 |
| 01-01 03:39 | +10 stop | SOL | UP | 0.62 | 0.79 | 1.41 |
| 01-01 03:38 | +10 stop | SOL | UP | 0.54 | 0.65 | 0.76 |
| 01-01 03:37 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 01-01 03:37 | +15 | XRP | DOWN | 0.71 | 0.88 | 1.47 |
| 01-01 03:37 | +10 | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 01-01 03:37 | +5 | XRP | DOWN | 0.71 | 0.78 | 0.42 |
| 01-01 03:36 | +10 stop | SOL | UP | 0.71 | 0.52 | -2.23 |
| 01-01 03:33 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 01-01 03:33 | +10 stop | DOGE | DOWN | 0.69 | 0.53 | -1.91 |
| 01-01 03:33 | +10 | DOGE | DOWN | 0.69 | 0.80 | 0.85 |
| 01-01 03:33 | +10 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 01-01 03:33 | +5 | HYPE | DOWN | 0.67 | 0.72 | 0.19 |
| 01-01 03:32 | +10 stop | BNB | DOWN | 0.67 | 0.81 | 1.13 |
| 01-01 03:32 | +20 | BNB | DOWN | 0.68 | 0.89 | 1.87 |
| 01-01 03:32 | +15 | BNB | DOWN | 0.68 | 0.87 | 1.66 |
| 01-01 03:32 | +10 | BNB | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 03:32 | +5 | BNB | DOWN | 0.68 | 0.81 | 1.03 |
| 01-01 03:31 | +5 | DOGE | DOWN | 0.70 | 0.76 | 0.32 |
| 01-01 03:31 | +10 stop | SOL | DOWN | 0.69 | 0.52 | -2.03 |
| 01-01 03:31 | +20 | SOL | DOWN | 0.69 | yes | -7.05 |
| 01-01 03:31 | +15 | SOL | DOWN | 0.69 | yes | -7.05 |
| 01-01 03:31 | +10 | SOL | DOWN | 0.69 | yes | -7.05 |
| 01-01 03:31 | +5 | SOL | DOWN | 0.69 | 0.75 | 0.31 |
