# Range-Scalp Bot

*Updated Tue Dec 01 07:29 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77159 | 67285 | 9874 (172) | 1 | $-21040.40 | -4.3% |
| **+10¢** | 57433 | 45891 | 11542 (219) | 1 | $-19756.49 | -5.5% |
| **+15¢** | 48095 | 35667 | 12428 (279) | 2 | $-17797.69 | -5.9% |
| **+20¢** | 42790 | 29713 | 13077 (348) | 3 | $-16152.66 | -6.0% |
| **+10¢ (15¢ stop)** | 93959 | 93730 | 229 (138) | 0 | $-34909.59 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 07:28 | +10 stop | HYPE | DOWN | 0.44 | 0.56 | 0.87 |
| 12-01 07:28 | +20 | HYPE | DOWN | 0.44 | open |  |
| 12-01 07:28 | +15 | HYPE | DOWN | 0.44 | open |  |
| 12-01 07:28 | +10 | HYPE | DOWN | 0.44 | 0.56 | 0.88 |
| 12-01 07:28 | +5 | HYPE | DOWN | 0.44 | 0.56 | 0.87 |
| 12-01 07:26 | +10 stop | NEAR | DOWN | 0.64 | 0.49 | -1.85 |
| 12-01 07:26 | +15 | NEAR | DOWN | 0.64 | open |  |
| 12-01 07:26 | +10 | NEAR | DOWN | 0.64 | open |  |
| 12-01 07:26 | +5 | NEAR | DOWN | 0.64 | open |  |
| 12-01 07:25 | +10 stop | DOGE | DOWN | 0.70 | 0.41 | -3.22 |
| 12-01 07:25 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-01 07:25 | +15 | DOGE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-01 07:25 | +10 | DOGE | DOWN | 0.69 | 0.88 | 1.67 |
| 12-01 07:25 | +5 | DOGE | DOWN | 0.69 | 0.77 | 0.52 |
| 12-01 07:21 | +10 stop | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-01 07:21 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-01 07:21 | +15 | NEAR | DOWN | 0.64 | 0.81 | 1.42 |
| 12-01 07:21 | +10 | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-01 07:21 | +5 | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-01 07:18 | +10 stop | XRP | DOWN | 0.65 | 0.80 | 1.22 |
| 12-01 07:18 | +10 stop | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-01 07:18 | +10 | NEAR | DOWN | 0.69 | 0.81 | 0.94 |
| 12-01 07:18 | +5 | NEAR | DOWN | 0.69 | 0.75 | 0.31 |
| 12-01 07:17 | +10 stop | ZEC | DOWN | 0.71 | 0.55 | -1.93 |
| 12-01 07:17 | +5 | ZEC | DOWN | 0.59 | 0.71 | 0.88 |
| 12-01 07:17 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-01 07:17 | +10 stop | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 07:17 | +10 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 07:16 | +10 stop | SOL | DOWN | 0.56 | 0.68 | 0.86 |
| 12-01 07:16 | +20 | SOL | DOWN | 0.56 | 0.79 | 2.00 |
| 12-01 07:16 | +15 | SOL | DOWN | 0.56 | 0.74 | 1.48 |
| 12-01 07:16 | +10 | SOL | DOWN | 0.57 | 0.68 | 0.76 |
| 12-01 07:16 | +5 | SOL | DOWN | 0.57 | 0.63 | 0.25 |
| 12-01 07:16 | +10 stop | NEAR | DOWN | 0.60 | 0.71 | 0.79 |
| 12-01 07:16 | +20 | NEAR | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 07:16 | +15 | NEAR | DOWN | 0.59 | 0.75 | 1.29 |
| 12-01 07:16 | +10 | NEAR | DOWN | 0.60 | 0.71 | 0.78 |
| 12-01 07:16 | +5 | NEAR | DOWN | 0.60 | 0.66 | 0.27 |
| 12-01 07:16 | +5 | ETH | DOWN | 0.68 | 0.79 | 0.82 |
| 12-01 07:16 | +10 stop | BNB | DOWN | 0.68 | 0.78 | 0.71 |
