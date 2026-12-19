# Range-Scalp Bot

*Updated Sat Dec 19 05:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91104 | 79483 | 11621 (235) | 0 | $-24389.56 | -4.3% |
| **+10¢** | 67550 | 53957 | 13593 (292) | 0 | $-22927.90 | -5.4% |
| **+15¢** | 56546 | 41913 | 14633 (373) | 3 | $-20593.41 | -5.8% |
| **+20¢** | 50311 | 34930 | 15381 (457) | 5 | $-18453.47 | -5.8% |
| **+10¢ (15¢ stop)** | 110151 | 109842 | 309 (188) | 0 | $-39890.88 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 05:16 | +5 | BTC | UP | 0.65 | 0.74 | 0.60 |
| 12-19 05:16 | +10 stop | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 12-19 05:16 | +20 | NEAR | UP | 0.58 | open |  |
| 12-19 05:16 | +15 | NEAR | UP | 0.58 | 0.75 | 1.38 |
| 12-19 05:16 | +10 | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 12-19 05:16 | +5 | NEAR | UP | 0.58 | 0.70 | 0.87 |
| 12-19 05:16 | +5 | BTC | UP | 0.61 | 0.66 | 0.17 |
| 12-19 05:15 | +10 stop | SOL | UP | 0.71 | 0.86 | 1.26 |
| 12-19 05:15 | +10 stop | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-19 05:15 | +20 | DOGE | UP | 0.69 | open |  |
| 12-19 05:15 | +15 | DOGE | UP | 0.70 | 0.85 | 1.26 |
| 12-19 05:15 | +10 | DOGE | UP | 0.70 | 0.82 | 0.94 |
| 12-19 05:15 | +5 | DOGE | UP | 0.70 | 0.77 | 0.42 |
| 12-19 05:15 | +10 stop | XRP | UP | 0.70 | 0.83 | 1.05 |
| 12-19 05:15 | +20 | XRP | UP | 0.70 | open |  |
| 12-19 05:15 | +15 | XRP | UP | 0.70 | open |  |
| 12-19 05:15 | +10 | XRP | UP | 0.70 | 0.83 | 1.05 |
| 12-19 05:15 | +5 | XRP | UP | 0.70 | 0.77 | 0.42 |
| 12-19 05:15 | +10 stop | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-19 05:15 | +20 | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-19 05:15 | +15 | HYPE | UP | 0.63 | 0.83 | 1.73 |
| 12-19 05:15 | +10 | HYPE | UP | 0.65 | 0.83 | 1.54 |
| 12-19 05:15 | +5 | HYPE | UP | 0.65 | 0.83 | 1.54 |
| 12-19 05:15 | +10 stop | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-19 05:15 | +20 | BTC | UP | 0.63 | open |  |
| 12-19 05:15 | +15 | BTC | UP | 0.63 | open |  |
| 12-19 05:15 | +10 | BTC | UP | 0.63 | 0.74 | 0.79 |
| 12-19 05:15 | +5 | BTC | UP | 0.63 | 0.68 | 0.17 |
| 12-19 05:15 | +10 stop | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-19 05:15 | +20 | BNB | UP | 0.70 | open |  |
| 12-19 05:15 | +15 | BNB | UP | 0.70 | open |  |
| 12-19 05:15 | +10 | BNB | UP | 0.70 | 0.80 | 0.73 |
| 12-19 05:15 | +5 | BNB | UP | 0.69 | 0.76 | 0.42 |
| 12-19 05:10 | +10 stop | HYPE | DOWN | 0.54 | 0.74 | 1.68 |
| 12-19 05:10 | +20 | HYPE | DOWN | 0.54 | 0.74 | 1.68 |
| 12-19 05:10 | +15 | HYPE | DOWN | 0.54 | 0.74 | 1.68 |
| 12-19 05:10 | +10 | HYPE | DOWN | 0.54 | 0.74 | 1.68 |
| 12-19 05:10 | +5 | HYPE | DOWN | 0.54 | 0.61 | 0.35 |
| 12-19 05:10 | +10 stop | BTC | DOWN | 0.67 | 0.80 | 1.02 |
| 12-19 05:09 | +5 | SOL | DOWN | 0.60 | 0.73 | 0.99 |
