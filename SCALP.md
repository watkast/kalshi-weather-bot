# Range-Scalp Bot

*Updated Mon Nov 30 13:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76444 | 66655 | 9789 (172) | 1 | $-20863.29 | -4.3% |
| **+10¢** | 56924 | 45494 | 11430 (219) | 1 | $-19512.12 | -5.5% |
| **+15¢** | 47673 | 35371 | 12302 (279) | 1 | $-17497.46 | -5.8% |
| **+20¢** | 42422 | 29478 | 12944 (348) | 1 | $-15837.03 | -6.0% |
| **+10¢ (15¢ stop)** | 93101 | 92872 | 229 (138) | 0 | $-34549.21 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-30 13:12 | +10 stop | BTC | DOWN | 0.60 | 0.43 | -2.05 |
| 11-30 13:09 | +10 stop | BTC | DOWN | 0.59 | 0.36 | -2.64 |
| 11-30 13:09 | +5 | BTC | DOWN | 0.61 | open |  |
| 11-30 13:09 | +10 stop | ZEC | UP | 0.69 | 0.79 | 0.73 |
| 11-30 13:07 | +5 | DOGE | DOWN | 0.71 | 0.81 | 0.74 |
| 11-30 13:06 | +10 stop | BTC | DOWN | 0.61 | 0.75 | 1.09 |
| 11-30 13:05 | +5 | ETH | DOWN | 0.69 | 0.75 | 0.31 |
| 11-30 13:05 | +5 | ZEC | UP | 0.63 | 0.75 | 0.89 |
| 11-30 13:05 | +10 stop | BTC | UP | 0.56 | 0.41 | -1.85 |
| 11-30 13:04 | +5 | ETH | DOWN | 0.55 | 0.62 | 0.35 |
| 11-30 13:04 | +5 | NEAR | DOWN | 0.70 | 0.78 | 0.52 |
| 11-30 13:04 | +5 | BNB | DOWN | 0.55 | 0.66 | 0.76 |
| 11-30 13:04 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 11-30 13:04 | +5 | NEAR | DOWN | 0.64 | 0.69 | 0.18 |
| 11-30 13:04 | +10 stop | ETH | DOWN | 0.62 | 0.73 | 0.79 |
| 11-30 13:03 | +5 | ETH | DOWN | 0.56 | 0.62 | 0.25 |
| 11-30 13:03 | +10 stop | ZEC | UP | 0.61 | 0.43 | -2.15 |
| 11-30 13:03 | +20 | ZEC | UP | 0.61 | 0.82 | 1.82 |
| 11-30 13:03 | +15 | ZEC | UP | 0.61 | 0.79 | 1.51 |
| 11-30 13:03 | +10 | ZEC | UP | 0.61 | 0.75 | 1.09 |
| 11-30 13:03 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |
| 11-30 13:03 | +5 | NEAR | DOWN | 0.55 | 0.65 | 0.66 |
| 11-30 13:03 | +10 stop | BNB | DOWN | 0.55 | 0.66 | 0.74 |
| 11-30 13:03 | +5 | BNB | DOWN | 0.55 | 0.60 | 0.15 |
| 11-30 13:03 | +5 | XRP | DOWN | 0.59 | 0.64 | 0.16 |
| 11-30 13:02 | +5 | DOGE | DOWN | 0.63 | 0.71 | 0.48 |
| 11-30 13:02 | +10 stop | BTC | DOWN | 0.68 | 0.50 | -2.14 |
| 11-30 13:02 | +20 | BTC | DOWN | 0.68 | open |  |
| 11-30 13:02 | +15 | BTC | DOWN | 0.68 | open |  |
| 11-30 13:02 | +10 | BTC | DOWN | 0.68 | open |  |
| 11-30 13:02 | +5 | BTC | DOWN | 0.70 | 0.75 | 0.21 |
| 11-30 13:01 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 11-30 13:01 | +20 | BNB | DOWN | 0.64 | 0.86 | 1.94 |
| 11-30 13:01 | +15 | BNB | DOWN | 0.65 | 0.83 | 1.58 |
| 11-30 13:01 | +10 | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 11-30 13:01 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 11-30 13:01 | +10 stop | XRP | DOWN | 0.64 | 0.49 | -1.85 |
| 11-30 13:01 | +20 | XRP | DOWN | 0.64 | 0.87 | 2.05 |
| 11-30 13:01 | +15 | XRP | DOWN | 0.64 | 0.79 | 1.21 |
| 11-30 13:01 | +10 | XRP | DOWN | 0.64 | 0.79 | 1.21 |
