# Range-Scalp Bot

*Updated Thu Dec 31 04:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107728 | 93983 | 13745 (283) | 0 | $-28939.61 | -4.3% |
| **+10¢** | 79645 | 63534 | 16111 (352) | 1 | $-27582.58 | -5.5% |
| **+15¢** | 66617 | 49298 | 17319 (443) | 3 | $-24718.93 | -5.9% |
| **+20¢** | 59279 | 41062 | 18217 (545) | 4 | $-22247.46 | -6.0% |
| **+10¢ (15¢ stop)** | 129538 | 129150 | 388 (233) | 1 | $-45777.78 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 04:00 | +10 stop | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-31 04:00 | +20 | BNB | UP | 0.66 | open |  |
| 12-31 04:00 | +15 | BNB | UP | 0.66 | open |  |
| 12-31 04:00 | +10 | BNB | UP | 0.66 | 0.76 | 0.71 |
| 12-31 04:00 | +5 | BNB | UP | 0.66 | 0.71 | 0.19 |
| 12-31 04:00 | +10 stop | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-31 04:00 | +20 | BTC | UP | 0.62 | open |  |
| 12-31 04:00 | +15 | BTC | UP | 0.62 | 0.80 | 1.51 |
| 12-31 04:00 | +10 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-31 04:00 | +5 | BTC | UP | 0.62 | 0.76 | 1.10 |
| 12-31 04:00 | +10 stop | DOGE | UP | 0.66 | open |  |
| 12-31 04:00 | +20 | DOGE | UP | 0.67 | open |  |
| 12-31 04:00 | +15 | DOGE | UP | 0.67 | open |  |
| 12-31 04:00 | +10 | DOGE | UP | 0.67 | open |  |
| 12-31 04:00 | +5 | DOGE | UP | 0.67 | 0.75 | 0.50 |
| 12-31 04:00 | +10 stop | ETH | UP | 0.68 | 0.80 | 0.92 |
| 12-31 04:00 | +20 | ETH | UP | 0.68 | open |  |
| 12-31 04:00 | +15 | ETH | UP | 0.68 | open |  |
| 12-31 04:00 | +10 | ETH | UP | 0.68 | 0.80 | 0.92 |
| 12-31 04:00 | +5 | ETH | UP | 0.68 | 0.76 | 0.51 |
| 12-31 03:53 | +10 stop | SOL | UP | 0.54 | 0.66 | 0.86 |
| 12-31 03:52 | +10 stop | NEAR | DOWN | 0.64 | 0.80 | 1.31 |
| 12-31 03:50 | +10 stop | NEAR | UP | 0.61 | 0.41 | -2.34 |
| 12-31 03:50 | +15 | NEAR | UP | 0.61 | no | -6.27 |
| 12-31 03:50 | +10 | NEAR | UP | 0.61 | no | -6.27 |
| 12-31 03:50 | +5 | NEAR | UP | 0.60 | no | -6.17 |
| 12-31 03:49 | +5 | ETH | UP | 0.59 | 0.71 | 0.88 |
| 12-31 03:49 | +10 stop | SOL | UP | 0.61 | 0.76 | 1.20 |
| 12-31 03:48 | +5 | BNB | DOWN | 0.44 | 0.65 | 1.76 |
| 12-31 03:48 | +10 stop | BTC | DOWN | 0.61 | 0.32 | -3.23 |
| 12-31 03:48 | +20 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-31 03:48 | +15 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-31 03:48 | +10 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-31 03:48 | +5 | BTC | DOWN | 0.61 | yes | -6.27 |
| 12-31 03:48 | +10 stop | SOL | DOWN | 0.53 | 0.36 | -2.05 |
| 12-31 03:48 | +20 | SOL | DOWN | 0.54 | 1.00 | 4.38 |
| 12-31 03:48 | +15 | SOL | DOWN | 0.53 | 0.69 | 1.27 |
| 12-31 03:48 | +10 | SOL | DOWN | 0.53 | 0.69 | 1.27 |
| 12-31 03:48 | +5 | SOL | DOWN | 0.54 | 0.69 | 1.18 |
| 12-31 03:48 | +5 | ETH | UP | 0.59 | 0.64 | 0.16 |
