# Range-Scalp Bot

*Updated Tue Dec 01 03:35 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76824 | 66983 | 9841 (172) | 4 | $-21009.58 | -4.3% |
| **+10¢** | 57201 | 45704 | 11497 (219) | 5 | $-19689.61 | -5.5% |
| **+15¢** | 47900 | 35522 | 12378 (279) | 8 | $-17720.96 | -5.9% |
| **+20¢** | 42624 | 29601 | 13023 (348) | 8 | $-16058.72 | -6.0% |
| **+10¢ (15¢ stop)** | 93597 | 93368 | 229 (138) | 1 | $-34832.40 | -6.0% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 03:35 | +5 | NEAR | UP | 0.63 | open |  |
| 12-01 03:34 | +10 stop | XRP | UP | 0.66 | 0.76 | 0.71 |
| 12-01 03:34 | +20 | XRP | UP | 0.67 | open |  |
| 12-01 03:34 | +15 | XRP | UP | 0.67 | open |  |
| 12-01 03:34 | +10 | XRP | UP | 0.67 | open |  |
| 12-01 03:34 | +5 | XRP | UP | 0.67 | 0.76 | 0.61 |
| 12-01 03:34 | +5 | SOL | UP | 0.58 | 0.63 | 0.15 |
| 12-01 03:34 | +10 stop | DOGE | DOWN | 0.57 | 0.39 | -2.15 |
| 12-01 03:33 | +10 stop | NEAR | UP | 0.56 | open |  |
| 12-01 03:33 | +15 | NEAR | UP | 0.56 | open |  |
| 12-01 03:33 | +10 | NEAR | UP | 0.56 | open |  |
| 12-01 03:33 | +5 | NEAR | UP | 0.56 | 0.62 | 0.25 |
| 12-01 03:33 | +10 stop | SOL | UP | 0.53 | 0.63 | 0.65 |
| 12-01 03:33 | +20 | SOL | UP | 0.53 | open |  |
| 12-01 03:33 | +15 | SOL | UP | 0.53 | open |  |
| 12-01 03:33 | +10 | SOL | UP | 0.53 | 0.63 | 0.65 |
| 12-01 03:33 | +5 | SOL | UP | 0.53 | 0.58 | 0.14 |
| 12-01 03:33 | +5 | ZEC | UP | 0.66 | open |  |
| 12-01 03:33 | +5 | DOGE | UP | 0.66 | open |  |
| 12-01 03:31 | +10 stop | DOGE | UP | 0.58 | 0.40 | -2.15 |
| 12-01 03:31 | +20 | DOGE | UP | 0.58 | open |  |
| 12-01 03:31 | +15 | DOGE | UP | 0.58 | open |  |
| 12-01 03:31 | +10 | DOGE | UP | 0.58 | open |  |
| 12-01 03:31 | +5 | DOGE | UP | 0.58 | 0.64 | 0.25 |
| 12-01 03:31 | +10 stop | NEAR | UP | 0.60 | 0.74 | 1.09 |
| 12-01 03:31 | +20 | NEAR | UP | 0.60 | open |  |
| 12-01 03:31 | +15 | NEAR | UP | 0.60 | 0.79 | 1.63 |
| 12-01 03:31 | +10 | NEAR | UP | 0.58 | 0.74 | 1.28 |
| 12-01 03:31 | +5 | NEAR | UP | 0.58 | 0.66 | 0.46 |
| 12-01 03:31 | +10 stop | ZEC | UP | 0.58 | 0.42 | -1.96 |
| 12-01 03:31 | +20 | ZEC | UP | 0.58 | open |  |
| 12-01 03:31 | +15 | ZEC | UP | 0.59 | open |  |
| 12-01 03:31 | +10 | ZEC | UP | 0.59 | open |  |
| 12-01 03:31 | +5 | ZEC | UP | 0.59 | 0.64 | 0.16 |
| 12-01 03:31 | +10 stop | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-01 03:31 | +20 | BTC | UP | 0.71 | open |  |
| 12-01 03:31 | +15 | BTC | UP | 0.71 | open |  |
| 12-01 03:31 | +10 | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-01 03:31 | +5 | BTC | UP | 0.71 | 0.83 | 0.95 |
| 12-01 03:31 | +10 stop | BNB | UP | 0.65 | 0.48 | -2.04 |
