# Range-Scalp Bot

*Updated Wed Dec 30 20:20 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 107240 | 93569 | 13671 (282) | 6 | $-28736.07 | -4.3% |
| **+10¢** | 79266 | 63237 | 16029 (351) | 6 | $-27397.53 | -5.5% |
| **+15¢** | 66290 | 49059 | 17231 (441) | 6 | $-24568.89 | -5.9% |
| **+20¢** | 58993 | 40875 | 18118 (543) | 8 | $-22051.46 | -6.0% |
| **+10¢ (15¢ stop)** | 128972 | 128584 | 388 (233) | 4 | $-45637.42 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 20:20 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-30 20:20 | +10 stop | BNB | UP | 0.64 | open |  |
| 12-30 20:20 | +5 | BNB | UP | 0.64 | open |  |
| 12-30 20:19 | +10 stop | BTC | DOWN | 0.51 | open |  |
| 12-30 20:19 | +5 | BTC | DOWN | 0.51 | 0.59 | 0.45 |
| 12-30 20:19 | +10 stop | NEAR | DOWN | 0.65 | open |  |
| 12-30 20:19 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-30 20:19 | +5 | NEAR | DOWN | 0.66 | open |  |
| 12-30 20:18 | +5 | DOGE | UP | 0.69 | open |  |
| 12-30 20:18 | +10 stop | BTC | UP | 0.55 | 0.36 | -2.25 |
| 12-30 20:18 | +10 stop | XRP | UP | 0.61 | 0.45 | -1.95 |
| 12-30 20:18 | +20 | XRP | UP | 0.61 | open |  |
| 12-30 20:18 | +15 | XRP | UP | 0.62 | open |  |
| 12-30 20:18 | +10 | XRP | UP | 0.62 | open |  |
| 12-30 20:18 | +5 | XRP | UP | 0.62 | open |  |
| 12-30 20:17 | +10 stop | ZEC | UP | 0.62 | 0.74 | 0.85 |
| 12-30 20:17 | +20 | ZEC | UP | 0.62 | open |  |
| 12-30 20:17 | +15 | ZEC | UP | 0.60 | 0.77 | 1.40 |
| 12-30 20:17 | +10 | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 12-30 20:17 | +5 | ZEC | UP | 0.60 | 0.74 | 1.09 |
| 12-30 20:16 | +10 stop | BTC | DOWN | 0.56 | 0.40 | -1.95 |
| 12-30 20:16 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-30 20:16 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-30 20:16 | +10 | BTC | DOWN | 0.56 | open |  |
| 12-30 20:16 | +5 | BTC | DOWN | 0.56 | 0.63 | 0.35 |
| 12-30 20:16 | +10 stop | HYPE | UP | 0.65 | 0.78 | 1.03 |
| 12-30 20:16 | +20 | HYPE | UP | 0.65 | open |  |
| 12-30 20:16 | +15 | HYPE | UP | 0.65 | 0.80 | 1.24 |
| 12-30 20:16 | +10 | HYPE | UP | 0.65 | 0.78 | 1.03 |
| 12-30 20:16 | +5 | HYPE | UP | 0.63 | 0.70 | 0.38 |
| 12-30 20:15 | +10 stop | DOGE | UP | 0.64 | open |  |
| 12-30 20:15 | +20 | DOGE | UP | 0.64 | open |  |
| 12-30 20:15 | +15 | DOGE | UP | 0.64 | open |  |
| 12-30 20:15 | +10 | DOGE | UP | 0.64 | open |  |
| 12-30 20:15 | +5 | DOGE | UP | 0.64 | 0.69 | 0.18 |
| 12-30 20:15 | +10 stop | NEAR | DOWN | 0.64 | 0.78 | 1.10 |
| 12-30 20:15 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-30 20:15 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-30 20:15 | +10 | NEAR | DOWN | 0.65 | 0.78 | 1.03 |
| 12-30 20:15 | +5 | NEAR | DOWN | 0.65 | 0.78 | 1.03 |
