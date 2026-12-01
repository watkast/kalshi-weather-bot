# Range-Scalp Bot

*Updated Tue Dec 01 04:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76883 | 67041 | 9842 (172) | 2 | $-20974.07 | -4.3% |
| **+10¢** | 57246 | 45748 | 11498 (219) | 2 | $-19640.64 | -5.5% |
| **+15¢** | 47939 | 35560 | 12379 (279) | 2 | $-17661.14 | -5.9% |
| **+20¢** | 42662 | 29638 | 13024 (348) | 2 | $-15983.64 | -6.0% |
| **+10¢ (15¢ stop)** | 93672 | 93443 | 229 (138) | 0 | $-34829.30 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 04:25 | +10 stop | HYPE | DOWN | 0.52 | 0.77 | 2.19 |
| 12-01 04:18 | +10 stop | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-01 04:17 | +10 stop | XRP | UP | 0.51 | 0.35 | -1.93 |
| 12-01 04:17 | +20 | XRP | UP | 0.51 | open |  |
| 12-01 04:17 | +15 | XRP | UP | 0.51 | open |  |
| 12-01 04:17 | +10 | XRP | UP | 0.51 | open |  |
| 12-01 04:17 | +5 | XRP | UP | 0.50 | open |  |
| 12-01 04:17 | +10 stop | NEAR | DOWN | 0.68 | 0.78 | 0.72 |
| 12-01 04:17 | +20 | NEAR | DOWN | 0.61 | 0.84 | 2.03 |
| 12-01 04:17 | +15 | NEAR | DOWN | 0.61 | 0.78 | 1.40 |
| 12-01 04:17 | +10 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-01 04:17 | +5 | NEAR | DOWN | 0.60 | 0.78 | 1.50 |
| 12-01 04:17 | +10 stop | HYPE | UP | 0.60 | 0.34 | -2.93 |
| 12-01 04:17 | +20 | HYPE | UP | 0.60 | open |  |
| 12-01 04:17 | +15 | HYPE | UP | 0.60 | open |  |
| 12-01 04:17 | +10 | HYPE | UP | 0.60 | open |  |
| 12-01 04:17 | +5 | HYPE | UP | 0.60 | open |  |
| 12-01 04:17 | +10 stop | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 04:17 | +20 | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 04:17 | +15 | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 04:17 | +10 | ZEC | DOWN | 0.59 | 0.81 | 1.92 |
| 12-01 04:17 | +5 | ZEC | DOWN | 0.59 | 0.68 | 0.57 |
| 12-01 04:16 | +5 | BNB | DOWN | 0.63 | 0.79 | 1.31 |
| 12-01 04:15 | +10 stop | DOGE | DOWN | 0.68 | 0.80 | 0.93 |
| 12-01 04:15 | +20 | DOGE | DOWN | 0.68 | 0.88 | 1.77 |
| 12-01 04:15 | +15 | DOGE | DOWN | 0.68 | 0.84 | 1.35 |
| 12-01 04:15 | +10 | DOGE | DOWN | 0.68 | 0.80 | 0.93 |
| 12-01 04:15 | +5 | DOGE | DOWN | 0.68 | 0.80 | 0.93 |
| 12-01 04:15 | +10 stop | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-01 04:15 | +20 | BTC | DOWN | 0.58 | 0.84 | 2.32 |
| 12-01 04:15 | +15 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-01 04:15 | +10 | BTC | DOWN | 0.58 | 0.73 | 1.18 |
| 12-01 04:15 | +5 | BTC | DOWN | 0.58 | 0.66 | 0.46 |
| 12-01 04:15 | +10 stop | ETH | DOWN | 0.61 | 0.78 | 1.43 |
| 12-01 04:15 | +20 | ETH | DOWN | 0.61 | 0.83 | 1.96 |
| 12-01 04:15 | +15 | ETH | DOWN | 0.61 | 0.78 | 1.43 |
| 12-01 04:15 | +10 | ETH | DOWN | 0.61 | 0.78 | 1.43 |
| 12-01 04:15 | +5 | ETH | DOWN | 0.61 | 0.68 | 0.40 |
| 12-01 04:15 | +10 stop | BNB | DOWN | 0.62 | 0.79 | 1.41 |
| 12-01 04:15 | +20 | BNB | DOWN | 0.62 | 0.85 | 2.04 |
