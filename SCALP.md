# Range-Scalp Bot

*Updated Mon Dec 28 11:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104712 | 91385 | 13327 (271) | 1 | $-27928.21 | -4.2% |
| **+10¢** | 77399 | 61777 | 15622 (331) | 1 | $-26666.83 | -5.5% |
| **+15¢** | 64736 | 47948 | 16788 (415) | 1 | $-23829.91 | -5.9% |
| **+20¢** | 57616 | 39951 | 17665 (515) | 2 | $-21433.95 | -5.9% |
| **+10¢ (15¢ stop)** | 125969 | 125602 | 367 (219) | 0 | $-44541.47 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 11:25 | +10 stop | DOGE | DOWN | 0.54 | 0.78 | 2.09 |
| 12-28 11:25 | +15 | DOGE | DOWN | 0.54 | 0.78 | 2.09 |
| 12-28 11:25 | +10 | DOGE | DOWN | 0.54 | 0.78 | 2.09 |
| 12-28 11:25 | +5 | DOGE | DOWN | 0.54 | 0.63 | 0.55 |
| 12-28 11:24 | +10 stop | HYPE | DOWN | 0.64 | 0.43 | -2.45 |
| 12-28 11:23 | +10 stop | HYPE | DOWN | 0.51 | 0.62 | 0.75 |
| 12-28 11:22 | +10 stop | HYPE | UP | 0.54 | 0.38 | -1.95 |
| 12-28 11:22 | +10 stop | SOL | DOWN | 0.67 | 0.79 | 0.92 |
| 12-28 11:21 | +5 | BNB | DOWN | 0.68 | 0.73 | 0.20 |
| 12-28 11:20 | +10 stop | HYPE | UP | 0.69 | 0.81 | 0.94 |
| 12-28 11:20 | +5 | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-28 11:20 | +10 stop | SOL | DOWN | 0.61 | 0.46 | -1.85 |
| 12-28 11:20 | +10 | SOL | DOWN | 0.61 | 0.73 | 0.89 |
| 12-28 11:20 | +5 | SOL | DOWN | 0.61 | 0.70 | 0.58 |
| 12-28 11:19 | +5 | BTC | DOWN | 0.70 | 0.77 | 0.42 |
| 12-28 11:19 | +10 stop | XRP | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 11:19 | +10 | XRP | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 11:19 | +10 stop | BNB | DOWN | 0.66 | 0.79 | 1.02 |
| 12-28 11:19 | +5 | BNB | DOWN | 0.66 | 0.72 | 0.29 |
| 12-28 11:19 | +5 | XRP | DOWN | 0.64 | 0.69 | 0.18 |
| 12-28 11:19 | +15 | ETH | DOWN | 0.71 | 0.89 | 1.58 |
| 12-28 11:19 | +10 | ETH | DOWN | 0.71 | 0.84 | 1.05 |
| 12-28 11:19 | +5 | ETH | DOWN | 0.71 | 0.76 | 0.22 |
| 12-28 11:19 | +10 stop | ETH | DOWN | 0.70 | 0.84 | 1.15 |
| 12-28 11:19 | +20 | ETH | DOWN | 0.71 | 0.93 | 2.03 |
| 12-28 11:19 | +5 | BTC | DOWN | 0.53 | 0.64 | 0.75 |
| 12-28 11:19 | +10 stop | XRP | DOWN | 0.49 | 0.67 | 1.46 |
| 12-28 11:19 | +10 | XRP | DOWN | 0.49 | 0.67 | 1.46 |
| 12-28 11:19 | +5 | XRP | DOWN | 0.49 | 0.55 | 0.24 |
| 12-28 11:17 | +10 stop | BNB | DOWN | 0.68 | 0.52 | -1.94 |
| 12-28 11:17 | +20 | BNB | DOWN | 0.69 | 0.89 | 1.78 |
| 12-28 11:17 | +15 | BNB | DOWN | 0.69 | 0.87 | 1.57 |
| 12-28 11:17 | +10 | BNB | DOWN | 0.69 | 0.79 | 0.73 |
| 12-28 11:17 | +5 | BNB | DOWN | 0.69 | 0.74 | 0.21 |
| 12-28 11:17 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-28 11:17 | +10 stop | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 12-28 11:17 | +20 | NEAR | UP | 0.69 | 0.93 | 2.23 |
| 12-28 11:17 | +15 | NEAR | UP | 0.69 | 0.84 | 1.25 |
| 12-28 11:17 | +10 | NEAR | UP | 0.69 | 0.82 | 1.04 |
| 12-28 11:17 | +5 | NEAR | UP | 0.69 | 0.75 | 0.31 |
