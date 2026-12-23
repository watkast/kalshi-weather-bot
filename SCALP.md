# Range-Scalp Bot

*Updated Wed Dec 23 04:51 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96955 | 84574 | 12381 (251) | 4 | $-26113.48 | -4.3% |
| **+10¢** | 71776 | 57291 | 14485 (307) | 5 | $-24730.71 | -5.5% |
| **+15¢** | 60082 | 44499 | 15583 (391) | 7 | $-22181.44 | -5.9% |
| **+20¢** | 53419 | 37026 | 16393 (482) | 9 | $-20048.62 | -6.0% |
| **+10¢ (15¢ stop)** | 116983 | 116641 | 342 (203) | 4 | $-42156.46 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 04:50 | +5 | DOGE | UP | 0.65 | open |  |
| 12-23 04:50 | +5 | BTC | UP | 0.66 | open |  |
| 12-23 04:50 | +10 stop | NEAR | UP | 0.67 | open |  |
| 12-23 04:50 | +10 | NEAR | UP | 0.71 | open |  |
| 12-23 04:50 | +5 | NEAR | UP | 0.71 | open |  |
| 12-23 04:49 | +10 stop | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-23 04:49 | +10 | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-23 04:49 | +5 | NEAR | UP | 0.55 | 0.65 | 0.66 |
| 12-23 04:49 | +10 stop | DOGE | UP | 0.65 | open |  |
| 12-23 04:49 | +5 | DOGE | UP | 0.65 | 0.71 | 0.29 |
| 12-23 04:49 | +5 | HYPE | DOWN | 0.58 | 0.80 | 1.90 |
| 12-23 04:48 | +10 stop | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-23 04:48 | +10 | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-23 04:48 | +5 | NEAR | UP | 0.50 | 0.63 | 0.95 |
| 12-23 04:48 | +5 | ETH | UP | 0.66 | open |  |
| 12-23 04:48 | +5 | HYPE | UP | 0.53 | 0.61 | 0.45 |
| 12-23 04:47 | +10 stop | ZEC | UP | 0.61 | 0.45 | -1.95 |
| 12-23 04:47 | +20 | ZEC | UP | 0.60 | open |  |
| 12-23 04:47 | +15 | ZEC | UP | 0.60 | open |  |
| 12-23 04:47 | +10 | ZEC | UP | 0.60 | 0.71 | 0.78 |
| 12-23 04:47 | +5 | ZEC | UP | 0.60 | 0.68 | 0.47 |
| 12-23 04:47 | +5 | HYPE | UP | 0.56 | 0.61 | 0.15 |
| 12-23 04:46 | +10 stop | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-23 04:46 | +20 | XRP | UP | 0.71 | open |  |
| 12-23 04:46 | +15 | XRP | UP | 0.71 | 0.86 | 1.26 |
| 12-23 04:46 | +10 | XRP | UP | 0.71 | 0.82 | 0.84 |
| 12-23 04:46 | +5 | XRP | UP | 0.71 | 0.78 | 0.42 |
| 12-23 04:46 | +10 stop | ETH | UP | 0.61 | open |  |
| 12-23 04:46 | +20 | ETH | UP | 0.61 | open |  |
| 12-23 04:46 | +15 | ETH | UP | 0.61 | open |  |
| 12-23 04:46 | +10 | ETH | UP | 0.61 | open |  |
| 12-23 04:46 | +5 | ETH | UP | 0.61 | 0.69 | 0.48 |
| 12-23 04:46 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-23 04:46 | +20 | BNB | UP | 0.66 | open |  |
| 12-23 04:46 | +15 | BNB | UP | 0.66 | 0.81 | 1.23 |
| 12-23 04:46 | +10 | BNB | UP | 0.65 | 0.76 | 0.81 |
| 12-23 04:46 | +5 | BNB | UP | 0.66 | 0.71 | 0.19 |
| 12-23 04:46 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
| 12-23 04:46 | +20 | DOGE | UP | 0.68 | open |  |
| 12-23 04:46 | +15 | DOGE | UP | 0.69 | open |  |
