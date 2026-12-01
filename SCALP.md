# Range-Scalp Bot

*Updated Tue Dec 01 03:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76811 | 66971 | 9840 (172) | 2 | $-21009.76 | -4.3% |
| **+10¢** | 57192 | 45696 | 11496 (219) | 3 | $-19694.22 | -5.5% |
| **+15¢** | 47894 | 35519 | 12375 (279) | 4 | $-17707.28 | -5.9% |
| **+20¢** | 42616 | 29598 | 13018 (348) | 7 | $-16037.36 | -6.0% |
| **+10¢ (15¢ stop)** | 93585 | 93356 | 229 (138) | 0 | $-34830.16 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 03:24 | +10 stop | BTC | DOWN | 0.52 | 0.32 | -2.34 |
| 12-01 03:24 | +10 stop | HYPE | DOWN | 0.67 | 0.38 | -3.23 |
| 12-01 03:24 | +10 stop | XRP | UP | 0.51 | 0.68 | 1.36 |
| 12-01 03:23 | +10 stop | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-01 03:23 | +10 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-01 03:23 | +5 | SOL | UP | 0.67 | 0.77 | 0.71 |
| 12-01 03:23 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-01 03:23 | +10 stop | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-01 03:23 | +20 | DOGE | UP | 0.56 | open |  |
| 12-01 03:23 | +10 | DOGE | UP | 0.56 | 0.67 | 0.76 |
| 12-01 03:23 | +5 | DOGE | UP | 0.56 | 0.65 | 0.56 |
| 12-01 03:22 | +10 stop | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-01 03:22 | +20 | NEAR | UP | 0.55 | 0.84 | 2.62 |
| 12-01 03:22 | +15 | NEAR | UP | 0.57 | 0.84 | 2.42 |
| 12-01 03:22 | +10 | NEAR | UP | 0.57 | 0.67 | 0.66 |
| 12-01 03:22 | +5 | NEAR | UP | 0.57 | 0.67 | 0.66 |
| 12-01 03:22 | +15 | BNB | UP | 0.68 | 0.84 | 1.34 |
| 12-01 03:22 | +5 | BNB | UP | 0.68 | 0.78 | 0.71 |
| 12-01 03:22 | +10 stop | XRP | UP | 0.70 | 0.54 | -1.93 |
| 12-01 03:22 | +10 | XRP | UP | 0.70 | open |  |
| 12-01 03:22 | +5 | XRP | UP | 0.70 | 0.75 | 0.21 |
| 12-01 03:22 | +10 stop | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-01 03:22 | +20 | ETH | UP | 0.71 | open |  |
| 12-01 03:22 | +15 | ETH | UP | 0.71 | 0.90 | 1.69 |
| 12-01 03:22 | +10 | ETH | UP | 0.71 | 0.82 | 0.84 |
| 12-01 03:22 | +5 | ETH | UP | 0.71 | 0.80 | 0.63 |
| 12-01 03:22 | +10 stop | BNB | UP | 0.69 | 0.80 | 0.83 |
| 12-01 03:22 | +10 | BNB | UP | 0.71 | 0.84 | 1.09 |
| 12-01 03:22 | +10 stop | BTC | DOWN | 0.60 | 0.44 | -1.95 |
| 12-01 03:22 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-01 03:22 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-01 03:22 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-01 03:22 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-01 03:22 | +10 stop | SOL | UP | 0.68 | 0.79 | 0.82 |
| 12-01 03:22 | +15 | SOL | UP | 0.68 | 0.84 | 1.34 |
| 12-01 03:22 | +10 | SOL | UP | 0.68 | 0.79 | 0.82 |
| 12-01 03:22 | +5 | SOL | UP | 0.68 | 0.79 | 0.86 |
| 12-01 03:21 | +10 stop | DOGE | DOWN | 0.48 | 0.68 | 1.66 |
| 12-01 03:21 | +20 | DOGE | DOWN | 0.48 | 0.68 | 1.66 |
| 12-01 03:21 | +10 | DOGE | DOWN | 0.48 | 0.68 | 1.66 |
