# Range-Scalp Bot

*Updated Tue Dec 01 06:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 77066 | 67205 | 9861 (172) | 6 | $-21013.23 | -4.3% |
| **+10¢** | 57363 | 45840 | 11523 (219) | 8 | $-19694.77 | -5.5% |
| **+15¢** | 48036 | 35630 | 12406 (279) | 8 | $-17724.01 | -5.9% |
| **+20¢** | 42743 | 29690 | 13053 (348) | 8 | $-16051.67 | -6.0% |
| **+10¢ (15¢ stop)** | 93872 | 93643 | 229 (138) | 0 | $-34903.51 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 06:26 | +10 stop | ZEC | UP | 0.49 | 0.66 | 1.36 |
| 12-01 06:25 | +10 stop | BTC | UP | 0.54 | 0.39 | -1.85 |
| 12-01 06:25 | +5 | BTC | UP | 0.54 | 0.59 | 0.15 |
| 12-01 06:25 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-01 06:24 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.79 |
| 12-01 06:24 | +20 | NEAR | DOWN | 0.70 | 0.96 | 2.41 |
| 12-01 06:24 | +15 | NEAR | DOWN | 0.70 | 0.87 | 1.42 |
| 12-01 06:24 | +10 | NEAR | DOWN | 0.70 | 0.81 | 0.79 |
| 12-01 06:24 | +5 | NEAR | DOWN | 0.70 | 0.81 | 0.79 |
| 12-01 06:23 | +10 stop | ZEC | DOWN | 0.59 | 0.38 | -2.44 |
| 12-01 06:23 | +10 stop | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-01 06:23 | +5 | BTC | DOWN | 0.62 | 0.76 | 1.10 |
| 12-01 06:23 | +10 stop | SOL | DOWN | 0.65 | 0.75 | 0.70 |
| 12-01 06:23 | +5 | NEAR | DOWN | 0.66 | 0.78 | 0.91 |
| 12-01 06:22 | +10 stop | NEAR | DOWN | 0.66 | 0.78 | 0.91 |
| 12-01 06:22 | +10 stop | BNB | DOWN | 0.64 | 0.86 | 1.94 |
| 12-01 06:22 | +5 | BTC | UP | 0.52 | 0.61 | 0.55 |
| 12-01 06:22 | +10 stop | DOGE | DOWN | 0.70 | 0.86 | 1.36 |
| 12-01 06:21 | +10 stop | XRP | DOWN | 0.66 | 0.79 | 1.02 |
| 12-01 06:21 | +5 | BNB | UP | 0.62 | open |  |
| 12-01 06:21 | +5 | ETH | UP | 0.60 | open |  |
| 12-01 06:21 | +5 | SOL | UP | 0.64 | open |  |
| 12-01 06:20 | +5 | BNB | UP | 0.57 | 0.66 | 0.56 |
| 12-01 06:20 | +10 stop | ETH | UP | 0.57 | 0.36 | -2.45 |
| 12-01 06:20 | +5 | ETH | UP | 0.57 | 0.64 | 0.35 |
| 12-01 06:20 | +10 stop | BTC | UP | 0.67 | 0.51 | -1.94 |
| 12-01 06:20 | +5 | ZEC | UP | 0.70 | open |  |
| 12-01 06:20 | +5 | BTC | UP | 0.61 | 0.66 | 0.17 |
| 12-01 06:20 | +5 | BNB | UP | 0.61 | 0.67 | 0.27 |
| 12-01 06:20 | +5 | SOL | UP | 0.60 | 0.69 | 0.58 |
| 12-01 06:19 | +5 | ZEC | UP | 0.62 | 0.67 | 0.17 |
| 12-01 06:19 | +5 | BTC | UP | 0.61 | 0.66 | 0.19 |
| 12-01 06:19 | +5 | ETH | UP | 0.62 | 0.68 | 0.27 |
| 12-01 06:19 | +10 stop | BNB | UP | 0.60 | 0.44 | -1.95 |
| 12-01 06:19 | +10 | BNB | UP | 0.60 | open |  |
| 12-01 06:19 | +5 | BNB | UP | 0.61 | 0.66 | 0.17 |
| 12-01 06:19 | +5 | SOL | UP | 0.60 | 0.68 | 0.47 |
| 12-01 06:19 | +10 stop | NEAR | UP | 0.65 | 0.47 | -2.14 |
| 12-01 06:18 | +5 | HYPE | DOWN | 0.56 | 0.62 | 0.25 |
| 12-01 06:18 | +5 | DOGE | UP | 0.64 | open |  |
