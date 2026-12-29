# Range-Scalp Bot

*Updated Tue Dec 29 18:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105998 | 92481 | 13517 (280) | 2 | $-28399.75 | -4.3% |
| **+10¢** | 78361 | 62515 | 15846 (348) | 4 | $-27084.72 | -5.5% |
| **+15¢** | 65530 | 48496 | 17034 (435) | 5 | $-24307.43 | -5.9% |
| **+20¢** | 58328 | 40412 | 17916 (536) | 6 | $-21838.11 | -6.0% |
| **+10¢ (15¢ stop)** | 127556 | 127177 | 379 (227) | 2 | $-45155.58 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 18:41 | +10 stop | BTC | DOWN | 0.63 | open |  |
| 12-29 18:41 | +10 stop | ETH | DOWN | 0.56 | open |  |
| 12-29 18:41 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-29 18:41 | +15 | ETH | DOWN | 0.55 | open |  |
| 12-29 18:41 | +10 | ETH | DOWN | 0.54 | 0.65 | 0.76 |
| 12-29 18:41 | +5 | ETH | DOWN | 0.54 | 0.65 | 0.76 |
| 12-29 18:40 | +10 stop | BTC | UP | 0.53 | 0.33 | -2.34 |
| 12-29 18:40 | +10 | BTC | UP | 0.53 | open |  |
| 12-29 18:40 | +5 | BTC | UP | 0.53 | open |  |
| 12-29 18:40 | +10 stop | HYPE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-29 18:40 | +15 | HYPE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-29 18:40 | +10 | HYPE | DOWN | 0.62 | 0.79 | 1.41 |
| 12-29 18:40 | +5 | HYPE | DOWN | 0.62 | 0.67 | 0.17 |
| 12-29 18:38 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-29 18:38 | +20 | BTC | UP | 0.63 | open |  |
| 12-29 18:38 | +15 | BTC | UP | 0.63 | open |  |
| 12-29 18:38 | +10 | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-29 18:38 | +5 | BTC | UP | 0.63 | 0.69 | 0.28 |
| 12-29 18:37 | +5 | ZEC | DOWN | 0.61 | 0.70 | 0.58 |
| 12-29 18:36 | +10 stop | DOGE | UP | 0.63 | 0.80 | 1.41 |
| 12-29 18:36 | +15 | XRP | DOWN | 0.60 | 0.81 | 1.82 |
| 12-29 18:35 | +10 stop | ZEC | DOWN | 0.65 | 0.78 | 1.03 |
| 12-29 18:35 | +10 stop | ETH | DOWN | 0.58 | 0.43 | -1.86 |
| 12-29 18:35 | +10 stop | HYPE | UP | 0.67 | 0.79 | 0.87 |
| 12-29 18:35 | +10 | HYPE | UP | 0.67 | 0.79 | 0.87 |
| 12-29 18:35 | +5 | HYPE | UP | 0.67 | 0.75 | 0.45 |
| 12-29 18:35 | +5 | ZEC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-29 18:34 | +10 stop | XRP | DOWN | 0.67 | 0.38 | -3.23 |
| 12-29 18:34 | +10 | XRP | DOWN | 0.67 | 0.81 | 1.13 |
| 12-29 18:34 | +10 stop | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-29 18:34 | +15 | HYPE | UP | 0.63 | 0.79 | 1.32 |
| 12-29 18:34 | +10 | HYPE | UP | 0.62 | 0.73 | 0.79 |
| 12-29 18:34 | +5 | HYPE | UP | 0.62 | 0.71 | 0.58 |
| 12-29 18:34 | +5 | XRP | DOWN | 0.65 | 0.81 | 1.33 |
| 12-29 18:34 | +10 stop | DOGE | DOWN | 0.67 | 0.49 | -2.14 |
| 12-29 18:34 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-29 18:34 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-29 18:34 | +10 | DOGE | DOWN | 0.66 | open |  |
| 12-29 18:34 | +5 | DOGE | DOWN | 0.66 | 0.71 | 0.19 |
| 12-29 18:34 | +10 stop | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
