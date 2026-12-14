# Range-Scalp Bot

*Updated Mon Dec 14 15:26 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 86471 | 75415 | 11056 (216) | 3 | $-23403.25 | -4.3% |
| **+10¢** | 64204 | 51273 | 12931 (270) | 3 | $-22026.62 | -5.5% |
| **+15¢** | 53737 | 39811 | 13926 (339) | 3 | $-19954.16 | -5.9% |
| **+20¢** | 47815 | 33162 | 14653 (417) | 3 | $-18080.23 | -6.0% |
| **+10¢ (15¢ stop)** | 104846 | 104558 | 288 (175) | 0 | $-38352.51 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-14 15:26 | +10 stop | HYPE | UP | 0.62 | 0.44 | -2.15 |
| 12-14 15:22 | +10 stop | HYPE | DOWN | 0.56 | 0.34 | -2.54 |
| 12-14 15:22 | +20 | HYPE | DOWN | 0.56 | open |  |
| 12-14 15:22 | +15 | HYPE | DOWN | 0.56 | open |  |
| 12-14 15:22 | +10 | HYPE | DOWN | 0.58 | open |  |
| 12-14 15:22 | +5 | HYPE | DOWN | 0.58 | open |  |
| 12-14 15:20 | +10 stop | NEAR | UP | 0.65 | 0.50 | -1.84 |
| 12-14 15:20 | +10 | NEAR | UP | 0.65 | open |  |
| 12-14 15:20 | +5 | NEAR | UP | 0.65 | open |  |
| 12-14 15:19 | +10 stop | ZEC | DOWN | 0.60 | 0.76 | 1.30 |
| 12-14 15:18 | +10 stop | ZEC | UP | 0.60 | 0.45 | -1.85 |
| 12-14 15:18 | +15 | ZEC | UP | 0.60 | open |  |
| 12-14 15:18 | +10 | ZEC | UP | 0.60 | open |  |
| 12-14 15:18 | +5 | ZEC | UP | 0.60 | open |  |
| 12-14 15:17 | +5 | HYPE | UP | 0.67 | 0.73 | 0.30 |
| 12-14 15:16 | +10 stop | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-14 15:16 | +20 | ZEC | UP | 0.55 | open |  |
| 12-14 15:16 | +15 | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-14 15:16 | +10 | ZEC | UP | 0.55 | 0.74 | 1.58 |
| 12-14 15:16 | +5 | ZEC | UP | 0.55 | 0.62 | 0.35 |
| 12-14 15:16 | +10 stop | NEAR | UP | 0.68 | 0.78 | 0.71 |
| 12-14 15:16 | +20 | NEAR | UP | 0.68 | open |  |
| 12-14 15:16 | +15 | NEAR | UP | 0.68 | open |  |
| 12-14 15:16 | +10 | NEAR | UP | 0.68 | 0.78 | 0.71 |
| 12-14 15:16 | +5 | NEAR | UP | 0.68 | 0.78 | 0.71 |
| 12-14 15:16 | +10 stop | HYPE | UP | 0.60 | 0.73 | 0.99 |
| 12-14 15:16 | +20 | HYPE | UP | 0.59 | 0.80 | 1.81 |
| 12-14 15:16 | +15 | HYPE | UP | 0.59 | 0.74 | 1.19 |
| 12-14 15:16 | +10 | HYPE | UP | 0.59 | 0.73 | 1.09 |
| 12-14 15:16 | +5 | HYPE | UP | 0.59 | 0.65 | 0.27 |
| 12-14 15:01 | +15 | NEAR | UP | 0.69 | 0.89 | 1.76 |
| 12-14 15:01 | +10 | NEAR | UP | 0.69 | 0.82 | 1.02 |
| 12-14 15:01 | +5 | NEAR | UP | 0.69 | 0.82 | 1.05 |
| 12-14 15:01 | +10 stop | NEAR | UP | 0.70 | 0.82 | 0.94 |
| 12-14 15:01 | +20 | NEAR | UP | 0.70 | 0.93 | 2.11 |
| 12-14 15:01 | +10 stop | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 15:01 | +20 | XRP | UP | 0.70 | 0.93 | 2.06 |
| 12-14 15:01 | +15 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 15:01 | +10 | XRP | UP | 0.70 | 0.86 | 1.36 |
| 12-14 15:01 | +5 | XRP | UP | 0.70 | 0.86 | 1.36 |
