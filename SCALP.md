# Range-Scalp Bot

*Updated Mon Nov 30 12:44 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76407 | 66626 | 9781 (172) | 4 | $-20831.67 | -4.3% |
| **+10¢** | 56903 | 45481 | 11422 (219) | 4 | $-19479.26 | -5.4% |
| **+15¢** | 47651 | 35358 | 12293 (279) | 5 | $-17463.19 | -5.8% |
| **+20¢** | 42400 | 29465 | 12935 (348) | 5 | $-15808.28 | -5.9% |
| **+10¢ (15¢ stop)** | 93070 | 92841 | 229 (138) | 0 | $-34531.60 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 12:43 | +10 stop | BTC | UP | 0.53 | 0.72 | 1.57 |
| 11-30 12:43 | +20 | BTC | UP | 0.53 | 0.79 | 2.30 |
| 11-30 12:43 | +15 | BTC | UP | 0.52 | 0.72 | 1.67 |
| 11-30 12:43 | +10 | BTC | UP | 0.52 | 0.72 | 1.67 |
| 11-30 12:43 | +5 | BTC | UP | 0.52 | 0.72 | 1.67 |
| 11-30 12:43 | +10 stop | ZEC | UP | 0.57 | 0.68 | 0.79 |
| 11-30 12:41 | +10 stop | ZEC | UP | 0.63 | 0.80 | 1.43 |
| 11-30 12:41 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.83 |
| 11-30 12:40 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 11-30 12:40 | +10 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 11-30 12:40 | +5 | BTC | DOWN | 0.64 | 0.75 | 0.79 |
| 11-30 12:40 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 11-30 12:39 | +10 stop | BNB | UP | 0.52 | 0.36 | -1.92 |
| 11-30 12:39 | +10 stop | XRP | UP | 0.65 | 0.82 | 1.43 |
| 11-30 12:39 | +10 stop | BTC | DOWN | 0.57 | 0.68 | 0.76 |
| 11-30 12:39 | +10 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 11-30 12:39 | +5 | BTC | DOWN | 0.58 | 0.68 | 0.66 |
| 11-30 12:39 | +10 stop | ETH | UP | 0.64 | 0.79 | 1.21 |
| 11-30 12:39 | +20 | ETH | UP | 0.64 | 0.87 | 2.05 |
| 11-30 12:39 | +15 | ETH | UP | 0.64 | 0.79 | 1.21 |
| 11-30 12:39 | +10 | ETH | UP | 0.64 | 0.79 | 1.21 |
| 11-30 12:39 | +5 | ETH | UP | 0.64 | 0.70 | 0.28 |
| 11-30 12:38 | +10 stop | HYPE | UP | 0.64 | 0.49 | -1.85 |
| 11-30 12:37 | +10 stop | BNB | UP | 0.67 | 0.48 | -2.24 |
| 11-30 12:37 | +10 stop | ZEC | UP | 0.68 | 0.53 | -1.84 |
| 11-30 12:36 | +10 stop | ZEC | DOWN | 0.32 | 0.54 | 1.86 |
| 11-30 12:36 | +10 stop | NEAR | DOWN | 0.56 | 0.77 | 1.79 |
| 11-30 12:36 | +15 | ETH | UP | 0.61 | 0.82 | 1.82 |
| 11-30 12:35 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 11-30 12:35 | +5 | ETH | UP | 0.66 | 0.73 | 0.40 |
| 11-30 12:35 | +10 stop | ETH | UP | 0.62 | 0.73 | 0.79 |
| 11-30 12:35 | +10 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 11-30 12:33 | +10 stop | BTC | UP | 0.54 | 0.36 | -2.15 |
| 11-30 12:33 | +10 stop | BNB | UP | 0.56 | 0.66 | 0.66 |
| 11-30 12:33 | +10 stop | XRP | UP | 0.71 | 0.81 | 0.75 |
| 11-30 12:33 | +10 stop | SOL | UP | 0.57 | 0.68 | 0.76 |
| 11-30 12:33 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
| 11-30 12:33 | +10 stop | HYPE | UP | 0.63 | 0.76 | 1.00 |
| 11-30 12:31 | +10 stop | SOL | DOWN | 0.58 | 0.42 | -1.96 |
| 11-30 12:31 | +20 | SOL | DOWN | 0.58 | open |  |
