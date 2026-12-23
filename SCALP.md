# Range-Scalp Bot

*Updated Wed Dec 23 04:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96881 | 84516 | 12365 (251) | 3 | $-26042.53 | -4.3% |
| **+10¢** | 71723 | 57258 | 14465 (307) | 4 | $-24634.24 | -5.5% |
| **+15¢** | 60041 | 44477 | 15564 (391) | 4 | $-22095.02 | -5.9% |
| **+20¢** | 53381 | 37010 | 16371 (481) | 6 | $-19954.20 | -6.0% |
| **+10¢ (15¢ stop)** | 116901 | 116559 | 342 (203) | 0 | $-42132.26 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 03:59 | +10 stop | DOGE | UP | 0.45 | 0.64 | 1.55 |
| 12-23 03:59 | +10 stop | SOL | DOWN | 0.67 | 1.00 | 3.11 |
| 12-23 03:58 | +10 stop | HYPE | UP | 0.64 | 0.81 | 1.42 |
| 12-23 03:58 | +15 | HYPE | UP | 0.64 | 0.81 | 1.46 |
| 12-23 03:58 | +10 | HYPE | UP | 0.66 | 0.81 | 1.23 |
| 12-23 03:58 | +5 | HYPE | UP | 0.66 | 0.73 | 0.40 |
| 12-23 03:57 | +10 stop | SOL | DOWN | 0.71 | 0.53 | -2.13 |
| 12-23 03:57 | +10 stop | BTC | DOWN | 0.69 | 0.32 | -4.01 |
| 12-23 03:57 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-23 03:57 | +15 | XRP | UP | 0.63 | 0.83 | 1.73 |
| 12-23 03:57 | +10 | XRP | UP | 0.63 | 0.75 | 0.89 |
| 12-23 03:57 | +5 | XRP | UP | 0.66 | 0.75 | 0.60 |
| 12-23 03:55 | +10 stop | BTC | UP | 0.63 | 0.41 | -2.54 |
| 12-23 03:55 | +10 stop | XRP | UP | 0.65 | 0.80 | 1.22 |
| 12-23 03:55 | +15 | XRP | UP | 0.64 | 0.80 | 1.31 |
| 12-23 03:55 | +10 | XRP | UP | 0.64 | 0.80 | 1.31 |
| 12-23 03:55 | +5 | XRP | UP | 0.63 | 0.80 | 1.41 |
| 12-23 03:55 | +20 | NEAR | UP | 0.70 | 0.93 | 2.08 |
| 12-23 03:55 | +15 | NEAR | UP | 0.70 | 0.93 | 2.08 |
| 12-23 03:55 | +5 | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-23 03:55 | +10 stop | SOL | UP | 0.53 | 0.36 | -2.05 |
| 12-23 03:55 | +10 stop | BNB | UP | 0.61 | 0.40 | -2.44 |
| 12-23 03:55 | +15 | BNB | UP | 0.62 | 0.77 | 1.24 |
| 12-23 03:55 | +10 | BNB | UP | 0.62 | 0.77 | 1.20 |
| 12-23 03:55 | +5 | BNB | UP | 0.63 | 0.77 | 1.10 |
| 12-23 03:55 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-23 03:54 | +10 stop | SOL | UP | 0.70 | 0.54 | -1.93 |
| 12-23 03:54 | +20 | SOL | UP | 0.70 | open |  |
| 12-23 03:54 | +15 | SOL | UP | 0.70 | open |  |
| 12-23 03:54 | +10 | SOL | UP | 0.70 | open |  |
| 12-23 03:54 | +5 | SOL | UP | 0.70 | open |  |
| 12-23 03:54 | +5 | ZEC | UP | 0.70 | 0.76 | 0.32 |
| 12-23 03:52 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-23 03:52 | +10 | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-23 03:52 | +10 stop | ZEC | UP | 0.65 | 0.76 | 0.81 |
| 12-23 03:52 | +5 | ZEC | UP | 0.64 | 0.72 | 0.48 |
| 12-23 03:52 | +10 stop | DOGE | UP | 0.66 | 0.49 | -2.03 |
| 12-23 03:52 | +15 | DOGE | UP | 0.66 | open |  |
| 12-23 03:52 | +10 | DOGE | UP | 0.66 | open |  |
| 12-23 03:52 | +5 | DOGE | UP | 0.66 | open |  |
