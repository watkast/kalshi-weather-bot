# Range-Scalp Bot

*Updated Wed Dec 23 21:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97790 | 85302 | 12488 (251) | 5 | $-26369.31 | -4.3% |
| **+10¢** | 72379 | 57764 | 14615 (307) | 5 | $-25021.01 | -5.5% |
| **+15¢** | 60592 | 44878 | 15714 (391) | 5 | $-22379.96 | -5.9% |
| **+20¢** | 53882 | 37355 | 16527 (483) | 5 | $-20159.25 | -6.0% |
| **+10¢ (15¢ stop)** | 117956 | 117614 | 342 (203) | 0 | $-42444.51 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 21:26 | +10 stop | BTC | UP | 0.68 | 0.45 | -2.64 |
| 12-23 21:25 | +10 stop | BTC | DOWN | 0.68 | 0.43 | -2.84 |
| 12-23 21:25 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-23 21:25 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-23 21:22 | +10 stop | ZEC | UP | 0.56 | 0.28 | -3.13 |
| 12-23 21:22 | +10 stop | XRP | DOWN | 0.55 | 0.82 | 2.41 |
| 12-23 21:22 | +10 stop | BNB | DOWN | 0.52 | 0.87 | 3.24 |
| 12-23 21:21 | +10 | ZEC | UP | 0.62 | open |  |
| 12-23 21:21 | +10 stop | DOGE | UP | 0.63 | 0.46 | -2.05 |
| 12-23 21:21 | +15 | DOGE | UP | 0.63 | open |  |
| 12-23 21:21 | +10 | DOGE | UP | 0.63 | open |  |
| 12-23 21:21 | +5 | DOGE | UP | 0.63 | open |  |
| 12-23 21:20 | +10 stop | XRP | UP | 0.47 | 0.31 | -1.93 |
| 12-23 21:20 | +10 stop | BNB | UP | 0.68 | 0.52 | -1.94 |
| 12-23 21:20 | +10 | BNB | UP | 0.68 | open |  |
| 12-23 21:20 | +5 | BNB | UP | 0.68 | open |  |
| 12-23 21:20 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-23 21:20 | +10 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-23 21:20 | +5 | HYPE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-23 21:20 | +10 stop | ZEC | UP | 0.70 | 0.50 | -2.33 |
| 12-23 21:20 | +5 | ZEC | UP | 0.70 | open |  |
| 12-23 21:20 | +10 stop | ZEC | DOWN | 0.35 | 0.57 | 1.86 |
| 12-23 21:20 | +5 | ZEC | DOWN | 0.36 | 0.57 | 1.75 |
| 12-23 21:19 | +10 stop | XRP | DOWN | 0.58 | 0.41 | -2.05 |
| 12-23 21:19 | +15 | BTC | UP | 0.67 | open |  |
| 12-23 21:19 | +5 | BTC | UP | 0.67 | 0.73 | 0.30 |
| 12-23 21:19 | +10 stop | BNB | UP | 0.55 | 0.66 | 0.76 |
| 12-23 21:19 | +10 | BNB | UP | 0.55 | 0.66 | 0.76 |
| 12-23 21:19 | +5 | BNB | UP | 0.55 | 0.66 | 0.76 |
| 12-23 21:18 | +10 stop | SOL | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 21:18 | +10 | SOL | DOWN | 0.65 | 0.80 | 1.22 |
| 12-23 21:18 | +5 | SOL | DOWN | 0.65 | 0.74 | 0.60 |
| 12-23 21:18 | +10 stop | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-23 21:18 | +10 | DOGE | UP | 0.66 | 0.76 | 0.71 |
| 12-23 21:18 | +5 | DOGE | UP | 0.66 | 0.73 | 0.40 |
| 12-23 21:18 | +10 stop | BNB | UP | 0.53 | 0.66 | 0.96 |
| 12-23 21:18 | +10 | BNB | UP | 0.53 | 0.66 | 0.96 |
| 12-23 21:18 | +5 | BNB | UP | 0.53 | 0.66 | 0.96 |
| 12-23 21:18 | +5 | ZEC | UP | 0.53 | 0.58 | 0.14 |
| 12-23 21:18 | +5 | NEAR | DOWN | 0.68 | 0.73 | 0.20 |
