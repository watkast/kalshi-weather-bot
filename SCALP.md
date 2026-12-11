# Range-Scalp Bot

*Updated Fri Dec 11 09:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84411 | 73623 | 10788 (208) | 1 | $-22851.22 | -4.3% |
| **+10¢** | 62677 | 50045 | 12632 (261) | 3 | $-21624.68 | -5.5% |
| **+15¢** | 52465 | 38858 | 13607 (327) | 4 | $-19629.38 | -6.0% |
| **+20¢** | 46694 | 32386 | 14308 (404) | 4 | $-17708.26 | -6.0% |
| **+10¢ (15¢ stop)** | 102414 | 102137 | 277 (168) | 2 | $-37720.77 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-11 09:18 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-11 09:18 | +20 | XRP | UP | 0.68 | open |  |
| 12-11 09:18 | +15 | XRP | UP | 0.68 | open |  |
| 12-11 09:18 | +10 | XRP | UP | 0.68 | open |  |
| 12-11 09:18 | +5 | XRP | UP | 0.67 | 0.77 | 0.71 |
| 12-11 09:18 | +5 | BTC | UP | 0.69 | 0.75 | 0.31 |
| 12-11 09:18 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-11 09:18 | +10 stop | NEAR | UP | 0.65 | open |  |
| 12-11 09:17 | +10 stop | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-11 09:17 | +20 | BTC | UP | 0.65 | open |  |
| 12-11 09:17 | +15 | BTC | UP | 0.65 | open |  |
| 12-11 09:17 | +10 | BTC | UP | 0.65 | 0.75 | 0.70 |
| 12-11 09:17 | +5 | BTC | UP | 0.65 | 0.70 | 0.19 |
| 12-11 09:17 | +15 | BNB | UP | 0.69 | open |  |
| 12-11 09:17 | +10 | BNB | UP | 0.69 | open |  |
| 12-11 09:17 | +5 | BNB | UP | 0.69 | 0.75 | 0.31 |
| 12-11 09:17 | +10 stop | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-11 09:17 | +20 | ZEC | UP | 0.70 | 0.95 | 2.28 |
| 12-11 09:17 | +15 | ZEC | UP | 0.70 | 0.87 | 1.47 |
| 12-11 09:17 | +10 | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-11 09:17 | +5 | ZEC | UP | 0.70 | 0.82 | 0.94 |
| 12-11 09:17 | +10 stop | BNB | UP | 0.70 | open |  |
| 12-11 09:17 | +20 | BNB | UP | 0.71 | open |  |
| 12-11 09:16 | +10 stop | NEAR | DOWN | 0.55 | 0.36 | -2.25 |
| 12-11 09:16 | +20 | NEAR | DOWN | 0.55 | open |  |
| 12-11 09:16 | +15 | NEAR | DOWN | 0.55 | open |  |
| 12-11 09:16 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-11 09:16 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-11 09:16 | +10 stop | ETH | UP | 0.63 | 0.73 | 0.70 |
| 12-11 09:16 | +20 | ETH | UP | 0.62 | 0.82 | 1.72 |
| 12-11 09:16 | +15 | ETH | UP | 0.62 | 0.80 | 1.51 |
| 12-11 09:16 | +10 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-11 09:16 | +5 | ETH | UP | 0.62 | 0.73 | 0.79 |
| 12-11 09:16 | +10 stop | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-11 09:16 | +20 | XRP | UP | 0.58 | 0.79 | 1.80 |
| 12-11 09:16 | +15 | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-11 09:16 | +10 | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-11 09:16 | +5 | XRP | UP | 0.58 | 0.63 | 0.15 |
| 12-11 09:16 | +10 stop | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-11 09:16 | +20 | SOL | UP | 0.60 | 0.82 | 1.92 |
