# Range-Scalp Bot

*Updated Tue Dec 01 03:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76853 | 67011 | 9842 (172) | 3 | $-20996.81 | -4.3% |
| **+10¢** | 57224 | 45726 | 11498 (219) | 3 | $-19670.43 | -5.5% |
| **+15¢** | 47917 | 35538 | 12379 (279) | 3 | $-17697.00 | -5.9% |
| **+20¢** | 42639 | 29615 | 13024 (348) | 4 | $-16029.54 | -6.0% |
| **+10¢ (15¢ stop)** | 93641 | 93412 | 229 (138) | 0 | $-34838.05 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 03:55 | +10 stop | SOL | DOWN | 0.64 | 0.77 | 1.00 |
| 12-01 03:54 | +10 stop | BTC | DOWN | 0.56 | 0.69 | 0.97 |
| 12-01 03:53 | +10 stop | BNB | UP | 0.58 | 0.70 | 0.87 |
| 12-01 03:52 | +5 | HYPE | UP | 0.63 | 0.75 | 0.89 |
| 12-01 03:52 | +20 | NEAR | UP | 0.69 | open |  |
| 12-01 03:52 | +15 | NEAR | UP | 0.69 | 0.86 | 1.46 |
| 12-01 03:52 | +10 | NEAR | UP | 0.69 | 0.86 | 1.46 |
| 12-01 03:52 | +5 | NEAR | UP | 0.69 | 0.86 | 1.46 |
| 12-01 03:52 | +10 stop | HYPE | UP | 0.57 | 0.75 | 1.48 |
| 12-01 03:52 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-01 03:52 | +10 stop | XRP | DOWN | 0.64 | 0.48 | -1.95 |
| 12-01 03:51 | +10 stop | NEAR | UP | 0.71 | 0.86 | 1.26 |
| 12-01 03:51 | +10 stop | BNB | DOWN | 0.60 | 0.36 | -2.79 |
| 12-01 03:51 | +10 stop | NEAR | DOWN | 0.47 | 0.60 | 0.95 |
| 12-01 03:51 | +10 stop | HYPE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-01 03:50 | +5 | BNB | UP | 0.63 | 0.70 | 0.38 |
| 12-01 03:50 | +10 stop | BNB | UP | 0.66 | 0.48 | -2.14 |
| 12-01 03:50 | +15 | BNB | UP | 0.66 | 0.82 | 1.33 |
| 12-01 03:50 | +10 | BNB | UP | 0.66 | 0.78 | 0.91 |
| 12-01 03:50 | +10 stop | HYPE | DOWN | 0.57 | 0.70 | 0.97 |
| 12-01 03:49 | +10 stop | BTC | DOWN | 0.68 | 0.78 | 0.71 |
| 12-01 03:49 | +5 | BNB | UP | 0.59 | 0.69 | 0.68 |
| 12-01 03:48 | +10 stop | ZEC | DOWN | 0.66 | 0.50 | -1.94 |
| 12-01 03:48 | +10 stop | DOGE | UP | 0.58 | 0.28 | -3.33 |
| 12-01 03:48 | +10 | DOGE | UP | 0.58 | 0.91 | 3.10 |
| 12-01 03:48 | +5 | DOGE | UP | 0.61 | 0.91 | 2.81 |
| 12-01 03:48 | +10 stop | NEAR | DOWN | 0.61 | 0.74 | 0.99 |
| 12-01 03:48 | +10 stop | XRP | DOWN | 0.58 | 0.72 | 1.07 |
| 12-01 03:48 | +10 stop | BTC | DOWN | 0.59 | 0.69 | 0.68 |
| 12-01 03:48 | +5 | ETH | DOWN | 0.70 | 0.75 | 0.21 |
| 12-01 03:48 | +10 stop | SOL | DOWN | 0.59 | 0.71 | 0.92 |
| 12-01 03:47 | +10 stop | BTC | UP | 0.64 | 0.45 | -2.25 |
| 12-01 03:47 | +10 | BTC | UP | 0.64 | open |  |
| 12-01 03:47 | +5 | BTC | UP | 0.64 | open |  |
| 12-01 03:47 | +10 stop | ETH | DOWN | 0.61 | 0.75 | 1.09 |
| 12-01 03:47 | +20 | ETH | DOWN | 0.62 | 0.86 | 2.14 |
| 12-01 03:47 | +15 | ETH | DOWN | 0.62 | 0.77 | 1.21 |
| 12-01 03:47 | +10 | ETH | DOWN | 0.62 | 0.75 | 0.99 |
| 12-01 03:47 | +5 | ETH | DOWN | 0.62 | 0.69 | 0.38 |
| 12-01 03:47 | +10 stop | NEAR | UP | 0.60 | 0.42 | -2.15 |
