# Range-Scalp Bot

*Updated Wed Dec 23 04:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96937 | 84558 | 12379 (251) | 3 | $-26108.40 | -4.3% |
| **+10¢** | 71766 | 57283 | 14483 (307) | 3 | $-24723.46 | -5.5% |
| **+15¢** | 60076 | 44495 | 15581 (391) | 3 | $-22176.07 | -5.9% |
| **+20¢** | 53415 | 37024 | 16391 (482) | 3 | $-20041.28 | -6.0% |
| **+10¢ (15¢ stop)** | 116972 | 116630 | 342 (203) | 1 | $-42160.68 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 04:40 | +10 stop | SOL | UP | 0.69 | open |  |
| 12-23 04:40 | +20 | SOL | UP | 0.68 | open |  |
| 12-23 04:40 | +15 | SOL | UP | 0.69 | open |  |
| 12-23 04:40 | +10 | SOL | UP | 0.68 | open |  |
| 12-23 04:40 | +5 | SOL | UP | 0.68 | open |  |
| 12-23 04:40 | +10 stop | HYPE | UP | 0.60 | 0.72 | 0.88 |
| 12-23 04:40 | +10 | HYPE | UP | 0.60 | 0.72 | 0.88 |
| 12-23 04:40 | +5 | HYPE | UP | 0.60 | 0.72 | 0.89 |
| 12-23 04:37 | +10 stop | NEAR | DOWN | 0.63 | 0.78 | 1.20 |
| 12-23 04:36 | +10 stop | ZEC | DOWN | 0.49 | 0.64 | 1.15 |
| 12-23 04:36 | +15 | ZEC | DOWN | 0.49 | 0.64 | 1.15 |
| 12-23 04:35 | +10 stop | ZEC | UP | 0.55 | 0.37 | -2.15 |
| 12-23 04:35 | +10 stop | NEAR | UP | 0.65 | 0.38 | -3.03 |
| 12-23 04:35 | +20 | NEAR | UP | 0.64 | open |  |
| 12-23 04:35 | +15 | NEAR | UP | 0.64 | open |  |
| 12-23 04:35 | +10 | NEAR | UP | 0.64 | open |  |
| 12-23 04:35 | +5 | NEAR | UP | 0.64 | open |  |
| 12-23 04:32 | +5 | ZEC | UP | 0.68 | open |  |
| 12-23 04:32 | +10 stop | ZEC | UP | 0.71 | 0.55 | -1.93 |
| 12-23 04:32 | +10 | ZEC | UP | 0.71 | open |  |
| 12-23 04:31 | +10 stop | ZEC | DOWN | 0.46 | 0.57 | 0.74 |
| 12-23 04:31 | +20 | ZEC | DOWN | 0.46 | 0.72 | 2.27 |
| 12-23 04:31 | +15 | ZEC | DOWN | 0.46 | 0.62 | 1.25 |
| 12-23 04:31 | +10 | ZEC | DOWN | 0.46 | 0.57 | 0.74 |
| 12-23 04:31 | +5 | ZEC | DOWN | 0.46 | 0.57 | 0.74 |
| 12-23 04:31 | +10 stop | HYPE | UP | 0.68 | 0.82 | 1.13 |
| 12-23 04:31 | +10 | HYPE | UP | 0.68 | 0.82 | 1.13 |
| 12-23 04:31 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-23 04:31 | +5 | SOL | UP | 0.68 | 0.74 | 0.30 |
| 12-23 04:31 | +5 | BTC | UP | 0.71 | 0.77 | 0.32 |
| 12-23 04:31 | +10 stop | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-23 04:31 | +20 | BNB | UP | 0.67 | 0.88 | 1.86 |
| 12-23 04:31 | +15 | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-23 04:31 | +10 | BNB | UP | 0.67 | 0.82 | 1.23 |
| 12-23 04:31 | +5 | BNB | UP | 0.67 | 0.75 | 0.50 |
| 12-23 04:31 | +10 stop | XRP | UP | 0.64 | 0.78 | 1.10 |
| 12-23 04:31 | +20 | XRP | UP | 0.64 | 0.84 | 1.73 |
| 12-23 04:31 | +15 | XRP | UP | 0.65 | 0.81 | 1.33 |
| 12-23 04:31 | +10 | XRP | UP | 0.65 | 0.78 | 1.01 |
| 12-23 04:31 | +5 | XRP | UP | 0.65 | 0.78 | 1.01 |
