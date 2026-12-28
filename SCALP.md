# Range-Scalp Bot

*Updated Mon Dec 28 01:24 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104026 | 90780 | 13246 (270) | 0 | $-27795.96 | -4.2% |
| **+10¢** | 76889 | 61360 | 15529 (329) | 0 | $-26555.16 | -5.5% |
| **+15¢** | 64311 | 47630 | 16681 (413) | 0 | $-23689.89 | -5.9% |
| **+20¢** | 57225 | 39674 | 17551 (513) | 0 | $-21318.58 | -5.9% |
| **+10¢ (15¢ stop)** | 125157 | 124790 | 367 (219) | 0 | $-44424.69 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 01:20 | +5 | SOL | DOWN | 0.71 | 0.76 | 0.22 |
| 12-28 01:20 | +5 | NEAR | DOWN | 0.65 | 0.76 | 0.81 |
| 12-28 01:19 | +10 stop | ZEC | UP | 0.55 | 0.36 | -2.25 |
| 12-28 01:19 | +10 stop | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-28 01:19 | +15 | BTC | DOWN | 0.67 | 0.82 | 1.23 |
| 12-28 01:19 | +10 | BTC | DOWN | 0.67 | 0.81 | 1.13 |
| 12-28 01:19 | +5 | BTC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-28 01:19 | +10 stop | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-28 01:19 | +10 | ETH | DOWN | 0.68 | 0.80 | 0.92 |
| 12-28 01:19 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-28 01:19 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-28 01:18 | +5 | SOL | DOWN | 0.58 | 0.68 | 0.66 |
| 12-28 01:17 | +5 | BNB | DOWN | 0.64 | 0.77 | 1.00 |
| 12-28 01:17 | +5 | XRP | DOWN | 0.64 | 0.71 | 0.38 |
| 12-28 01:17 | +5 | NEAR | DOWN | 0.49 | 0.58 | 0.54 |
| 12-28 01:17 | +5 | BTC | DOWN | 0.64 | 0.69 | 0.18 |
| 12-28 01:17 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-28 01:17 | +10 stop | SOL | DOWN | 0.60 | 0.72 | 0.88 |
| 12-28 01:17 | +20 | SOL | DOWN | 0.60 | 0.84 | 2.13 |
| 12-28 01:17 | +15 | SOL | DOWN | 0.60 | 0.76 | 1.30 |
| 12-28 01:17 | +10 | SOL | DOWN | 0.60 | 0.72 | 0.88 |
| 12-28 01:17 | +5 | SOL | DOWN | 0.60 | 0.66 | 0.27 |
| 12-28 01:17 | +10 stop | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-28 01:17 | +20 | ETH | DOWN | 0.59 | 0.80 | 1.81 |
| 12-28 01:17 | +15 | ETH | DOWN | 0.59 | 0.80 | 1.81 |
| 12-28 01:17 | +10 | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-28 01:17 | +5 | ETH | DOWN | 0.59 | 0.70 | 0.78 |
| 12-28 01:17 | +10 stop | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 01:17 | +20 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 01:17 | +15 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 01:17 | +10 | NEAR | DOWN | 0.56 | 0.76 | 1.69 |
| 12-28 01:17 | +5 | NEAR | DOWN | 0.56 | 0.62 | 0.25 |
| 12-28 01:16 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-28 01:16 | +20 | DOGE | DOWN | 0.65 | 0.88 | 2.06 |
| 12-28 01:16 | +15 | DOGE | DOWN | 0.67 | 0.88 | 1.86 |
| 12-28 01:16 | +10 | DOGE | DOWN | 0.67 | 0.78 | 0.81 |
| 12-28 01:16 | +5 | DOGE | DOWN | 0.67 | 0.73 | 0.30 |
| 12-28 01:16 | +10 stop | XRP | DOWN | 0.63 | 0.73 | 0.69 |
| 12-28 01:16 | +20 | XRP | DOWN | 0.63 | 0.87 | 2.15 |
| 12-28 01:16 | +15 | XRP | DOWN | 0.63 | 0.80 | 1.41 |
