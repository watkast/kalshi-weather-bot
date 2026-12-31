# Range-Scalp Bot

*Updated Thu Dec 31 03:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107690 | 93950 | 13740 (283) | 3 | $-28935.54 | -4.3% |
| **+10¢** | 79612 | 63509 | 16103 (352) | 3 | $-27559.78 | -5.5% |
| **+15¢** | 66588 | 49277 | 17311 (443) | 5 | $-24702.70 | -5.9% |
| **+20¢** | 59255 | 41046 | 18209 (545) | 7 | $-22234.81 | -6.0% |
| **+10¢ (15¢ stop)** | 129489 | 129101 | 388 (233) | 2 | $-45779.50 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 03:21 | +10 stop | NEAR | UP | 0.53 | open |  |
| 12-31 03:21 | +20 | NEAR | UP | 0.53 | open |  |
| 12-31 03:21 | +15 | NEAR | UP | 0.53 | open |  |
| 12-31 03:21 | +10 | NEAR | UP | 0.53 | open |  |
| 12-31 03:21 | +5 | NEAR | UP | 0.53 | open |  |
| 12-31 03:20 | +5 | HYPE | UP | 0.66 | open |  |
| 12-31 03:19 | +10 stop | ETH | DOWN | 0.53 | open |  |
| 12-31 03:17 | +10 stop | BNB | DOWN | 0.53 | 0.26 | -3.02 |
| 12-31 03:17 | +20 | BNB | DOWN | 0.53 | open |  |
| 12-31 03:17 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-31 03:17 | +10 | BNB | DOWN | 0.52 | open |  |
| 12-31 03:17 | +5 | BNB | DOWN | 0.52 | 0.57 | 0.14 |
| 12-31 03:17 | +5 | BTC | UP | 0.65 | 0.71 | 0.29 |
| 12-31 03:16 | +10 stop | ETH | UP | 0.60 | 0.43 | -2.05 |
| 12-31 03:16 | +20 | ETH | UP | 0.61 | open |  |
| 12-31 03:16 | +15 | ETH | UP | 0.61 | open |  |
| 12-31 03:16 | +10 | ETH | UP | 0.61 | open |  |
| 12-31 03:16 | +5 | ETH | UP | 0.61 | open |  |
| 12-31 03:16 | +10 stop | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-31 03:16 | +20 | HYPE | UP | 0.57 | open |  |
| 12-31 03:16 | +15 | HYPE | UP | 0.57 | open |  |
| 12-31 03:16 | +10 | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-31 03:16 | +5 | HYPE | UP | 0.56 | 0.61 | 0.15 |
| 12-31 03:16 | +10 stop | ZEC | UP | 0.61 | 0.76 | 1.20 |
| 12-31 03:16 | +20 | ZEC | UP | 0.61 | open |  |
| 12-31 03:16 | +15 | ZEC | UP | 0.61 | 0.76 | 1.20 |
| 12-31 03:16 | +10 | ZEC | UP | 0.61 | 0.76 | 1.20 |
| 12-31 03:16 | +5 | ZEC | UP | 0.61 | 0.68 | 0.37 |
| 12-31 03:15 | +10 stop | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-31 03:15 | +20 | BTC | UP | 0.64 | open |  |
| 12-31 03:15 | +15 | BTC | UP | 0.64 | open |  |
| 12-31 03:15 | +10 | BTC | UP | 0.64 | 0.76 | 0.90 |
| 12-31 03:15 | +5 | BTC | UP | 0.64 | 0.71 | 0.38 |
| 12-31 03:15 | +10 stop | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-31 03:15 | +20 | DOGE | UP | 0.68 | 0.90 | 1.98 |
| 12-31 03:15 | +15 | DOGE | UP | 0.68 | 0.83 | 1.24 |
| 12-31 03:15 | +10 | DOGE | UP | 0.68 | 0.81 | 1.03 |
| 12-31 03:15 | +5 | DOGE | UP | 0.68 | 0.75 | 0.40 |
| 12-31 03:15 | +10 stop | SOL | UP | 0.66 | 0.76 | 0.71 |
| 12-31 03:15 | +20 | SOL | UP | 0.66 | open |  |
